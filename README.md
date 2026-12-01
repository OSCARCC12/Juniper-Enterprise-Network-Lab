# Multi-Device Enterprise Network Lab

A physical Juniper lab connecting a core router, stateful firewalls, and access switches. The lab uses point-to-point IPv4 links, single-area OSPF, IPsec site-to-site VPN connectivity, VLAN-based segmentation, and wireless services.

## Lab hardware

![Physical Juniper network lab hardware](docs/images/01-physical-topology.jpeg)

## Topology

This diagram represents the current work-in-progress network design:

![Juniper enterprise network topology](docs/images/Juniper%20Enterprise%20Network%20Topology.png)

> **Status:** This is a planned/working topology. Interfaces, addressing, VLANs, tunnel endpoints, and services should be verified against the live device configurations before deployment or use.

### Topology summary

- A Juniper M7i core router provides the WAN/transit backbone.
- The HQ and branch sites connect to the M7i through SRX100 gateway devices.
- An IPsec tunnel provides encrypted connectivity between the HQ and branch SRX100 gateways.
- The HQ network uses a Juniper EX3400 core/distribution switch.
- The branch network uses a Juniper EX2200-C access switch.
- The Fujitsu server provides internal services at HQ.
- Branch workstations connect through the EX2200-C corporate network.
- A Cisco AIR-CAP2600i provides corporate and guest wireless SSIDs, with PoE supplied from the EX2200-C.

## Topology and addressing

```mermaid
flowchart LR
    M7i[Juniper M7i<br/>m7i-lab<br/>fe-0/1/0.0 · 10.0.0.1/30]
    SRX[Juniper SRX100<br/>srx100-lab<br/>fe-0/0/0.0 · 10.0.0.2/30 · transit<br/>fe-0/0/1.0 · 10.0.0.5/30 · trust]
    EX[Juniper EX2200-C<br/>ex2200c-lab<br/>ge-0/0/0.0 · 10.0.0.6/30<br/>lo0.0 · 10.255.255.3/32]
    M7i ---|10.0.0.0/30 · OSPF Area 0| SRX
    SRX ---|10.0.0.4/30 · OSPF Area 0| EX
```

| Link / purpose | Device interface | Address | SRX zone |
|---|---|---:|---|
| Core ↔ firewall (`10.0.0.0/30`) | M7i `fe-0/1/0.0` | `10.0.0.1/30` | — |
| | SRX100 `fe-0/0/0.0` | `10.0.0.2/30` | `transit` |
| Firewall ↔ switch (`10.0.0.4/30`) | SRX100 `fe-0/0/1.0` | `10.0.0.5/30` | `trust` |
| | EX2200-C `ge-0/0/0.0` | `10.0.0.6/30` | — |
| Switch loopback / router ID | EX2200-C `lo0.0` | `10.255.255.3/32` | — |

All three devices run OSPF in Area `0.0.0.0` on the transit links.

## Verification results

Screenshots are stored in [`docs/images/`](docs/images/).

### Interface status and IP binding

The routed interfaces were checked for physical carrier and IPv4 bindings before verifying routing.

![SRX100 interface status](docs/images/srx100-interface-status.png)

![EX2200-C routed interface status](docs/images/ex2200c-interface-status.png)

### Direct point-to-point connectivity

The EX2200-C successfully pinged its directly connected SRX100 neighbor at `10.0.0.5` on `10.0.0.4/30`.

![EX2200-C point-to-point pings](docs/images/ex2200c-point-to-point-pings.png)

### OSPF adjacency

The SRX100 maintains two OSPF adjacencies, both in `Full` state: `10.0.0.1` via `fe-0/0/0.0` and `10.0.0.6` via `fe-0/0/1.0`.

![SRX100 OSPF neighbors reach Full state](docs/images/srx100-ospf-neighbors-full.png)

### OSPF route propagation

The EX2200-C learns the core-side `10.0.0.0/30` network through `10.0.0.5` on `ge-0/0/0.0`.

![EX2200-C OSPF learned routes](docs/images/ex2200c-05-ospf-learned-routes.png)

The supplied route output also shows `10.0.0.8/30` via `10.0.0.5`. This is an additional observed OSPF route not represented in the addressing plan above; identify its originating interface/network before treating it as part of the topology.

### SRX inter-zone policy

The lab policies permit traffic from `trust` to `transit` and from `transit` to `trust`. The following image documents a firewall policy rule.

![SRX100 firewall policy rule](docs/images/srx100-firewall-policy-rule.png)

> **Security warning:** These sample policies match any source, destination, and application. They are intentionally permissive for an isolated learning lab. Do not deploy them in production; restrict sources, destinations, applications, scheduling, and logging in real environments.

### End-to-end reachability

Before applying the policy, a ping from the EX2200-C to the M7i address `10.0.0.1` failed. After policy configuration, replies were received with no packet loss.

![EX2200-C end-to-end ping success](docs/images/ex2200c-end-to-end-ping-success.png)

### Physical topology captures

![M7i physical topology](docs/images/m7i-physical-topology.png)

## Configuration examples

The device snippets are kept separately:

- [M7i core router](configs/m7i-lab.conf)
- [SRX100 firewall](configs/srx100-lab.conf)
- [EX2200-C access switch](configs/ex2200c-lab.conf)

These are example `set` commands, not complete device backups. Review the current configuration and platform/Junos release before applying. Use `show | compare` and `commit check` before committing changes.

The EX2200-C uplink must be a routed Layer 3 interface. Review its current configuration and remove conflicting switchport configuration only if appropriate. Set root authentication interactively rather than storing passwords or hashes in this repository.

## Safe shutdown

Halt each Junos device before removing power to reduce the risk of filesystem corruption:

```text
request system halt
```

Wait for the console message `The operating system has halted. Press any key to reboot.` before switching off the unit.

## Troubleshooting notes

- The network IDs of the `/30` links are `10.0.0.0` and `10.0.0.4`. Their usable endpoint addresses are `.1`/`.2` and `.5`/`.6`, respectively.
- `Admin up` does not guarantee physical link. Check both peer interfaces, cabling, and port selection for `Link up`.
- An OSPF route or adjacency does not ensure end-to-end traffic is permitted. Check the SRX zone assignments and policies.
- The lab notes report an M7i `dfwd` commit-check issue associated with old logical-system configuration. Inspect dependencies carefully; do not remove logical systems unless confirmed obsolete.
