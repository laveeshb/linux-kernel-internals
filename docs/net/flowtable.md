# Flowtable: The Fast Path for Established Flows

> How the kernel lets established forwarded connections skip most of the netfilter hook path

## What it does

A router or NAT gateway sends every forwarded packet through the same hooks: prerouting, routing, forward, postrouting, plus conntrack and NAT. Flowtable skips that work for packets of a flow it already knows.

The kernel's [flowtable documentation](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/networking/nf_flowtable.rst) describes it like this: once the first packets of a flow have gone through the normal forwarding path, a rule can add the flow to a table. The table is consulted at the ingress hook. A packet that matches an entry is rewritten and sent straight out, so it never reaches the hooks after ingress. A packet that doesn't match follows the classic path.

```
                   ingress hook
             ┌─────────────────────┐
             │   flowtable lookup  │
             └─────────────────────┘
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

`flow add @f` is the nftables statement that calls `nft_flow_offload_eval()` in `net/netfilter/nft_flow_offload.c`. Once a flow is in the table, the `counter` rule stops counting its packets, because they no longer reach the forward chain. Give the flowtable a lower priority number than any nftables ingress chain on the same device so that it runs first.

## How a flow gets in

The `flow add` statement runs on a packet in the forward path and checks, in `nft_flow_offload_eval()`, whether the flow is a candidate:

- **Protocol.** TCP, UDP, or GRE. For TCP the conntrack entry must be established and the packet must not carry FIN or RST. GRE is accepted only without NAT and without a GRE key.
- **No helper and no sequence adjustment.** A flow with a conntrack helper attached, with `IPS_SEQ_ADJUST` set, or with `IPS_NAT_CLASH` set is skipped. Packets that carry a security path (IPsec) or IPv4 options are skipped too (`nft_flow_offload_skip()`).
- **Confirmed.** The conntrack entry must already be confirmed.
- **Only once.** `test_and_set_bit(IPS_OFFLOAD_BIT, ...)` makes the first caller win, so two packets can't add the same flow twice.

If all of that holds, the kernel looks up the route in both directions, allocates a `struct flow_offload` that holds a reference to the conntrack entry, copies the SNAT and DNAT flags from the conntrack status, and inserts the entry. The entry has two tuples, one per direction, in one resizable hash table. The comment in `flow_offload_add()` notes that garbage collection walks only the original-direction entries, so that one is inserted last.

For TCP, `flow_offload_ct_tcp()` also sets the "be liberal" flag on the conntrack entry. The comment there gives the reason: conntrack will not see all packets any more, so it can't validate the TCP window.

## What a hit does

The IPv4 hook is `nf_flow_offload_ip_hook()` in `net/netfilter/nf_flow_table_ip.c`. For each packet it:

1. Looks up the packet's tuple in the table. A miss returns `NF_ACCEPT` and the packet carries on down the classic path.
2. Checks the packet against the MTU recorded for the flow. A packet that is too big returns to the classic path, so the usual ICMP error can be generated.
3. Checks TCP flags (see below).
4. Strips any VLAN or PPPoE header, applies the stored NAT rewrite, decrements the TTL, and updates the conntrack counters if the flowtable has `counter`.
5. Builds the Ethernet header itself and calls `dev_queue_xmit()` on the egress device. In neighbour mode the destination MAC comes from the neighbour entry for the next hop. In direct mode the kernel uses MAC addresses stored in the entry. The path code picks direct mode for PPPoE and bridge paths, and when hardware offload is on for an Ethernet device.

The IPv6 hook, `nf_flow_offload_ipv6_hook()`, does the same.

## How a flow leaves

A flow leaves the table in one of these ways, all handled by a garbage-collection worker that runs once a second (`nf_flow_offload_work_gc()`):

- **It times out.** Each entry gets a deadline when it is added, and every hit pushes the deadline out. The default for TCP and UDP is 30 seconds (`offload_timeout` in `nf_conntrack_proto_tcp.c` and `nf_conntrack_proto_udp.c`). The refresh happens at most once a second per flow.
- **Conntrack entry is dying, or the cached route is no longer valid.** The collector tears the flow down.
- **TCP FIN or RST.** The hook marks the flow `NF_FLOW_CLOSING`. The packet itself still takes the fast path. The flow stays in the software table, but a hardware entry is removed early. A later SYN on a closing flow tears it down, sets the conntrack state to close, and sends that packet to the classic path so conntrack can handle the reconnect.

While a flow is in the table, conntrack doesn't see its packets, so its timeout would run out. `nf_flow_table_extend_ct_timeout()` pushes the conntrack timeout forward. Its comment explains the choice of a large fixed value: it saves a check of the offload bit in the packet path.

When a flow is torn down, `flow_offload_fixup_ct()` hands it back to conntrack. For TCP it restores the last state conntrack recorded (or close, if the flow was closing), clears the window-tracking data that went stale because conntrack never saw the packets, and refreshes the conntrack timeout.

## Hardware offload

If the device driver supports it, the flowtable can push entries to the NIC or switch. Add `flags offload;` to the flowtable definition. The kernel documentation says a workqueue adds the flows to hardware, so a few packets can still go through the software path until it runs.

In the code, `net/netfilter/nf_flow_table_offload.c` turns each entry into a flow rule, which is a set of match keys and actions such as header rewrites, and hands it to the driver as `FLOW_CLS_REPLACE`, `FLOW_CLS_DESTROY` or `FLOW_CLS_STATS`. The `NF_FLOW_PENDING` bit marks an entry whose work is queued, and the garbage collector leaves it alone until the work finishes. Pablo Neira Ayuso added this in [`c29f74e0df7a`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=c29f74e0df7a02b8303bcdce93a7c0132d62577a) (November 2019).

`conntrack -L` shows `[OFFLOAD]` for flows in the software table and `[HW_OFFLOAD]` for flows in hardware.

## Limits

- Fragments, and packets that exceed the MTU, go through the classic path. The kernel documentation gives this as the reason: the transport header is missing for fragments, so no lookup is possible.
- The table is a cache. The kernel documentation warns that an entry can go stale if the destination MAC address or the egress device changes. It names two risky setups: software mode combined with bridging and IP forwarding, and hardware offload.
- The classic hooks after ingress don't see offloaded packets. A rule there, such as a counter or a log, won't match them.

## Where the in-tree documentation is behind the code

The kernel documentation was written for the original design. Two statements in it no longer match the source in the tree I read (v7.4-rc3-803):

- It says TCP RST and FIN packets are passed up to the classic path. Since [`fdbaf5163331`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fdbaf5163331342e90a2c29b87629021f4c15f0c) ("netfilter: flowtable: add CLOSING state", January 2025), they stay on the fast path and the flow enters the closing state. The commit message explains that the old behaviour "leads to packet races when restoring the conntrack state as well as late flow re-offload situations".
- It says hits are sent with `neigh_xmit()`. The IPv4 and IPv6 code now builds the header and calls `dev_queue_xmit()` as described above.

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
