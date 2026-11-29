# Flowtable: The Fast Path for Forwarded Flows

> How the kernel lets forwarded flows that are already in a flow table skip most of the netfilter hook path

Source links point at Linux v7.4-rc3, the tree this page was checked against. Release numbers are mainline releases. Behaviour that changed recently is marked with the release that introduced it and links to the commit. "The kernel documentation" is [`nf_flowtable.rst`][rst].

## What it does

The kernel documentation describes the design: once the first packet of a flow has gone through the IP forwarding path, a rule can add the flow to a table ([nf_flowtable.rst:15-19][rst15]). A packet that finds a matching entry is transmitted without the classic forwarding path, and a packet that doesn't follows the classic path ([nf_flowtable.rst:20-26][rst20]). The lookup runs in a hook at ingress on the devices listed in the flowtable: [`nf_flow_offload_ip_hook()`][iphook] for IPv4 and [`nf_flow_offload_ipv6_hook()`][ip6hook] for IPv6, registered through the flowtable types ([nf_flow_table_inet.c:68-96][inet68]).

```
                   ingress hook
        ┌───────────────────────────────┐
        │        flowtable lookup       │
        └─┬───────────────────────────┬─┘
          │ hit                       │ miss or fall back
          ▼                           ▼
┌───────────────────┐     ┌───────────────────────┐
│  rewrite headers, │     │     classic path:     │
│    send out the   │     │  prerouting, forward, │
│   egress device   │     │      postrouting      │
└───────────────────┘     └───────────────────────┘
```

The diagram is simplified from Fig. 1 of the kernel documentation ([nf_flowtable.rst:37-70][rst37]). The figure labels the rule that adds an entry "flow offload"; the example below spells it `flow add`.

Which hooks a software hit passes, from the source:

- The tc ingress hook runs before the netfilter ingress hook where the flowtable sits ([dev.c:6290][dev6290], [dev.c:6298][dev6298]).
- A software hit in a direction without an IPsec transform is transmitted with `dev_queue_xmit()` ([`__nf_flow_queue_xmit()`][xmit]), which runs the netfilter egress hook and tc egress ([dev.c:5024][dev5024], [dev.c:5032][dev5032]).
- A hit in a direction whose route has an IPsec transform is transmitted with `dst_output()` ([`nf_flow_xmit_xfrm()`][xfrm]), which runs the postrouting hook ([xfrm4_output.c:33][xfrm4], [xfrm6_output.c:114][xfrm6]). The transform itself is applied in `xfrm_output_resume()`, which calls `local_out`, and that runs the local-out hook ([xfrm_output.c:600][xfrmlo], [ip_output.c:120][iplo], [output_core.c:116][ip6lo]).

The kernel documentation says "you do not see these packets from any of the Netfilter hooks coming after ingress" ([nf_flowtable.rst:22-23][rst22]). The source differs; see [Differences](#differences-from-nf_flowtablerst).

The tc `ct` action uses the same infrastructure ([act_ct.c:453][actct453] calls `flow_offload_add()`). This page covers the nftables side.

## Turning it on

The kernel documentation's example is a flowtable on two devices and one rule in the forward chain ([nf_flowtable.rst:87-96][rst87]):

```
table inet x {
	flowtable f {
		hook ingress priority 0; devices = { eth0, eth1 };
	}
	chain y {
		type filter hook forward priority 0; policy accept;
		ip protocol tcp flow add @f
		counter packets 0 bytes 0
	}
}
```

- **The statement.** `flow add @f` is evaluated by [`nft_flow_offload_eval()`][eval]. It is accepted only in a chain on the forward hook ([`nft_flow_offload_validate()`][validate]). The example rule matches IPv4 TCP.
- **What a hit skips.** A hit that is transmitted is consumed with `NF_STOLEN` ([`nf_flow_queue_xmit()`][qxmit], [`nf_flow_xmit_xfrm()`][xfrm]), so the later packets of a flow that hit the table don't reach the prerouting and forward chains, and reach postrouting only in a direction with an IPsec transform (above). The kernel documentation says the `counter` rule stops being updated ([nf_flowtable.rst:105-109][rst105]).
- **Rule evaluation.** An earlier rule that accepts or drops the packet ends evaluation of the base chain, including any chain it jumped to ([nf_tables_core.c:306-312][nftverdict]), so `flow add` never runs for it in that chain. `flow add` returns no verdict when it adds the flow. On every other path it sets `NFT_BREAK` ([`nft_flow_offload_eval()`][eval]), which skips the rest of that rule and continues with the next rule ([nf_tables_core.c:292-295][nftcore]). So statements after `flow add` in the same rule run only for the packet that adds the flow.
- **The `counter` flag.** Software hits update conntrack's counters only if the flowtable has the `counter` flag ([nf_flow_table_ip.c:520][ctcount] for IPv4, [nf_flow_table_ip.c:1148][ctcount6] for IPv6; documented in [nf_flowtable.rst:165-181][rst165]). The update reaches only conntrack entries that have the accounting extension ([`nf_ct_acct_add()`][acctfn]), which is added when the entry is created and only if the sysctl `net.netfilter.nf_conntrack_acct` is set ([nf_conntrack_acct.h:36][acct], [nf_conntrack_core.c:1789][acctext], [nf_conntrack_standalone.c:691][acctsysctl]).
- **Priority.** The kernel documentation says to "make sure the flowtable priority is smaller than the nftables ingress chain hence the flowtable runs before in the pipeline" ([nf_flowtable.rst:99-103][rst99]). A hit that is transmitted returns `NF_STOLEN`, which ends hook traversal ([`nf_hook_slow()`][nfstolen]), so an ingress chain that runs after the flowtable doesn't see it.
- **Device list.** Path resolution follows VLAN, PPPoE and bridge devices down to the real device ([`nft_dev_fill_forward_path()`][fillpath]) and requires that device to be in the flowtable's list ([nf_flow_table_path.c:198][pathdev]). The check runs for both directions and is skipped for IPsec routes ([nf_flow_table_path.c:314-320][pathskip]). The kernel documentation says the real device is sufficient and the VLAN and PPPoE devices need not be listed ([nf_flowtable.rst:129-130][rst129]).
- **Failed path discovery.** Since v7.2 ([`871df5007eda`][c871df]), a failed path discovery or a device that isn't in the flowtable makes `flow add` give up. The commit message says "If forward path discovery fails for any reason or netdevice is not registered for this flowtable, then bail out to classic forwarding path rather than providing incomplete forwarding path."
- **Missing devices.** A device name in the flowtable that matches no existing device is accepted ([nf_tables_api.c:2456][hookalloc]; since v6.16, [`6d07a289504a`][c6d07]) and registers no hook until a device with that name appears ([`a331b78a5525`][ca331]).

Two flowtable options appear in the kernel documentation: `counter` ([nf_flowtable.rst:165-181][rst165]) and `flags offload` ([nf_flowtable.rst:183-196][rst183]):

```
table inet x {
	flowtable f {
		hook ingress priority 0; devices = { eth0, eth1 };
		counter
	}
}
```

```
table inet x {
	flowtable f {
		hook ingress priority 0; devices = { eth0, eth1 };
		flags offload;
	}
}
```

The kernel options are `CONFIG_NF_FLOW_TABLE` ([Kconfig:711][kcft]; it depends on `NETFILTER_INGRESS`, `NF_CONNTRACK` and `NF_TABLES`), `CONFIG_NF_FLOW_TABLE_INET` ([Kconfig:703][kcinet]; [nf_flow_table_inet.c:68-96][inet68] defines the inet, IPv4 and IPv6 flowtable types) and `CONFIG_NFT_FLOW_OFFLOAD` ([Kconfig:504][kcnft]).

## How a flow gets in

[`nft_flow_offload_eval()`][eval] runs on a packet in the forward path and checks:

- **Protocol.** TCP, UDP or GRE. For TCP the conntrack entry must be established and assured ([`nf_conntrack_tcp_established()`][tcpest]; the status bit is described as "Conntrack should never be early-expired" in [nf_conntrack_common.h:51][uapiass]) and the packet must not carry FIN or RST. UDP and GRE need no state check. GRE needs `CONFIG_NF_CT_PROTO_GRE` ([nft_flow_offload.c:81][grecfg]) and is skipped when NAT is in use or when the conntrack tuple has a GRE key, which conntrack fills in only for GRE version 1 ([nf_conntrack_proto_gre.c:226-245][grekey]); the code comment says "No support for GRE v1". The hook then matches only GRE version 0 ([nf_flow_table_ip.c:270][gre0]).
- **Skipped flows and packets.** A flow with a conntrack helper attached, with `IPS_SEQ_ADJUST` set ("Connection needs TCP sequence adjusted", [nf_conntrack_common.h:70][uapiseq]) or with `IPS_NAT_CLASH` set ("a conntrack entry that clashed with an existing entry on insert", [nf_conntrack_common.h:102-103][uapiclash]) is skipped ([nft_flow_offload.c:98-99][evalcheck]). Packets that carry a security path (IPsec) or IPv4 options are skipped ([`nft_flow_offload_skip()`][skip]).
- **Confirmed.** The conntrack entry must be confirmed ([nft_flow_offload.c:102][evalconf]), which the header describes as "originating packet has left box" ([nf_conntrack_common.h:55][uapiconf]).
- **Only once.** `test_and_set_bit(IPS_OFFLOAD_BIT, ...)` makes the first caller win ([nft_flow_offload.c:105][evalonce]).

If all of that holds:

1. [`nft_flow_route()`][route] resolves the path. It reuses the route of the packet being processed for one direction and looks up the reverse route ([nf_flow_table_path.c:305][pathrev]).
2. Only the packet's own direction can carry an IPsec transform. Its route is the one the forward path attached to the packet ([ip_forward.c:121][ipfwd], [ip6_output.c:612][ip6fwd]). The reverse lookup does no IPsec lookup in IPv4 unless the flow key's protocol is set ([route.c:2984][route2984]), and `nft_flow_route()` clears the key without setting it ([nf_flow_table_path.c:280][routefl]); IPv6 does none ([ipv6/netfilter.c:102][v6route]). [`b5964aac51e0`][cb596] says "the existing basic xfrm offload (which only works in one direction)".
3. For routes without an IPsec transform the resolution also requires the egress device to be in the flowtable and, on an Ethernet device, a neighbour entry in a valid state (`NUD_VALID`, [nf_flow_table_path.c:61-77][pathnud]).
4. [`flow_offload_alloc()`][alloc] allocates the entry with a reference to the conntrack entry and the SNAT and DNAT flags.
5. [`flow_offload_add()`][add] inserts the entry's two tuples, one per direction, into one resizable hash table. Its comment says garbage collection walks only the original-direction entries, so that one is inserted last.

For TCP, [`flow_offload_ct_tcp()`][cttcp] sets the "be liberal" flag on the conntrack entry; its comment says conntrack will not see all packets any more, so it can "disable tcp window validation". In the flowtable files the flag is set only at [nft_flow_offload.c:45-46][liberal] and cleared nowhere; the tc `ct` action sets it too ([act_ct.c:441-442][actct441]).

## Transmit modes

Each direction of a flow has a transmit type chosen at add time ([`nft_xmit_type()`][xmittype]):

- **Neighbour.** The default. The destination MAC comes from the neighbour entry for the next hop ([`nf_flow_queue_xmit4()`][xmit4]).
- **Direct.** The entry stores the MAC addresses ([nf_flow_table_core.c:137-141][macstore]). The path code picks it for PPPoE paths ([nf_flow_table_path.c:155][pathppp]), bridge paths ([nf_flow_table_path.c:187][pathbr]), and Ethernet devices when hardware offload is on ([nf_flow_table_path.c:194-196][pathhw]).
- **IPsec (xfrm).** Chosen for a route that has an IPsec transform. The hit goes out through `dst_output()` ([`nf_flow_xmit_xfrm()`][xfrm]).

Each direction caches its route in the entry, except in direct mode without a tunnel, where the route is released ([nf_flow_table_core.c:129-136][coredst]).

## What a hit does

[`nf_flow_offload_ip_hook()`][iphook] looks up the packet's tuple. A miss returns `NF_ACCEPT` and the packet follows the classic path. On a hit, [`nf_flow_offload_forward()`][forward]:

1. Checks the packet against the MTU recorded for the packet's direction. A packet that is too big goes to the classic path ([`nf_flow_exceeds_mtu()`][mtu]); the kernel documentation gives the reason as the packet-too-big ICMP error ([nf_flowtable.rst:78-79][rst78]).
2. Checks TCP flags ([`nf_flow_state_check()`][state]; see [How a flow leaves](#how-a-flow-leaves)).
3. Checks the cached route of the packet's direction, if that direction keeps one ([`nf_flow_dst_check()`][dstchk] returns true when there is none). A stale route tears the flow down and the packet goes to the classic path. A direction in direct mode without a tunnel keeps no route ([nf_flow_table_core.c:129-136][coredst]), so neither the hook nor the garbage collector notices a route change for it. In the bridge case, the commit that added direct mode, [`7a27f6ab4135`][c7a27], says "if peer is moved to different bridge port, the connection will time out".
4. Refreshes the deadline ([`flow_offload_refresh()`][refresh]), strips any VLAN, PPPoE or IPIP tunnel header (IPIP since v6.19, [`ab427db17885`][cab427]), applies the stored NAT rewrite, decrements the TTL, and updates conntrack's counters if the flowtable has `counter`.

The hook then transmits as described in [Transmit modes](#transmit-modes): [`nf_flow_queue_xmit4()`][xmit4] pushes any egress VLAN, PPPoE or tunnel header back on, builds the link-layer header with `dev_hard_header()` and calls `dev_queue_xmit()`. IPsec hits skip that and go out through `dst_output()`.

[`nf_flow_offload_ipv6_hook()`][ip6hook] does the same, with the hop limit in place of the TTL ([nf_flow_table_ip.c:1069][ip6ttl] checks it, [nf_flow_table_ip.c:1145][ip6dec] decrements it). The next header has to be TCP, UDP or GRE, so a packet with any extension header is a miss ([nf_flow_table_ip.c:1050-1067][ip6ext]). It strips IPv6-in-IPv6 tunnel headers since v7.0 ([`d98103575dcd`][cd9810]). Mixed-family tunnels are not supported: the IPv4 path strips only IPIP headers ([nf_flow_table_ip.c:331][ipip]), the IPv6 path only IPv6-in-IPv6 headers ([nf_flow_table_ip.c:356][ip6ip6]), and [`d0107f381622`][cd0107] says IPv4 over IPv6 and SIT tunnel offloading "is not enabled yet".

Packets that the hook doesn't take go to the classic path: fragments and packets with IPv4 options ([nf_flow_table_ip.c:230][frag]), a TTL or hop limit of 1 or less ([nf_flow_table_ip.c:253][ttl], [nf_flow_table_ip.c:1069][ip6ttl]), and GRE other than version 0 ([nf_flow_table_ip.c:270][gre0], [nf_flow_table_ip.c:1086][gre06]).

## How a flow leaves

The garbage collector, [`nf_flow_offload_work_gc()`][gcwork], re-queues itself one second after each run ([nf_flow_table_core.c:626][gcrequeue]) and removes entries that have been torn down. Teardown is triggered by:

- **A timeout.** Each entry has a deadline. A software hit pushes it out, at most once a second ([nf_flow_table_core.c:373][corelimit]); this also applies to flows that are closing (the refresh writes the deadline before it checks for `NF_FLOW_CLOSING`). The default is 30 seconds for TCP ([nf_conntrack_proto_tcp.c:1658][tcpoff]) and UDP ([nf_conntrack_proto_udp.c:204][udpoff]), set by the sysctls `net.netfilter.nf_flowtable_tcp_timeout` and `net.netfilter.nf_flowtable_udp_timeout` ([nf_conntrack_standalone.c:789][sysctltcp], [nf_conntrack_standalone.c:839][sysctludp]), and 30 seconds for GRE, which has no sysctl ([`flow_offload_get_timeout()`][gettimeout], [nf_flow_table.h:209][flowtimeout]). For hardware flows, the collector asks the driver for statistics once less than 90% of the timeout remains and extends the deadline from the last-used time ([`nf_flow_offload_stats()`][hwstats], [`flow_offload_work_stats()`][hwstatwork]).
- **A dying conntrack entry**, checked by `nf_ct_is_dying()` ([`nf_flow_offload_gc_step()`][gcstep]); software lookups also miss ([`flow_offload_lookup()`][lookup]).
- **A stale route**, for a direction that keeps one. The collector tears the flow down if either direction's route is stale (since v7.3, [`edd51a233438`][cedd51]); the hook checks the packet's direction ([`nf_flow_offload_forward()`][forward]).
- **A missing output device, or a neighbour lookup error.** The hook tears the flow down and drops that packet ([nf_flow_table_ip.c:870-880][neigherr] in neighbour mode, [nf_flow_table_ip.c:885-889][neighdir] in direct mode for a missing device; the IPv6 lookup is [`ip_neigh_gw6()`][neigh6]). A missing neighbour entry is created by the lookup ([`ip_neigh_gw4()`][neigh4]), so only a failure to create it counts.
- **A device going down.** The `NETDEV_DOWN` notifier ([nft_flow_offload.c:248][notifier]) calls [`nf_flow_table_cleanup()`][cleanup], which tears down the flows whose input device in either direction is that device ([`nf_flow_table_do_cleanup()`][docleanup]); a VLAN, PPPoE or bridge device going down doesn't match, because the recorded input device is the real one ([nf_flow_table_path.c:241][pathin]), except opposite an IPsec direction, where the route's own device is recorded as is ([nf_flow_table_path.c:31][pathdef]). Unregistering an indirect-block driver also tears down the flows whose input device in either direction is the device it was bound to ([nf_flow_table_offload.c:1231][indrclean]).
- **Deleting the flowtable** ([`nf_flow_table_free()`][free]).

```
 flow add
    │
    ▼
 in table ◄── software hits refresh the deadline
    │   │
    │   └── TCP FIN or RST ──► closing (hits continue)
    │                              │
    ├──────────────────────────────┘
    │  timeout, dying conntrack entry, stale route,
    │  missing output device or neighbour error, SYN on a closing flow,
    │  device down, flowtable deleted
    ▼
 torn down: software lookups miss, TCP and UDP conntrack entry fixed up,
            offload bit cleared
    │
    ▼
 removed by the garbage collector: in the same run if it did the teardown,
 otherwise within about a second; hardware flows after the driver
 delete completes; at once for software flows on device down, and for all
 flows on flowtable deletion
```

**TCP FIN and RST** don't end the flow at once (since v6.14, [`fdbaf5163331`][cfdbaf]). [`nf_flow_state_check()`][state] marks the flow `NF_FLOW_CLOSING` and the packet still takes the fast path; [`nf_flow_offload_gc_step()`][gcstep] deletes the hardware rule early and the flow stays in the software table. Software hits keep pushing the deadline, so the flow leaves when the timeout expires after the last packet, and [`flow_offload_fixup_ct()`][fixup] then gives conntrack the close state and timeout. A later SYN on a closing flow tears it down at once, sets the conntrack state to close and sends that packet to the classic path ([`nf_flow_state_check()`][state], [`flow_offload_fixup_tcp()`][fixtcp]).

**Adding again.** [`flow_offload_teardown()`][tear] clears the offload bit on the conntrack entry ([nf_flow_table_core.c:401][coreclear]), so a later forward-chain packet that matches the `flow add` rule can add the flow again, if it passes the checks in [How a flow gets in](#how-a-flow-gets-in) again. A closing TCP flow gets the close state at teardown ([nf_flow_table_core.c:218-221][closestate]), so it isn't added again until it is established ([`nf_conntrack_tcp_established()`][tcpest]).

**Conntrack timeout.** While a flow is in the table, conntrack may see few or none of its packets; the comment in [`nf_flow_table_extend_ct_timeout()`][ext] says "nf_conntrack might not see any packets anymore" ([nf_flow_table_core.c:506-513][gccomment]). [`flow_offload_add()`][add] first sets the conntrack timeout to a day ([nf_flow_table_core.c:358][coreday]). Afterwards the collector calls [`nf_flow_table_extend_ct_timeout()`][ext], which sets a new timeout when less than five minutes remain. The value depends on the protocol and TCP state ([`nf_flow_table_tcp_timeout()`][tcpto]):

| Flow | Conntrack timeout is set to |
|------|-----------------------------|
| UDP, GRE (GRE since v7.4-rc3, [`46ecda278f6e`][c46ecd]) | a day |
| TCP established | a day |
| TCP FIN_WAIT, CLOSE_WAIT, LAST_ACK, TIME_WAIT | five minutes |
| Other TCP states (SYN_SENT, SYN_RECV, CLOSE, ...) | no extension |

The comment in [`nf_flow_table_extend_ct_timeout()`][ext] calls the value "an arbitrary timeout large enough not to ever expire".

**Hand-back to conntrack.** [`flow_offload_fixup_ct()`][fixup] runs at teardown.

- **TCP state.** It keeps the last conntrack state, or sets close if the flow was closing, and clears the recorded maximum window and the max-ack flag; the code comment says that otherwise conntrack's TCP reset validation would fail ([`flow_offload_fixup_tcp()`][fixtcp]).
- **Timeout.** TCP and UDP flows have the conntrack timeout lowered to the normal value for their state, less the flowtable timeout if the flow expired; a closing TCP flow gets the close timeout unconditionally ([nf_flow_table_core.c:250-252][corefix]).
- **Established TCP.** Except for a closing TCP flow, the timeout is only lowered, so an established TCP entry, whose default timeout is five days ([nf_conntrack_proto_tcp.c:64][tcp5d]), keeps the timeout it has left (a day or less, unless a packet of the flow went through conntrack while it was in the table) until a packet goes through conntrack again.
- **Next conntrack packet.** When a packet goes through conntrack again, the TCP tracker normally sets a timeout for the TCP state ([nf_conntrack_proto_tcp.c:1325-1340][tcpstate2], [nf_conntrack_proto_tcp.c:1381][tcprefresh]), unless the entry has a fixed timeout ([`__nf_ct_refresh_acct()`][refreshacct], [nf_conntrack_core.c:2094-2096][refreshfix]). Packets that return earlier, such as invalid or ignored ones, set none.
- **GRE.** GRE flows return before any timeout change ([nf_flow_table_core.c:240-241][coregre]).

## Hardware offload

The kernel documentation says a flowtable can offload flows to a device that supports it, enabled with `flags offload`, and that a workqueue adds the flows, so a few packets can still take the software path first ([nf_flowtable.rst:183-201][rst183]).

The driver interface is the tc flow-block interface:

- **Binding.** Registering a flowtable's ingress hook on a device first calls the flowtable type's `setup` callback, [`nf_flow_table_offload_setup()`][setup] ([nf_tables_api.c:9068][apisetup]). Without `flags offload` it only sets up the XDP path ([nf_flow_table_offload.c:1279-1280][offsetup]). With `flags offload`, if the device has `ndo_setup_tc` the flowtable calls it with `TC_SETUP_FT` ([`nf_flow_table_offload_cmd()`][offcmd]); otherwise it uses the indirect-block path `flow_indr_dev_setup_offload()` ([`nf_flow_table_indr_offload_cmd()`][indrcmd]). The driver's callback is added to the flowtable's block ([nf_flow_table_offload.c:1193][splice]).
- **Per flow.** [`nf_flow_offload_tuple()`][offtuple] calls every callback with `TC_SETUP_CLSFLOWER` and a `flow_cls_offload` request, the request type tc flower uses. The command is `FLOW_CLS_REPLACE` to add a flow (with a flow rule built by [`nf_flow_rule_route_ipv4()`][rulefn], or the IPv6 and inet equivalents named in [nf_flow_table_inet.c:68-96][inet68], with [`nf_flow_rule_match()`][rulematch]: match keys plus actions), `FLOW_CLS_DESTROY` or `FLOW_CLS_STATS`.
- **In-tree drivers that handle `TC_SETUP_FT`** as of v7.4-rc3: the mlx5 representor code ([rep/tc.c:261][mlx5], [rep/tc.c:675][mlx5ind]), the MediaTek Ethernet and WED drivers ([mtk_ppe_offload.c:674][mtkppe], [mtk_wed.c:2790][mtkwed]), the mt76 Wi-Fi driver ([npu.c:385][mt76]) and the Airoha Ethernet driver ([airoha_eth.c:3674][airoha]). DSA user ports pass the command to the conduit device ([dsa/user.c:1729][dsa]). `netdevsim` returns 0 and registers no callback ([netdevsim/tc.c:92][netdevsim]).

**XDP lookup.** XDP programs can look a flowtable up with [`bpf_xdp_flow_lookup`][bpf] ([`391bb6594fd3`][c391bb], v6.11). It sees only flowtables without `flags offload` ([`89cc8f1c5f22`][c89cc], v6.11), returns the first flowtable bound to the device ([nf_flow_table_xdp.c:36-42][xdpft]), and `nf_flow_table_bpf.c` is built with `CONFIG_DEBUG_INFO_BTF` when the flowtable is built in and `CONFIG_DEBUG_INFO_BTF_MODULES` when it is a module ([Makefile:147-150][mkbpf]).

Behaviour with `flags offload`, from the source:

- If the driver rejects `TC_SETUP_FT` ([`nf_flow_table_offload_cmd()`][offcmd]), or no indirect-block driver binds (`-EOPNOTSUPP`, [flow_offload.c:628][flowoffeop]), creating the flowtable or adding the device to it fails: the `setup` error is returned before the hook is registered ([nf_tables_api.c:9068][apisetup], [nf_tables_api.c:9104-9106][apiregall]). With a driver that accepts `TC_SETUP_FT` but registers no callback, such as `netdevsim`, the flowtable loads and no flow is added in hardware ([`flow_offload_rule_add()`][ruleadd] returns `-ENOENT` when nothing was added).
- A device that registers later, or is renamed to a listed name, is handled by the netdev notifier, which returns `NOTIFY_BAD` when registering the hook fails ([nf_tables_api.c:9906-9913][apinotif2]). `register_netdevice()` then unregisters a new device ([dev.c:11778-11785][devreg]), and a failed rename is rolled back ([dev.c:1569-1583][renameroll]). A change of the `offload` flag on an existing flowtable is rejected with `-EOPNOTSUPP` ([nf_tables_api.c:9200-9203][apitoggle]).
- A direction that goes through a valid Ethernet device uses direct mode ([nf_flow_table_path.c:194-196][pathhw]), which caches no route unless the direction has a tunnel. A direction through a device that isn't a valid Ethernet device stays in neighbour mode (unless a PPPoE or bridge path puts it in direct mode), and an IPsec direction stays in xfrm mode; both cache their route ([nf_flow_table_core.c:143-147][corexfrm]). A flow with an IPsec direction is not added in hardware: building the rule fails for the xfrm transmit type ([nf_flow_table_offload.c:262-263][hwxfrm], [nf_flow_table_offload.c:873-883][hwalloc]).
- A hardware add that fails isn't reported. The flow stays in software with `NF_FLOW_HW` set, `[HW_OFFLOAD]` is set if the driver accepted at least one direction ([`flow_offload_rule_add()`][ruleadd], [`flow_offload_work_add()`][workadd]), and the add is queued again on later software hits, at most once a second and not for closing flows ([nf_flow_table_core.c:373-383][corelimit]).
- Flows through an IPIP or IPv6-in-IPv6 tunnel stay in software ([`nf_flow_offload_unsupported()`][unsup]; [`6c5dcab95f4c`][c6c5d], v7.2).
- The collector skips an entry whose hardware work is still queued ([nf_flow_table_core.c:581][gcpending]).

## Inspecting

- **Conntrack listing.** `conntrack -L` shows `[OFFLOAD]` for software flows and `[HW_OFFLOAD]` for hardware flows ([nf_flowtable.rst:111-113][rst111], [nf_flowtable.rst:202-206][rst202]). `/proc/net/nf_conntrack` (with `CONFIG_NF_CONNTRACK_PROCFS`, [nf_conntrack_standalone.c:34][kcprocfs]) prints the same tags ([nf_conntrack_standalone.c:364-367][proctag]).
- **Checking that a flow was added.** `[OFFLOAD]` (shown when `[HW_OFFLOAD]` is not) follows `IPS_OFFLOAD_BIT`, which `flow add` sets ([nft_flow_offload.c:105][evalonce]) and teardown clears ([nf_flow_table_core.c:401][coreclear]). `[HW_OFFLOAD]` follows `IPS_HW_OFFLOAD_BIT`, which the hardware add sets ([`flow_offload_work_add()`][workadd]) and the hardware delete clears ([nf_flow_table_offload.c:994][hwdel]). A flow without either tag is not being forwarded by the flowtable: it was never added (the reasons are in [How a flow gets in](#how-a-flow-gets-in)), or it has been torn down.
- **What offloaded entries omit.** ctnetlink skips the timeout and protocol info ([nf_conntrack_netlink.c:579][nlnk]), and `/proc/net/nf_conntrack` skips the timeout and the TCP state ([nf_conntrack_standalone.c:339][procnf], [`tcp_print_conntrack()`][tcpprint]).
- **Statistics.** With `CONFIG_NF_FLOW_TABLE_PROCFS` ([Kconfig:721][kconfig]), [`/proc/net/stat/nf_flowtable`][procfs] shows per-CPU counters of pending hardware add, delete and stats work; the file is created at [nf_flow_table_procfs.c:71][procfscreate] and its show function prints only those three columns. They are incremented when work is queued and decremented when it completes ([nf_flow_table_offload.c:1047-1077][statinc]). There are no hit or miss counters.

## Limits

- **Rule changes.** Removing a rule runs the expression's `deactivate` and `destroy` callbacks, which release the expression's use of the flowtable and its conntrack hook registration for the netns, and don't touch flow entries ([nft_flow_offload.c:185-206][deact]). The ways a flow leaves are in [How a flow leaves](#how-a-flow-leaves).
- **Rules a hit doesn't reach.** A hit never reaches the prerouting and forward chains, and a software hit pushes the deadline out ([`flow_offload_refresh()`][refresh]). The stored NAT rewrite is applied to a hit ([`nf_flow_offload_forward()`][forward]). Packets the hook passes to the classic path, such as fragments and over-MTU packets, still reach those chains.
- **Consequence.** A flow already in the table keeps being forwarded after the `flow add` rule is removed or a drop rule is added to the prerouting or forward chains, or to postrouting for a direction without an IPsec transform, as long as packets keep arriving; hardware flows get their deadline from driver statistics instead ([`flow_offload_work_stats()`][hwstatwork]).
- **Cache.** The kernel documentation says the table behaves like a cache and that entries might get stale if the destination MAC address or the egress device changes, which "might be a problem" with software mode combined with bridging and IP forwarding, and with hardware offload ([nf_flowtable.rst:214-222][rst214]).
- **IPsec.** A packet that carries a security path never triggers an add ([`nft_flow_offload_skip()`][skip]). In the direction whose route has an IPsec transform the device-list and neighbour checks are skipped ([nf_flow_table_path.c:314-320][pathskip]); the other direction gets them like any other flow.
- **ip6gre.** The commit that extended the GRE timeout, [`46ecda278f6e`][c46ecd], says `ip6gre` tunnels with the default encapsulation limit carry a Destination Options header before GRE, which the flowtable doesn't parse, so every packet of the flow takes the classic path.

## Where it came from

The design was posted to netfilter-devel by Pablo Neira Ayuso. LWN reproduces two of the postings, and the kernel documentation cites them ([nf_flowtable.rst:224-235][rst224]).

- **3 November 2017**, [`[PATCH RFC,WIP 0/5] Flow offload infrastructure`][lwn1] (Message-ID `<20171103152636.9967-1-pablo@netfilter.org>`). The cover letter describes a module with a hook at ingress, populated by an nftables action once a flow is established. It gives the hardware motivation: "Switches and NICs come with built-in flow table, I've been observing out of tree patches in OpenWRT/LEDE to integrate this into Netfilter for a little while." It reports a measurement: "I'm measuring here that the software flow table forwarding path is 2.5 faster than the classic forwarding path in my testbed." Its TODO list included IPv4 only, IPv4 SNAT only, no netns support and no flow counters, and the last patch added `ndo` hooks to populate a hardware flow table.
- **22 December 2017**, [`[PATCH nf-next,v3 0/7] Flow offload infrastructure`][lwn2] (Message-ID `<20171222192732.13188-1-pablo@netfilter.org>`). The cover letter lists IPv6 and mixed IPv4/IPv6 support, hardware offload in a separate `nf_flow_table_hw` module, port translation and netns support. The hardware patch was tagged RFC, and the cover letter says "I will keep this one back until there's an initial driver that introduces flow table offload support".

The software flow table was committed on 8 January 2018 ([`ac2a66665e23`][cac2a] adds the generic infrastructure and [`a3c90f7a2323`][ca3c9] the nftables expression) and first appeared in v4.16. Felix Fietkau reorganised the code in a series written in February 2018 and merged for v4.18, for example in [`1a999d899bc2`][c1a99], which renamed `nf_flow_table.c` to `nf_flow_table_core.c`.

Hardware offload reached the tree in v5.5 through the tc flow-block interface rather than through the dedicated `ndo` hooks proposed in the RFC. Pablo Neira Ayuso added it in [`c29f74e0df7a`][cc29f], which called `ndo_setup_tc` with `TC_SETUP_BLOCK` and the callbacks with `TC_SETUP_FT`. The arrangement described above came from two fixes by wenxu in the same release, [`ee1bcfe01251`][cee1b] and [`e052901991ae`][ce052]. wenxu added the indirect path in [`b5140a36da78`][cb514] (v5.7).

**GRE timeout history.**

- [`03428ca5cee9`][c0342] (v6.14) reworked the conntrack timeout extension. For GRE it fell into the default branch, which left `new_timeout` at its initial value `true` (one jiffy) and hit `WARN_ON_ONCE()` once a GRE entry's timeout fell below five minutes.
- The extension never took effect until [`53b3e60edb67`][c53b3] (v7.2): it compared a relative value with the absolute `ct->timeout`, so the update never succeeded. Once it did, the default branch's one-jiffy timeout applied to GRE.
- [`46ecda278f6e`][c46ecd] (v7.4-rc3) says "the default branch sets the new timeout to 1 jiffy, so the conntrack entry expires right away" and extends GRE like UDP. The packets that bring a GRE entry's timeout down are those that still go through conntrack; the commit message gives packets with a TTL of 1 or less as an example.
- Both fixes carry `Cc: stable@vger.kernel.org`.

## Differences from `nf_flowtable.rst`

The kernel documentation was last updated with new content in March 2021 (v5.13, [`143490cde566`][c1434]); a build-warning fix followed the next day ([`794d9b25817a`][c794d]). As of v7.4-rc3, at least these statements in it no longer match the source:

- It says TCP RST and FIN packets are passed up to the classic path ([nf_flowtable.rst:77-78][rst77]). Since [`fdbaf5163331`][cfdbaf] ("netfilter: flowtable: add CLOSING state", v6.14), they stay on the fast path and the flow enters the closing state. The commit message explains that the old behaviour "leads to packet races when restoring the conntrack state as well as late flow re-offload situations".
- It says hits are sent with `neigh_xmit()` ([nf_flowtable.rst:21][rst21], [nf_flowtable.rst:74][rst74]). Direct mode has called `dev_queue_xmit()` since [`7a27f6ab4135`][c7a27] (v5.13, the same day as the documentation update), and [`b5964aac51e0`][cb596] ("netfilter: flowtable: consolidate xmit path", v6.19) moved neighbour mode to it too.
- It says packets are not seen "from any of the Netfilter hooks coming after ingress" ([nf_flowtable.rst:22-23][rst22]). The netfilter egress hook, added in [`42df6e1d221d`][c42df] (v5.16, after the documentation was written), does see software hits in a direction without an IPsec transform, because they end in `dev_queue_xmit()`. An IPsec hit also runs postrouting, because it goes out through `dst_output()`, which it has done since [`589b474a4b7c`][c589b] (v5.3), before the documentation was last updated.
- It says the rule adds the flow on "the TCP syn-ack packet" ([nf_flowtable.rst:105-106][rst105]). The code requires an established and assured conntrack entry ([`nf_conntrack_tcp_established()`][tcpest]). [`e5eaac2beb54`][ce5ea] (v5.18) added that check, and its message says the patch makes `nft_flow_offload` "skip packets in SYN_RECV state" and "postpones offload up to the next packet".
- It lists TCP and UDP as the supported layer 4 protocols ([nf_flowtable.rst:10][rst10]). GRE has also been accepted since [`4e8d9584d154`][c4e8d] (v5.18).

## Further reading

- [`Documentation/networking/nf_flowtable.rst`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3) — the kernel's own description, with the VLAN, PPPoE, bridge and counter details and the versions that added them
- [`net/netfilter/nft_flow_offload.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3) — the `flow add` statement
- [`net/netfilter/nf_flow_table_path.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3) — route and device resolution when a flow is added
- [`net/netfilter/nf_flow_table_core.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3) — the table, timeouts and garbage collection
- [`net/netfilter/nf_flow_table_ip.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3) — the IPv4 and IPv6 fast path
- [`net/netfilter/nf_flow_table_offload.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3) — hardware offload
- [`a3c90f7a2323`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a3c90f7a2323b331ae816d5b0633e68148e25d04) — netfilter: nf_tables: flow offload expression (Pablo Neira Ayuso, January 2018)
- The 2017 postings on LWN, [RFC of 3 November](https://lwn.net/Articles/738214/) and [v3 of 22 December](https://lwn.net/Articles/742164/) — the cover letters with the original rationale, which the kernel documentation cites
- [Netfilter Architecture](netfilter.md) — the hook framework flowtable bypasses
- [Connection Tracking](conntrack.md) — the entries flowtable keeps alive
- [nftables vs iptables](nftables-iptables.md) — how to write the ruleset

[acct]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/net/netfilter/nf_conntrack_acct.h?h=v7.4-rc3#n36
[acctext]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_core.c?h=v7.4-rc3#n1789
[acctfn]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_core.c?h=v7.4-rc3#n924
[acctsysctl]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_standalone.c?h=v7.4-rc3#n691
[actct441]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/sched/act_ct.c?h=v7.4-rc3#n441
[actct453]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/sched/act_ct.c?h=v7.4-rc3#n453
[add]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n335
[airoha]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/ethernet/airoha/airoha_eth.c?h=v7.4-rc3#n3674
[alloc]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n53
[apinotif2]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_tables_api.c?h=v7.4-rc3#n9906
[apiregall]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_tables_api.c?h=v7.4-rc3#n9104
[apisetup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_tables_api.c?h=v7.4-rc3#n9068
[apitoggle]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_tables_api.c?h=v7.4-rc3#n9200
[bpf]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_bpf.c?h=v7.4-rc3#n59
[c0342]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=03428ca5cee9f0792edc996c06ce4514816af1fb
[c1434]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=143490cde5669e0151dff466a7c2cf70e2884fb7
[c1a99]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1a999d899bc26abee26d70c10762c81b9d684d2b
[c391bb]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=391bb6594fd3a567efb1cd3efc8136c78c4c9e31
[c42df]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=42df6e1d221dddc0f2acf2be37e68d553ad65f96
[c46ecd]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=46ecda278f6eedffb2898d41e3e56757c996a41f
[c4e8d]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4e8d9584d154479d357327f76d4e49486915c9c9
[c53b3]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=53b3e60edb674b442b2b3bbdba484667b0f47a5d
[c589b]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=589b474a4b7ce409d6821ef17234a995841bd131
[c6c5d]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6c5dcab95f4cd42a1648739ec9300fbb4b1a021f
[c6d07]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6d07a289504a246aa97cdac0fec61a15834801b7
[c794d]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=794d9b25817a813f1d2fb8e133ba6d2f53920853
[c7a27]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7a27f6ab41356ecba47ec2bec6d635704c169779
[c871df]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=871df5007edaacaf2eac58a2871af6044a444ad4
[c89cc]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=89cc8f1c5f22568142b7ad118c738204708e4207
[ca331]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a331b78a552551d0e404e58e6390b1c828d6af8f
[ca3c9]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a3c90f7a2323b331ae816d5b0633e68148e25d04
[cab427]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ab427db17885814069bae891834f20842f0ac3a4
[cac2a]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ac2a66665e231847cab11b8c8e844ce43207dd2e
[cb514]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b5140a36da7876bc084a2c680c8dbc7438db2051
[cb596]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b5964aac51e0c286a50e68225e0dfcf11fb554cb
[cc29f]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=c29f74e0df7a02b8303bcdce93a7c0132d62577a
[cd0107]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d0107f38162279d9cb0e012210731176265f835d
[cd9810]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d98103575dcdd3a730e0901ab457791a9ac6930c
[ce052]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e052901991ae21e15851bfc89c682bfcb39a4dcf
[ce5ea]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e5eaac2beb54f0a16ff851125082d9faeb475572
[cedd51]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=edd51a23343870dbd7cedf6e2765c13cf7a5ccbc
[cee1b]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ee1bcfe01251e8958b53de45d2b0c85e09dd2719
[cfdbaf]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fdbaf5163331342e90a2c29b87629021f4c15f0c
[cleanup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n760
[closestate]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n218
[coreclear]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n401
[coreday]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n358
[coredst]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n129
[corefix]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n250
[coregre]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n240
[corelimit]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n373
[corexfrm]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n143
[ctcount]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n520
[ctcount6]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n1148
[cttcp]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n41
[deact]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n185
[dev5024]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c?h=v7.4-rc3#n5024
[dev5032]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c?h=v7.4-rc3#n5032
[dev6290]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c?h=v7.4-rc3#n6290
[dev6298]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c?h=v7.4-rc3#n6298
[devreg]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c?h=v7.4-rc3#n11778
[docleanup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n741
[dsa]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/dsa/user.c?h=v7.4-rc3#n1729
[dstchk]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/net/netfilter/nf_flow_table.h?h=v7.4-rc3#n314
[eval]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n50
[evalcheck]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n98
[evalconf]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n102
[evalonce]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n105
[ext]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n517
[fillpath]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n45
[fixtcp]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n178
[fixup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n201
[flowoffeop]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/flow_offload.c?h=v7.4-rc3#n628
[flowtimeout]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/net/netfilter/nf_flow_table.h?h=v7.4-rc3#n209
[forward]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n475
[frag]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n230
[free]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n773
[gccomment]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n506
[gcpending]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n581
[gcrequeue]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n626
[gcstep]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n576
[gcwork]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n620
[gettimeout]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n316
[gre0]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n270
[gre06]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n1086
[grecfg]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n81
[grekey]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_proto_gre.c?h=v7.4-rc3#n226
[hookalloc]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_tables_api.c?h=v7.4-rc3#n2456
[hwalloc]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n873
[hwdel]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n994
[hwstats]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1149
[hwstatwork]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1011
[hwxfrm]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n262
[indrclean]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1231
[indrcmd]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1239
[inet68]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_inet.c?h=v7.4-rc3#n68
[ip6dec]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n1145
[ip6ext]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n1050
[ip6fwd]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv6/ip6_output.c?h=v7.4-rc3#n612
[ip6hook]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n1233
[ip6ip6]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n356
[ip6lo]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv6/output_core.c?h=v7.4-rc3#n116
[ip6ttl]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n1069
[ipfwd]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv4/ip_forward.c?h=v7.4-rc3#n121
[iphook]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n904
[ipip]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n331
[iplo]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv4/ip_output.c?h=v7.4-rc3#n120
[kcft]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/Kconfig?h=v7.4-rc3#n711
[kcinet]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/Kconfig?h=v7.4-rc3#n703
[kcnft]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/Kconfig?h=v7.4-rc3#n504
[kconfig]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/Kconfig?h=v7.4-rc3#n721
[kcprocfs]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_standalone.c?h=v7.4-rc3#n34
[liberal]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n45
[lookup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n408
[lwn1]: https://lwn.net/Articles/738214/
[lwn2]: https://lwn.net/Articles/742164/
[macstore]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n137
[mkbpf]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/Makefile?h=v7.4-rc3#n147
[mlx5]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.c?h=v7.4-rc3#n261
[mlx5ind]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.c?h=v7.4-rc3#n675
[mt76]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/wireless/mediatek/mt76/npu.c?h=v7.4-rc3#n385
[mtkppe]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/ethernet/mediatek/mtk_ppe_offload.c?h=v7.4-rc3#n674
[mtkwed]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/ethernet/mediatek/mtk_wed.c?h=v7.4-rc3#n2790
[mtu]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n289
[neigh4]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/net/route.h?h=v7.4-rc3#n408
[neigh6]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n1204
[neighdir]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n885
[neigherr]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n870
[netdevsim]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/net/netdevsim/tc.c?h=v7.4-rc3#n92
[nfstolen]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/core.c?h=v7.4-rc3#n649
[nftcore]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_tables_core.c?h=v7.4-rc3#n292
[nftverdict]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_tables_core.c?h=v7.4-rc3#n306
[nlnk]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_netlink.c?h=v7.4-rc3#n579
[notifier]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n248
[offcmd]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1252
[offsetup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1279
[offtuple]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n901
[pathbr]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n187
[pathdef]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n31
[pathdev]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n198
[pathhw]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n194
[pathin]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n241
[pathnud]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n61
[pathppp]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n155
[pathrev]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n305
[pathskip]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n314
[procfs]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_procfs.c?h=v7.4-rc3#n43
[procfscreate]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_procfs.c?h=v7.4-rc3#n71
[procnf]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_standalone.c?h=v7.4-rc3#n339
[proctag]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_standalone.c?h=v7.4-rc3#n364
[qxmit]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n822
[refresh]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n367
[refreshacct]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_core.c?h=v7.4-rc3#n2089
[refreshfix]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_core.c?h=v7.4-rc3#n2094
[renameroll]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/core/dev.c?h=v7.4-rc3#n1569
[route]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n272
[route2984]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv4/route.c?h=v7.4-rc3#n2984
[routefl]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n280
[rst]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3
[rst10]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n10
[rst105]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n105
[rst111]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n111
[rst129]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n129
[rst15]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n15
[rst165]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n165
[rst183]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n183
[rst20]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n20
[rst202]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n202
[rst21]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n21
[rst214]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n214
[rst22]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n22
[rst224]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n224
[rst37]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n37
[rst74]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n74
[rst77]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n77
[rst78]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n78
[rst87]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n87
[rst99]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst?h=v7.4-rc3#n99
[ruleadd]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n957
[rulefn]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n743
[rulematch]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n94
[setup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1271
[skip]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n24
[splice]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1193
[state]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n25
[statinc]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1047
[sysctltcp]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_standalone.c?h=v7.4-rc3#n789
[sysctludp]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_standalone.c?h=v7.4-rc3#n839
[tcp5d]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_proto_tcp.c?h=v7.4-rc3#n64
[tcpest]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/net/netfilter/nf_conntrack_l4proto.h?h=v7.4-rc3#n206
[tcpoff]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_proto_tcp.c?h=v7.4-rc3#n1658
[tcpprint]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_proto_tcp.c?h=v7.4-rc3#n266
[tcprefresh]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_proto_tcp.c?h=v7.4-rc3#n1381
[tcpstate2]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_proto_tcp.c?h=v7.4-rc3#n1325
[tcpto]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n479
[tear]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c?h=v7.4-rc3#n399
[ttl]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n253
[uapiass]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/netfilter/nf_conntrack_common.h?h=v7.4-rc3#n51
[uapiclash]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/netfilter/nf_conntrack_common.h?h=v7.4-rc3#n102
[uapiconf]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/netfilter/nf_conntrack_common.h?h=v7.4-rc3#n55
[uapiseq]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/netfilter/nf_conntrack_common.h?h=v7.4-rc3#n70
[udpoff]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_conntrack_proto_udp.c?h=v7.4-rc3#n204
[unsup]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n1105
[v6route]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv6/netfilter.c?h=v7.4-rc3#n102
[validate]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c?h=v7.4-rc3#n138
[workadd]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c?h=v7.4-rc3#n973
[xdpft]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_xdp.c?h=v7.4-rc3#n36
[xfrm]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n300
[xfrm4]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv4/xfrm4_output.c?h=v7.4-rc3#n33
[xfrm6]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv6/xfrm6_output.c?h=v7.4-rc3#n114
[xfrmlo]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/xfrm/xfrm_output.c?h=v7.4-rc3#n600
[xmit]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n776
[xmit4]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c?h=v7.4-rc3#n838
[xmittype]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c?h=v7.4-rc3#n19
