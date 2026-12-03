# EX4300 integration

The EX4300 (`ex4300-lab`) is added as a routed Layer 3 neighbor of the SRX100. It joins the existing M7i, SRX100, and EX2200-C lab routing domain through a dedicated `/30` point-to-point link. The example configuration snippets are in [`configs/ex4300-lab.conf`](../configs/ex4300-lab.conf) and [`configs/srx100-lab.conf`](../configs/srx100-lab.conf).

## Link and addressing

| Endpoint | Interface | Address | Role |
|---|---|---:|---|
| SRX100 `srx100-lab` | `fe-0/0/2.0` | `10.0.0.9/30` | `trust` zone |
| EX4300 `ex4300-lab` | `ge-0/0/0.0` | `10.0.0.10/30` | Routed Layer 3 interface |
| EX4300 loopback / router ID | `lo0.0` | `10.255.255.4/32` | Router ID `10.255.255.4` |

The link network is `10.0.0.8/30` and participates in OSPF Area `0.0.0.0`. Keep `10.0.0.1/30` on M7i `fe-0/1/0.0`; remove any stale `10.0.0.9/30` configuration from that M7i interface because `.9` is assigned to SRX100 `fe-0/0/2.0`.

## Configuration evidence

The repository includes a redacted capture of the EX4300 `set` configuration as additional evidence for the documented hostname, loopback/router ID, routed uplink, and OSPF setup:

![Redacted EX4300 configuration commands](images/ex4300-lab-config-set-redacted.png)

The canonical, copyable example remains [`configs/ex4300-lab.conf`](../configs/ex4300-lab.conf). The screenshot supplements that text configuration; it is not a substitute for checking the live device. Before publishing full configuration captures, verify password hashes and personal user details are removed.

## SRX100 zones and policy

Both SRX switch-facing links (`fe-0/0/1.0` at `10.0.0.5/30` and `fe-0/0/2.0` at `10.0.0.9/30`) are assigned to `trust`. Enable OSPF and ping as host-inbound traffic on the new interface and include it in OSPF Area `0.0.0.0`.

Keep the existing `allow-trust-to-transit` and `allow-transit-to-trust` inter-zone policies. Add `allow-intra-trust` from `trust` to `trust`, permitting any source, destination, and application for this isolated lab. This policy allows traffic between the EX2200-C and EX4300 links; without it, the SRX can drop the switch-to-switch traffic even when routing and OSPF are functioning.

> **Security note:** These any/any permit policies are for an isolated learning lab only. Restrict addresses and applications appropriately before using similar rules in a production network.

## Verification

Run the following operational commands after checking and committing the intended candidate configuration:

```text
show interfaces terse fe-0/0/2
show ospf neighbor
show route protocol ospf
```

Expected results:

- The SRX100 and EX4300 form an OSPF `Full` adjacency. On the EX4300, the SRX neighbor is `10.0.0.9` via `ge-0/0/0.0`.
- The EX4300 learns `10.0.0.0/30` and `10.0.0.4/30` through OSPF.
- Pings from the EX4300 at `10.0.0.10` to the M7i at `10.0.0.1` and EX2200-C at `10.0.0.6` succeed with 0% packet loss.

Example tests:

```text
ping 10.0.0.1 count 4
ping 10.0.0.6 count 4
```

## Troubleshooting: EX4300-to-EX2200-C traffic

During testing, the EX4300 could reach the M7i upstream, but traffic between the EX4300 and EX2200-C was initially dropped. Both SRX100 switch-facing interfaces (`fe-0/0/1.0` and `fe-0/0/2.0`) belonged to the `trust` zone. Sharing a zone did not, in this lab, guarantee that routed traffic between those interfaces would pass: intra-zone policy evaluation still applied. The existing `trust`-to-`transit` and `transit`-to-`trust` policies enabled upstream communication, but did not permit traffic from `trust` back to `trust`.

The issue was resolved by committing an explicit `from-zone trust to-zone trust` policy named `allow-intra-trust` that permits the required source, destination, and application traffic. For this isolated lab the example uses `any` matches; production policies should be narrowed to the actual endpoints and services.

If the EX4300-to-EX2200-C ping times out, check OSPF routes and both switch-facing interfaces' `trust` zone membership first, then inspect the SRX `allow-intra-trust` policy and its counters. Confirm the source and destination addresses are correct. The documented successful test is `10.0.0.10` (EX4300) to `10.0.0.6` (EX2200-C), with 0% packet loss after the policy was applied.

## Management isolation

Lab management is performed through device consoles. Keep the home network (`192.168.4.x`) isolated from the lab addressing (`10.0.0.x`); do not add a home-network route or bridge to these lab subnets as part of this configuration.

## Screenshot evidence

Place verification captures in [`images/`](images/) with these filenames:

- `ex4300-lab-config-set-redacted.png` — redacted EX4300 configuration capture shown above.
- `ex4300-lab-show-ospf-neighbor.png`
- `ex4300-lab-show-route-ospf.png`
- `ex4300-lab-ping-ex2200c-10-0-0-6.png`

The README embeds the verification assets, and [`images/README.md`](images/README.md) tracks the expected evidence. Before publishing any full configuration screenshot, redact password hashes, personal usernames or user details, tokens, and other sensitive data.
