# Flowtable: The Fast Path for Established Flows

> How the kernel lets established forwarded connections skip most of the netfilter hook path

## What it does

A router or NAT gateway sends every forwarded packet through the same hooks: prerouting, the routing decision, forward and postrouting, plus conntrack and NAT. Flowtable skips that work for packets of a flow it already knows.

The kernel's [flowtable documentation](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst) describes it like this: once the first packets of a flow have gone through the normal forwarding path, a rule can add the flow to a table. The table is consulted at the ingress hook. A packet that matches an entry is rewritten and sent straight out, so it skips the IP-layer hooks (prerouting, forward and, for most flows, postrouting). A packet that doesn't match follows the classic path. The same infrastructure is also used by the tc `ct` action (`net/sched/act_ct.c`); this page covers the nftables side.

```
                  ingress hook
        ┌──────────────────────────────┐
        │       flowtable lookup       │
        └─┬──────────────────────────┬─┘
          │ hit                      │ miss or fall back
          ▼                          ▼
┌───────────────────┐     ┌─────────────────────┐
│  rewrite headers, │     │    classic path:    │
│    send out the   │     │ prerouting, forward,│
│   egress device   │     │     postrouting     │
└───────────────────┘     └─────────────────────┘
```

Only flows you select are added. Nothing is offloaded unless a rule says so.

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

`flow add @f` is the nftables statement that calls `nft_flow_offload_eval()` in `net/netfilter/nft_flow_offload.c`. Once a flow is in the table, the `counter` rule stops counting its packets, because they no longer reach the forward chain. Give the flowtable a lower priority number than any nftables ingress chain on the same device so that it runs first. The statement is accepted only in a chain on the forward hook (`nft_flow_offload_validate()`), and for ordinary routed paths every device a flow can leave through has to be in the flowtable's device list, or the flow isn't added.

## How a flow gets in

The `flow add` statement runs on a packet in the forward path and checks, in `nft_flow_offload_eval()`, whether the flow is a candidate:

- **Protocol.** TCP, UDP, or GRE. For TCP the conntrack entry must be established and assured (`nf_conntrack_tcp_established()`) and the packet must not carry FIN or RST. GRE needs `CONFIG_NF_CT_PROTO_GRE` and is accepted only without NAT and only for GRE version 0: the code tests the conntrack tuple's GRE key, which conntrack fills in only for version 1 (PPTP), and the comment says "No support for GRE v1".
- **No helper and no sequence adjustment.** A flow with a conntrack helper attached, with `IPS_SEQ_ADJUST` set, or with `IPS_NAT_CLASH` set is skipped. Packets that carry a security path (IPsec) or IPv4 options are skipped too (`nft_flow_offload_skip()`).
- **Confirmed.** The conntrack entry must already be confirmed.
- **Only once.** `test_and_set_bit(IPS_OFFLOAD_BIT, ...)` makes the first caller win, so two packets can't add the same flow twice.

If all of that holds, the kernel resolves the path in both directions (it reuses the route of the packet being processed and looks up the reverse route), allocates a `struct flow_offload` that holds a reference to the conntrack entry, copies the SNAT and DNAT flags from the conntrack status, and inserts the entry. The entry has two tuples, one per direction, in one resizable hash table. The comment in `flow_offload_add()` notes that garbage collection walks only the original-direction entries, so that one is inserted last. For ordinary routed paths, path resolution can also reject the flow: the egress device it resolves to must be in the flowtable, and on an Ethernet device the next hop needs a neighbour entry in a valid state (`NUD_VALID`).

For TCP, `flow_offload_ct_tcp()` also sets the "be liberal" flag on the conntrack entry. The comment there gives the reason: conntrack will not see all packets any more, so it can't validate the TCP window.

## What a hit does

The IPv4 hook is `nf_flow_offload_ip_hook()` in `net/netfilter/nf_flow_table_ip.c`. For each packet it:

1. Looks up the packet's tuple in the table. A miss returns `NF_ACCEPT` and the packet carries on down the classic path.
2. Checks the packet against the MTU recorded for the flow. A packet that is too big returns to the classic path, so the usual ICMP error can be generated.
3. Checks TCP flags (see below).
4. Checks that the cached route, if the flow keeps one, is still valid. If it isn't, the flow is torn down and the packet goes back to the classic path.
5. Strips any VLAN, PPPoE or IP-in-IP tunnel header, applies the stored NAT rewrite, decrements the TTL, and updates the conntrack counters if the flowtable has `counter`.
6. Pushes any egress VLAN, PPPoE or tunnel header back on, builds the link-layer header with `dev_hard_header()` and calls `dev_queue_xmit()` on the egress device. In neighbour mode the destination MAC comes from the neighbour entry for the next hop. In direct mode the kernel uses MAC addresses stored in the entry. The path code picks direct mode for PPPoE and bridge paths, and when hardware offload is on for an Ethernet device. A flow whose route has an IPsec transform goes out through `dst_output()` instead, which still runs the postrouting hook.

The IPv6 hook, `nf_flow_offload_ipv6_hook()`, does the same, with the hop limit in place of the TTL and IPv6-in-IPv6 as the tunnel. Any extension header is a miss, because the next header has to be TCP, UDP or GRE.

## How a flow leaves

The garbage-collection worker, `nf_flow_offload_work_gc()`, runs once a second and removes entries that have been torn down. Teardown is triggered by:

- **A timeout.** Each entry gets a deadline when it is added. For software flows every hit pushes the deadline out, at most once a second. The default is 30 seconds for TCP, UDP and GRE; the TCP and UDP values are the sysctls `nf_flowtable_tcp_timeout` and `nf_flowtable_udp_timeout` (`offload_timeout` in `nf_conntrack_proto_tcp.c` and `nf_conntrack_proto_udp.c`). Packets of a hardware flow mostly bypass the hook, so the collector asks the driver for statistics, once less than 90% of the timeout remains, and extends the deadline from the last-used time.
- **A dying conntrack entry or a stale route.** The collector tears the flow down. The hook tears the flow down, and drops that packet, when the egress device no longer exists or no neighbour entry can be found or created.
- **A device going down.** The `NETDEV_DOWN` notifier calls `nf_flow_table_cleanup()`.

TCP FIN and RST don't end the flow at once. The hook marks the flow `NF_FLOW_CLOSING` and the packet still takes the fast path. The flow stays in the software table, but a hardware entry is removed early. A later SYN on a closing flow tears it down, sets the conntrack state to close, and sends that packet to the classic path so conntrack can handle the reconnect. Otherwise the flow leaves by timeout.

While a flow is in the table, conntrack doesn't see its packets, so its timeout would run out. `flow_offload_add()` first sets it to a day. After that the garbage collector calls `nf_flow_table_extend_ct_timeout()`, which pushes it forward when less than five minutes remain: a day for UDP and GRE, and for TCP a value that depends on the state (a day when established, five minutes in the closing states, no extension in the SYN states or close). Its comment calls the value "an arbitrary timeout large enough not to ever expire", which saves a check of the offload bit in the packet path.

When a flow is torn down, `flow_offload_fixup_ct()` hands it back to conntrack. For TCP it keeps the last state conntrack recorded (or sets close if the flow was closing) and clears the recorded maximum window, because otherwise, as the code comment says, conntrack's TCP reset validation would fail. TCP and UDP flows also have the conntrack timeout cut back to the normal value for their state, less the flowtable timeout if the flow expired. A closing TCP flow gets the close timeout. GRE flows are left as they are.

## Hardware offload

If the device driver supports it, the flowtable can push entries to the NIC or switch. Add `flags offload;` to the flowtable definition. The kernel documentation says a workqueue adds the flows to hardware, so a few packets can still go through the software path until it runs.

In the code, `net/netfilter/nf_flow_table_offload.c` sends the driver three commands: `FLOW_CLS_REPLACE` to add a flow, `FLOW_CLS_DESTROY` to remove it and `FLOW_CLS_STATS` to read its counters. Adding builds a flow rule, which is a set of match keys and actions such as header rewrites. Pablo Neira Ayuso added hardware offload in [`c29f74e0df7a`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=c29f74e0df7a02b8303bcdce93a7c0132d62577a) (November 2019). The `NF_FLOW_PENDING` bit marks an entry whose work is queued. Paul Blakey added it as `NF_FLOW_HW_PENDING` in [`2c8897953f3b`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2c8897953f3b2ff5498f3f275708a742bfcdbc24) (May 2020). The garbage collector's skip of pending entries and the rename came from [`7c549fb7eecd`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7c549fb7eecd01fdba7c0d12c01da876ef8a3214) (September 2026).

`conntrack -L` shows `[OFFLOAD]` for flows in the software table and `[HW_OFFLOAD]` for flows in hardware.

## Limits

- Fragments, and packets that exceed the MTU, go through the classic path. The kernel documentation gives this as the reason: the transport header is missing for fragments, so no lookup is possible. Packets with IPv4 options, a TTL or hop limit of 1 or less, or GRE other than version 0 also go to the classic path.
- The table is a cache. The kernel documentation warns that an entry can go stale if the destination MAC address or the egress device changes. It names two risky setups: software mode combined with bridging and IP forwarding, and hardware offload.
- The IP-layer hooks (prerouting and forward, and postrouting for flows without IPsec) don't see offloaded packets. A rule there, such as a counter or a log, won't match them.

## Where the in-tree documentation is behind the code

The kernel documentation was last substantially updated in March 2021 ([`143490cde566`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=143490cde5669e0151dff466a7c2cf70e2884fb7)). As of v7.4-rc3, four statements in it no longer match the source:

- It says TCP RST and FIN packets are passed up to the classic path. Since [`fdbaf5163331`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fdbaf5163331342e90a2c29b87629021f4c15f0c) ("netfilter: flowtable: add CLOSING state", January 2025), they stay on the fast path and the flow enters the closing state. The commit message explains that the old behaviour "leads to packet races when restoring the conntrack state as well as late flow re-offload situations".
- It says hits are sent with `neigh_xmit()`. Direct mode has called `dev_queue_xmit()` since [`7a27f6ab4135`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7a27f6ab41356ecba47ec2bec6d635704c169779) (March 2021), and [`b5964aac51e0`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b5964aac51e0c286a50e68225e0dfcf11fb554cb) ("netfilter: flowtable: consolidate xmit path", October 2025) moved neighbour mode to it too, as described above.
- It says the rule adds the flow on "the TCP syn-ack packet". The code requires an established and assured conntrack entry. A SYN-ACK passes while conntrack still has the entry in SYN_RECV, so it can't qualify. That check came with [`e5eaac2beb54`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e5eaac2beb54f0a16ff851125082d9faeb475572) ("netfilter: flowtable: fix TCP flow teardown", May 2022).
- It says the flowtable supports TCP and UDP. GRE has been accepted since [`4e8d9584d154`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4e8d9584d154479d357327f76d4e49486915c9c9) (February 2022).

## Further reading

- [`Documentation/networking/nf_flowtable.rst`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst) — the kernel's own description, with the VLAN, PPPoE, bridge and counter details and the versions that added them
- [`net/netfilter/nft_flow_offload.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nft_flow_offload.c) — the `flow add` statement
- [`net/netfilter/nf_flow_table_core.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_core.c) — the table, timeouts and garbage collection
- [`net/netfilter/nf_flow_table_ip.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_ip.c) — the IPv4 and IPv6 fast path
- [`net/netfilter/nf_flow_table_offload.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/netfilter/nf_flow_table_offload.c) — hardware offload
- [`a3c90f7a2323`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a3c90f7a2323b331ae816d5b0633e68148e25d04) — netfilter: nf_tables: flow offload expression (Pablo Neira Ayuso, January 2018)
- LWN articles [738214](https://lwn.net/Articles/738214/) and [742164](https://lwn.net/Articles/742164/), which the kernel documentation cites as its basis
- [Netfilter Architecture](netfilter.md) — the hook framework flowtable bypasses
- [Connection Tracking](conntrack.md) — the entries flowtable keeps alive
- [nftables vs iptables](nftables-iptables.md) — how to write the ruleset
