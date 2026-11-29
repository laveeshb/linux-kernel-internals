# Flowtable: The Fast Path for Established Flows

> How the kernel lets established forwarded connections skip most of the netfilter hook path

This page describes the code as of v7.4-rc3. Behaviour that changed recently is marked with the release that introduced it.

## What it does

A router or NAT gateway sends every forwarded packet through prerouting, the routing decision, forward and postrouting, plus conntrack and NAT. Flowtable skips that work for packets of a flow it already knows. The 2017 proposal that introduced it reported the software fast path as faster than the classic path in the author's testbed ([below](#where-it-came-from)).

The kernel's [flowtable documentation](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst) describes it like this: once the first packets of a flow have gone through the normal forwarding path, a rule can add the flow to a table. The table is consulted at the ingress hook. A packet that matches an entry is rewritten and sent straight out, skipping the hooks after ingress. A packet that doesn't match follows the classic path. For flowtables without `flags offload`, XDP programs can also look the table up with the `bpf_xdp_flow_lookup` kfunc (added in [`391bb6594fd3`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=391bb6594fd3a567efb1cd3efc8136c78c4c9e31), v6.11).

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

A `flow add` rule in the forward chain of the classic path is what inserts a flow into the table. Only flows you select are added; nothing is offloaded unless a rule says so.

In the current code, a hit skips prerouting, forward and, except for IPsec flows, postrouting. It does not skip everything. The tc ingress hook runs before the flowtable. Software hits that aren't IPsec flows end in `dev_queue_xmit()`, so the netdev egress hook, tc egress and the qdisc still run on transmit. Packets that hardware forwards never reach the CPU, so they pass none of these.

The same infrastructure is also used by the tc `ct` action (`net/sched/act_ct.c`); this page covers the nftables side.

## Turning it on

The kernel documentation's example is a flowtable on two devices and one rule in the forward chain:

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

`flow add @f` is the nftables statement that calls `nft_flow_offload_eval()` in `net/netfilter/nft_flow_offload.c`. It is accepted only in a chain on the forward hook (`nft_flow_offload_validate()`). The example rule matches IPv4 TCP only; match on the protocols you want offloaded.

Once a flow is in the table, its later packets that hit the table are handled at ingress and never reach the forward chain at all. Every rule in the prerouting, forward and, except for IPsec flows, postrouting hooks stops seeing them, whether it sits before or after the `flow add` rule: the `counter` rule in the example stops counting, and so would a limit, mark or DSCP rule. Placement decides only which packets reach `flow add` in the first place: a rule earlier in the chain that accepts or drops a packet means `flow add` never runs for it. The packet that adds the flow keeps going down the chain.

The flowtable has its own `counter` flag. Without it, conntrack's packet and byte counts stop updating for packets that take the fast path. With it, they update only for conntrack entries created while accounting was enabled (`net.netfilter.nf_conntrack_acct`).

The kernel documentation recommends a lower priority number than any nftables ingress chain on the same device, so that the flowtable runs first. That is a choice: an ingress chain that runs after the flowtable never sees offloaded packets, and one that runs before it sees all of them that reach the CPU.

Except for IPsec routes, the real lower device behind any VLAN, PPPoE or bridge device has to be in the flowtable's device list, in both directions, or the flow isn't added. As the kernel documentation says, listing the real device is enough and the VLAN and PPPoE devices need not be listed. The code also requires it: listing only a VLAN, PPPoE or bridge device is not enough.

## How a flow gets in

The `flow add` statement runs on a packet in the forward path and checks, in `nft_flow_offload_eval()`, whether the flow is a candidate:

- **Protocol.** TCP, UDP, or GRE (forwarded GRE flows tracked by conntrack). For TCP the conntrack entry must be established and assured (`nf_conntrack_tcp_established()`) and the packet must not carry FIN or RST. UDP and GRE need only a confirmed entry. GRE needs `CONFIG_NF_CT_PROTO_GRE` and is accepted only without NAT and only for GRE version 0: the code tests the conntrack tuple's GRE key, which conntrack fills in only for version 1 (PPTP), and the comment says "No support for GRE v1".
- **No helper and no sequence adjustment.** A flow with a conntrack helper attached, with `IPS_SEQ_ADJUST` set, or with `IPS_NAT_CLASH` set is skipped. Packets that carry a security path (IPsec) or IPv4 options are skipped too (`nft_flow_offload_skip()`).
- **Confirmed.** The conntrack entry must already be confirmed.
- **Only once.** `test_and_set_bit(IPS_OFFLOAD_BIT, ...)` makes the first caller win, so two packets can't add the same flow twice.

If all of that holds, the kernel resolves the path in both directions (it reuses the route of the packet being processed and looks up the reverse route). Except for IPsec routes, path resolution can also reject the flow: the egress device it resolves to must be in the flowtable, and on an Ethernet device the next hop needs a neighbour entry in a valid state (`NUD_VALID`).

It then allocates a `struct flow_offload` that holds a reference to the conntrack entry, copies the SNAT and DNAT flags from the conntrack status, and inserts the entry. The entry has two tuples, one per direction, in one resizable hash table. The comment in `flow_offload_add()` notes that garbage collection walks only the original-direction entries, so that one is inserted last.

For TCP, `flow_offload_ct_tcp()` also sets the "be liberal" flag on the conntrack entry. The comment there gives the reason: conntrack will not see all packets any more, so it can't validate the TCP window. Nothing in the flowtable code clears that flag, so window tracking normally stays off for the rest of the connection's life, including after it returns to conntrack.

## What a hit does

The IPv4 hook is `nf_flow_offload_ip_hook()` in `net/netfilter/nf_flow_table_ip.c`. For each packet it:

1. Looks up the packet's tuple in the table. A miss returns `NF_ACCEPT` and the packet carries on down the classic path.
2. Checks the packet against the MTU recorded for the flow. A packet that is too big returns to the classic path, so the usual ICMP error can be generated.
3. Checks TCP flags (see below).
4. Checks that the cached route, if the flow keeps one, is still valid. If it isn't, the flow is torn down and the packet goes back to the classic path. Direct-mode flows without a tunnel keep no route, so a route or bridge forwarding-table change isn't noticed. The commit that added direct mode says that "if peer is moved to different bridge port, the connection will time out".
5. Strips any VLAN, PPPoE or IPIP tunnel header (IPIP since v6.19), applies the stored NAT rewrite, decrements the TTL, and updates the conntrack counters if the flowtable has `counter`.
6. Pushes any egress VLAN, PPPoE or tunnel header back on, builds the link-layer header with `dev_hard_header()` and calls `dev_queue_xmit()` on the egress device.

In neighbour mode the destination MAC comes from the neighbour entry for the next hop. In direct mode the kernel uses MAC addresses stored in the entry. The path code picks direct mode for PPPoE and bridge paths, and when hardware offload is on for an Ethernet device. A flow whose route has an IPsec transform goes out through `dst_output()` instead, which still runs the postrouting hook.

The IPv6 hook, `nf_flow_offload_ipv6_hook()`, does the same, with the hop limit in place of the TTL. Any extension header is a miss, because the next header has to be TCP, UDP or GRE. It strips IPv6-in-IPv6 tunnel headers (since v7.0). Mixed-family tunnels are not supported: [`d0107f381622`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d0107f38162279d9cb0e012210731176265f835d) says IPv4 over IPv6 and SIT tunnel offloading "is not enabled yet".

## How a flow leaves

The garbage-collection worker, `nf_flow_offload_work_gc()`, runs once a second and removes entries that have been torn down. Teardown is triggered by:

- **A timeout.** Each entry gets a deadline when it is added. For software flows every hit pushes the deadline out, at most once a second. The default is 30 seconds for TCP, UDP and GRE (GRE has no sysctl); the TCP and UDP values are the sysctls `net.netfilter.nf_flowtable_tcp_timeout` and `net.netfilter.nf_flowtable_udp_timeout` (`offload_timeout` in `nf_conntrack_proto_tcp.c` and `nf_conntrack_proto_udp.c`). Packets of a hardware flow mostly bypass the hook, so the collector asks the driver for statistics, once less than 90% of the timeout remains, and extends the deadline from the last-used time.
- **A dying conntrack entry or a stale route.** The collector tears the flow down (for a stale route only since v7.3, [`edd51a233438`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=edd51a23343870dbd7cedf6e2765c13cf7a5ccbc); before that only the hook noticed one). The hook tears the flow down, and drops that packet, when the egress device no longer exists or no neighbour entry can be found or created.
- **A device going down.** The `NETDEV_DOWN` notifier calls `nf_flow_table_cleanup()`.

TCP FIN and RST don't end the flow at once (since v6.14). The hook marks the flow `NF_FLOW_CLOSING` and the packet still takes the fast path. The flow stays in the software table, but a hardware entry is removed early. A later SYN on a closing flow tears it down, sets the conntrack state to close, and sends that packet to the classic path so conntrack can handle the reconnect. Otherwise the flow leaves by timeout.

Teardown clears the offload bit on the conntrack entry. A later forward-chain packet that matches the `flow add` rule can add the flow again. A TCP flow torn down by a SYN is in the close state, so it isn't added again until it is established.

While a flow is in the table, conntrack doesn't see its packets, so its timeout would run out. `flow_offload_add()` first sets it to a day. After that the garbage collector calls `nf_flow_table_extend_ct_timeout()`, which pushes it forward when less than five minutes remain. The new value depends on the protocol and state:

| Flow | Conntrack timeout is extended to |
|------|----------------------------------|
| UDP, GRE | a day |
| TCP established | a day |
| TCP FIN_WAIT, CLOSE_WAIT, LAST_ACK, TIME_WAIT | five minutes |
| TCP SYN_SENT, SYN_RECV, CLOSE | no extension |

The extension logic dates from [`03428ca5cee9`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=03428ca5cee9f0792edc996c06ce4514816af1fb) (v6.14) but never took effect until [`53b3e60edb67`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=53b3e60edb674b442b2b3bbdba484667b0f47a5d) (v7.2): it compared a relative value with the absolute `ct->timeout`, so the update never succeeded. It also did not handle GRE. Once a GRE entry's timeout fell below five minutes it hit a `WARN_ON_ONCE()`, and from v7.2 it also got a one-jiffy timeout, until [`46ecda278f6e`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=46ecda278f6eedffb2898d41e3e56757c996a41f) (v7.4-rc3). The function's comment calls the value "an arbitrary timeout large enough not to ever expire", which saves a check of the offload bit in the packet path.

When a flow is torn down, `flow_offload_fixup_ct()` hands it back to conntrack. For TCP it keeps the last state conntrack recorded (or sets close if the flow was closing). It clears the recorded maximum window and the max-ack flag. As the code comment says, without clearing the max-ack flag conntrack's TCP reset validation would fail. TCP and UDP flows also have their conntrack timeout lowered to the normal value for their state, less the flowtable timeout if the flow expired, and a closing TCP flow gets the close timeout. The timeout is only ever lowered, so an established TCP entry, whose normal timeout is five days, keeps whatever is left of its day. GRE flows are left as they are, so a GRE conntrack entry can keep a timeout of up to a day after it leaves the table.

## Hardware offload

If the device driver supports it, the flowtable can push entries to the NIC or switch. Add `flags offload;` to the flowtable definition. The kernel documentation says a workqueue adds the flows to hardware, so a few packets can still go through the software path until it runs.

The driver interface is the tc flow-block interface:

- **Binding.** Registering a flowtable's ingress hook on a device first calls the flowtable type's `setup` callback, `nf_flow_table_offload_setup()`. Without `flags offload` that only sets up the XDP path. With it, the callback binds a flow block to that device. If the device has `ndo_setup_tc`, the flowtable calls it with `TC_SETUP_FT`. Otherwise it goes through the indirect-block path, `flow_indr_dev_setup_offload()`. The driver adds its callback to the flowtable's block.
- **Per flow.** `nf_flow_table_offload.c` calls every callback with `TC_SETUP_CLSFLOWER` and a `flow_cls_offload` request, the same request type tc flower uses. The command is `FLOW_CLS_REPLACE` to add a flow (carrying a flow rule: match keys plus actions such as header rewrites), `FLOW_CLS_DESTROY` to remove it or `FLOW_CLS_STATS` to read its counters.
- **Drivers.** The in-tree drivers that handle `TC_SETUP_FT` are the mlx5 representor code, the MediaTek Ethernet and WED drivers, the mt76 Wi-Fi driver and the Airoha Ethernet driver. DSA user ports pass the command to the conduit device, and `netdevsim` accepts it but registers no callback.

Some operator-visible consequences:

- A device that can't offload makes the flowtable fail to load: the `setup` error is returned before the hook is registered. The `offload` flag can't be toggled on an existing flowtable.
- With `flags offload`, every Ethernet path uses direct mode, so a flow without a tunnel caches no route and a route change isn't noticed until the flow goes idle.
- Flows that go through an IPIP or IPv6-in-IPv6 tunnel stay in software: [`6c5dcab95f4c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6c5dcab95f4cd42a1648739ec9300fbb4b1a021f) (v7.2) skips the hardware offload for them.
- A hardware add that fails isn't reported: the flow keeps running in software, and the add is retried on later software hits. `[HW_OFFLOAD]` is set if the driver accepted at least one direction.
- The collector skips an entry whose hardware work is still queued (`NF_FLOW_PENDING`).

## Inspecting

`conntrack -L` shows `[OFFLOAD]` for flows in the software table and `[HW_OFFLOAD]` for flows in hardware, as the kernel documentation describes. For an offloaded entry the kernel leaves out the timeout and protocol state: ctnetlink skips them (`nf_conntrack_netlink.c`) and `/proc/net/nf_conntrack` skips the timeout and the TCP state (`nf_conntrack_standalone.c`, `nf_conntrack_proto_tcp.c`).

With `CONFIG_NF_FLOW_TABLE_PROCFS`, `/proc/net/stat/nf_flowtable` shows per-CPU counters of pending (queued, not yet completed) hardware add, delete and stats work; sum them across CPUs. It has no hit or miss counters. The two timeout sysctls are described above.

## Limits

- Changing or removing rules does not evict flows that are already in the table, including the `flow add` rule itself. A hit never reaches the forward chain, and every software hit pushes the deadline out, so a busy flow doesn't expire. A new drop, reject, rate-limit or mark rule in the forward chain doesn't apply to such flows either; only the stored NAT rewrite is applied. Flows leave when they go idle, when their conntrack entry is deleted (for example with `conntrack -D`), when a device goes down or the route goes stale, or when the flowtable is deleted. A reload that starts with `flush ruleset` deletes the flowtable, which tears down every flow in it, so they are evaluated again.
- Fragments, and packets that exceed the MTU, go through the classic path. The kernel documentation gives this as the reason: the transport header is missing for fragments, so no lookup is possible. Packets with IPv4 options, a TTL or hop limit of 1 or less, or GRE other than version 0 also go to the classic path. The commit that extended the GRE timeout, [`46ecda278f6e`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=46ecda278f6eedffb2898d41e3e56757c996a41f) (v7.4-rc3), notes that `ip6gre` tunnels with the default encapsulation limit carry a Destination Options header before GRE, which the flowtable does not parse, so their packets all take the classic path.
- The table is a cache. The kernel documentation warns that an entry can go stale if the destination MAC address or the egress device changes. It names two risky setups: software mode combined with bridging and IP forwarding, and hardware offload.
- The IP-layer hooks (prerouting and forward, and postrouting for flows without IPsec) don't see offloaded packets. A rule there, such as a counter or a log, won't match them.
- IPsec: packets that carry a security path never trigger an add. A flow whose route has an IPsec transform goes out through `dst_output()`, so postrouting still runs, and the device-list and neighbour checks don't apply to it.

## Where it came from

The design was posted to netfilter-devel by Pablo Neira Ayuso. LWN reproduces two of the postings, and the kernel documentation cites them.

- **3 November 2017**, [`[PATCH RFC,WIP 0/5] Flow offload infrastructure`](https://lwn.net/Articles/738214/) (Message-ID `<20171103152636.9967-1-pablo@netfilter.org>`). The cover letter describes a module with a hook at ingress, populated by an nftables action once a flow is established. It gives the hardware motivation: "Switches and NICs come with built-in flow table, I've been observing out of tree patches in OpenWRT/LEDE to integrate this into Netfilter for a little while." It reports a measurement: "I'm measuring here that the software flow table forwarding path is 2.5 faster than the classic forwarding path in my testbed." Its TODO list included IPv4 only, IPv4 SNAT only, no netns support and no flow counters, and the last patch added `ndo` hooks to populate a hardware flow table.
- **22 December 2017**, [`[PATCH nf-next,v3 0/7] Flow offload infrastructure`](https://lwn.net/Articles/742164/) (Message-ID `<20171222192732.13188-1-pablo@netfilter.org>`). The cover letter lists IPv6 and mixed IPv4/IPv6 support, hardware offload in a separate `nf_flow_table_hw` module, port translation and netns support. The hardware patch was tagged RFC, and the cover letter says "I will keep this one back until there's an initial driver that introduces flow table offload support".

The software flow table was committed on 8 January 2018 ([`ac2a66665e23`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ac2a66665e231847cab11b8c8e844ce43207dd2e) adds the generic infrastructure and [`a3c90f7a2323`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a3c90f7a2323b331ae816d5b0633e68148e25d04) the nftables expression) and first appeared in v4.16. Felix Fietkau reorganised the code in a series written in February 2018 and merged for v4.18, for example in [`1a999d899bc2`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1a999d899bc26abee26d70c10762c81b9d684d2b), which renamed `nf_flow_table.c` to `nf_flow_table_core.c`.

Hardware offload reached the tree in v5.5 through the tc flow-block interface rather than through the dedicated `ndo` hooks proposed in the RFC. Pablo Neira Ayuso added it in [`c29f74e0df7a`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=c29f74e0df7a02b8303bcdce93a7c0132d62577a), which called `ndo_setup_tc` with `TC_SETUP_BLOCK` and the callbacks with `TC_SETUP_FT`. The arrangement described above came from two fixes by wenxu in the same release, [`ee1bcfe01251`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ee1bcfe01251e8958b53de45d2b0c85e09dd2719) and [`e052901991ae`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e052901991ae21e15851bfc89c682bfcb39a4dcf). wenxu added the indirect path in [`b5140a36da78`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b5140a36da7876bc084a2c680c8dbc7438db2051) (v5.7).

## Differences from `nf_flowtable.rst`

The kernel documentation was last updated with new content in March 2021 (v5.13, [`143490cde566`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=143490cde5669e0151dff466a7c2cf70e2884fb7)); a build-warning fix followed the next day. As of v7.4-rc3, at least these statements in it no longer match the source:

- It says TCP RST and FIN packets are passed up to the classic path. Since [`fdbaf5163331`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fdbaf5163331342e90a2c29b87629021f4c15f0c) ("netfilter: flowtable: add CLOSING state", v6.14), they stay on the fast path and the flow enters the closing state. The commit message explains that the old behaviour "leads to packet races when restoring the conntrack state as well as late flow re-offload situations".
- It says hits are sent with `neigh_xmit()`. Direct mode has called `dev_queue_xmit()` since [`7a27f6ab4135`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7a27f6ab41356ecba47ec2bec6d635704c169779) (v5.13, the same day as the documentation update), and [`b5964aac51e0`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b5964aac51e0c286a50e68225e0dfcf11fb554cb) ("netfilter: flowtable: consolidate xmit path", v6.19) moved neighbour mode to it too.
- It says packets are not seen "from any of the Netfilter hooks coming after ingress". The netdev egress hook, added in [`42df6e1d221d`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=42df6e1d221dddc0f2acf2be37e68d553ad65f96) (v5.16, after the documentation was written), does see them, because every software hit that isn't an IPsec flow ends in `dev_queue_xmit()`.
- It says the rule adds the flow on "the TCP syn-ack packet". The code requires an established and assured conntrack entry. [`e5eaac2beb54`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e5eaac2beb54f0a16ff851125082d9faeb475572) (v5.18) added that check, and its message says the patch makes `nft_flow_offload` "skip packets in SYN_RECV state" and "postpones offload up to the next packet".
- It says the flowtable supports TCP and UDP. GRE has been accepted since [`4e8d9584d154`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4e8d9584d154479d357327f76d4e49486915c9c9) (v5.18).

## Further reading

- [`Documentation/networking/nf_flowtable.rst`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst) — the kernel's own description, with the VLAN, PPPoE, bridge and counter details and the versions that added them
- [`net/netfilter/nft_flow_offload.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c) — the `flow add` statement
- [`net/netfilter/nf_flow_table_path.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_path.c) — route and device resolution when a flow is added
- [`net/netfilter/nf_flow_table_core.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c) — the table, timeouts and garbage collection
- [`net/netfilter/nf_flow_table_ip.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c) — the IPv4 and IPv6 fast path
- [`net/netfilter/nf_flow_table_offload.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c) — hardware offload
- [`a3c90f7a2323`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a3c90f7a2323b331ae816d5b0633e68148e25d04) — netfilter: nf_tables: flow offload expression (Pablo Neira Ayuso, January 2018)
- The 2017 postings on LWN, [RFC of 3 November](https://lwn.net/Articles/738214/) and [v3 of 22 December](https://lwn.net/Articles/742164/) — the cover letters with the original rationale, which the kernel documentation cites
- [Netfilter Architecture](netfilter.md) — the hook framework flowtable bypasses
- [Connection Tracking](conntrack.md) — the entries flowtable keeps alive
- [nftables vs iptables](nftables-iptables.md) — how to write the ruleset
