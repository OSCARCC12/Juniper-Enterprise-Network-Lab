# Multi-Device Enterprise Network Lab

A physical Juniper lab connecting a core router, stateful firewalls, and access switches. The lab uses point-to-point IPv4 links, single-area OSPF, IPsec site-to-site VPN connectivity, and VLAN-based switching. The current lab topology and integration of the EX4300 are documented below.

## Lab hardware

![Physical Juniper network lab hardware](docs/images/01-physical-topology.jpeg)

## Topology

This diagram represents the current work-in-progress network design:

![Juniper enterprise network topology](docs/images/Juniper%20Enterprise%20Network%20Topology.png)

> **Status:** This is a working lab topology. Verify interfaces, addressing, VLANs, tunnel endpoints, and services against live device configurations before deployment or use.

### Topology summary

- A Juniper M7i core router provides the WAN/transit backbone.
- The SRX100 connects to the M7i through the transit link and connects the EX2200-C and EX4300 through separate trust-zone links.
- The HQ and branch sites connect to the M7i through SRX100 gateway devices; an IPsec tunnel provides encrypted connectivity between the HQ and branch SRX100 gateways.
- The HQ network uses a Juniper EX3400 core/distribution switch.
- The branch network uses a Juniper EX2200-C access switch; the EX4300 is an additional routed switch in the lab.
- The Fujitsu server provides internal services at HQ. Branch workstations connect through the EX2200-C corporate network.
- A Cisco AIR-CAP2600i provides corporate and guest wireless SSIDs, with PoE supplied from the EX2200-C.

## Topology and addressing

```mermaid
flowchart LR
    M7i[Juniper M7i<br/>m7i-lab<br/>fe-0/1/0.0 · 10.0.0.1/30]
    SRX[Juniper SRX100<br/>srx100-lab<br/>fe-0/0/0.0 · 10.0.0.2/30 · transit<br/>fe-0/0/1.0 · 10.0.0.5/30 · trust<br/>fe-0/0/2.0 · 10.0.0.9/30 · trust]
    EX22[Juniper EX2200-C<br/>ex2200c-lab<br/>ge-0/0/0.0 · 10.0.0.6/30<br/>lo0.0 · 10.255.255.3/32]
    EX43[Juniper EX4300<br/>ex4300-lab<br/>ge-0/0/0.0 · 10.0.0.10/30<br/>lo0.0 · 10.255.255.4/32]
    M7i ---|10.0.0.0/30 · OSPF Area 0| SRX
    SRX ---|10.0.0.4/30 · OSPF Area 0| EX22
    SRX ---|10.0.0.8/30 · OSPF Area 0| EX43
```

| Link / purpose | Device interface | Address | SRX zone |
|---|---|---:|---|
| Core ↔ firewall (`10.0.0.0/30`) | M7i `fe-0/1/0.0` | `10.0.0.1/30` | — |
| | SRX100 `fe-0/0/0.0` | `10.0.0.2/30` | `transit` |
| Firewall ↔ EX2200-C (`10.0.0.4/30`) | SRX100 `fe-0/0/1.0` | `10.0.0.5/30` | `trust` |
| | EX2200-C `ge-0/0/0.0` | `10.0.0.6/30` | — |
| Firewall ↔ EX4300 (`10.0.0.8/30`) | SRX100 `fe-0/0/2.0` | `10.0.0.9/30` | `trust` |
| | EX4300 `ge-0/0/0.0` | `10.0.0.10/30` | — |
| Switch loopback / router ID | EX2200-C `lo0.0` | `10.255.255.3/32` | — |
| Switch loopback / router ID | EX4300 `lo0.0` | `10.255.255.4/32` | — |

All four devices participate in OSPF Area `0.0.0.0` on the routed links. The M7i keeps `10.0.0.1/30` on `fe-0/1/0.0`; the retired `10.0.0.9/30` address belongs only to the SRX100–EX4300 link and must not remain configured on the M7i.

The home network (`192.168.4.x`) is kept isolated from the lab subnets (`10.0.0.x`). Console-based device management is used for this lab.

For the EX4300-specific configuration, policy behavior, and troubleshooting notes, see [EX4300 integration](docs/ex4300-integration.md).

## Verification results

Screenshots are stored in [`docs/images/`](docs/images/). See the [screenshot checklist](docs/images/README.md) for expected filenames and publication safety checks.

### Interface status and IP binding

The routed interfaces were checked for physical carrier and IPv4 bindings before verifying routing.

![SRX100 interface status](docs/images/srx100-interface-status.png)

![EX2200-C routed interface status](docs/images/ex2200c-interface-status.png)

### Direct point-to-point connectivity

The EX2200-C successfully pinged its directly connected SRX100 neighbor at `10.0.0.5` on `10.0.0.4/30`.

![EX2200-C point-to-point pings](docs/images/ex2200c-point-to-point-pings.png)

### OSPF adjacency

The SRX100 maintains OSPF adjacencies to the M7i (`10.0.0.1`), EX2200-C (`10.0.0.6`), and EX4300 (`10.0.0.10`). The EX4300–SRX100 adjacency is expected to reach `Full` via `ge-0/0/0.0` on the EX4300.

![SRX100 OSPF neighbors reach Full state](docs/images/srx100-ospf-neighbors-full.png)

![EX4300 OSPF neighbor verification](docs/images/ex4300-lab-show-ospf-neighbor.png)

### OSPF route propagation

The EX2200-C learns the core-side `10.0.0.0/30` network through `10.0.0.5` on `ge-0/0/0.0`. The EX4300 learns `10.0.0.0/30` and `10.0.0.4/30` through its SRX100 neighbor at `10.0.0.9`.

![EX2200-C OSPF learned routes](docs/images/ex2200c-05-ospf-learned-routes.png)

![EX4300 OSPF learned routes](docs/images/ex4300-lab-show-route-ospf.png)

### SRX security policies

The lab policies permit traffic between `trust` and `transit`. The SRX100 also has an intra-zone `trust`-to-`trust` policy to permit traffic between the two switch links. These broad policies are intentionally permissive for an isolated learning lab; do not deploy them in production without restricting them to required traffic.

![SRX100 firewall policy rule](docs/images/srx100-firewall-policy-rule.png)

### End-to-end reachability

The EX2200-C successfully pinged the M7i address `10.0.0.1` with 0% packet loss after policy configuration. The EX4300 also reached the M7i (`10.0.0.1`) and EX2200-C (`10.0.0.6`) with 0% packet loss after adding the intra-zone policy.

![EX2200-C end-to-end ping success](docs/images/ex2200c-end-to-end-ping-success.png)

![EX4300 ping to EX2200-C](docs/images/ex4300-lab-ping-ex2200c-10-0-0-6.png)

### Physical topology captures

![M7i physical topology](docs/images/m7i-physical-topology.png)

## Configuration examples

Device snippets are kept separately:

- [M7i core router](configs/m7i-lab.conf)
- [SRX100 firewall](configs/srx100-lab.conf)
- [EX2200-C access switch](configs/ex2200c-lab.conf)
- [EX4300 routed switch](configs/ex4300-lab.conf)

These are example `set` commands, not complete device backups. Review the current configuration and platform/Junos release before applying. Use `show | compare` and `commit check` before committing. Keep console access available for routing and management changes.

The EX2200-C and EX4300 uplinks must be routed Layer 3 interfaces. Review existing switchport configuration before changing it. Set root authentication interactively; do not store credentials in this repository.

## Safe shutdown

Halt each Junos device before removing power to reduce the risk of filesystem corruption:

```text
request system halt
```

Wait for the console message `The operating system has halted. Press any key to reboot.` before switching off the unit.

## Troubleshooting notes

- The `/30` network IDs are `10.0.0.0`, `10.0.0.4`, and `10.0.0.8`; usable endpoint pairs are `.1`/`.2`, `.5`/`.6`, and `.9`/`.10`, respectively.
- `Admin up` does not guarantee physical link. Check both peer interfaces, cabling, and port selection for `Link up`.
- An OSPF route or adjacency does not ensure end-to-end traffic is permitted. Check the SRX zone assignments and policies, including the trust-to-trust policy for switch-to-switch traffic.
- The lab notes report an M7i `dfwd` commit-check issue associated with old logical-system configuration. Inspect dependencies carefully; do not remove logical systems unless confirmed obsolete.
