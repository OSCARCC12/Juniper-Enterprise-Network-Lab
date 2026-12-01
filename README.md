# Multi-Device Enterprise Network Lab

A physical Juniper lab connecting a core router, stateful firewall, and access switch. The lab uses point-to-point IPv4 links, single-area OSPF, and SRX inter-zone security policies.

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

Screenshots belong in [`docs/images/`](docs/images/). The image references below use the intended filenames; add the corresponding image files at those paths to render them in GitHub. See [`docs/images/README.md`](docs/images/README.md) for the image-to-figure checklist.

### Interface status and IP binding

The routed interfaces were checked for physical carrier and IPv4 bindings before verifying routing. Figure 2 is the SRX100 downstream interface check (`fe-0/0/1.0`, `10.0.0.5/30`).

![Figure 2: SRX100 downstream interface is up/up with 10.0.0.5/30 configured](docs/images/figure-02-srx100-downstream-interface.png)

### Direct point-to-point connectivity

The EX2200-C successfully pinged its directly connected SRX100 neighbor at `10.0.0.5` on `10.0.0.4/30`.

![Figure 3: EX2200-C ping to the adjacent SRX100 address succeeds with no packet loss](docs/images/figure-03-ex2200-ping-srx.png)

### OSPF adjacency

The SRX100 maintains two OSPF adjacencies, both in `Full` state: `10.0.0.1` via `fe-0/0/0.0` and `10.0.0.6` via `fe-0/0/1.0`.

![Figure 4: SRX100 OSPF neighbors reach Full state on both links](docs/images/figure-04-srx100-ospf-neighbors.png)

### OSPF route propagation

The EX2200-C learns the core-side `10.0.0.0/30` network through `10.0.0.5` on `ge-0/0/0.0`.

![Figure 5: EX2200-C OSPF route to 10.0.0.0/30 via 10.0.0.5](docs/images/figure-05-ex2200-ospf-routes.png)

The supplied route output also shows `10.0.0.8/30` via `10.0.0.5`. This is an additional observed OSPF route not represented in the addressing plan above; identify its originating interface/network before treating it as part of this documented topology.

### SRX inter-zone policy

The lab policies permit traffic from `trust` to `transit` and from `transit` to `trust`. Figure 6 documents the `trust`-to-`transit` policy.

![Figure 6: SRX100 trust-to-transit policy is enabled and permits traffic](docs/images/figure-06-srx100-trust-transit-policy.png)

> **Security warning:** These sample policies match any source, destination, and application. They are intentionally permissive for an isolated learning lab. Do not deploy them in production; restrict addresses and applications to the required traffic.

### End-to-end reachability

Before applying the policy, a ping from the EX2200-C to the M7i address `10.0.0.1` failed. After policy configuration, four replies were received with `0% packet loss`.

![Figure 7: EX2200-C to M7i ping succeeds with 0% packet loss after policy configuration](docs/images/figure-07-ex2200-ping-core.png)

Other captured checks include a successful ping from the EX2200-C to the SRX100 at `10.0.0.5`, the M7i interface state, the SRX100 upstream interface state, and the EX2200-C routed-interface state. See the [screenshot checklist](docs/images/README.md).

## Configuration examples

The device snippets are kept separately:

- [M7i core router](configs/m7i-lab.conf)
- [SRX100 firewall](configs/srx100-lab.conf)
- [EX2200-C access switch](configs/ex2200c-lab.conf)

These are example `set` commands, not complete device backups. Review the current configuration and platform/Junos release before applying. Use `show | compare` and `commit check` before committing, and retain console access during changes.

The EX2200-C uplink must be a routed Layer 3 interface. Review its current configuration and remove conflicting switchport configuration only if appropriate. Set root authentication interactively on the device; do not commit plaintext credentials, password hashes, or keys to this repository.

## Safe shutdown

Halt each Junos device before removing power to reduce the risk of filesystem corruption:

```text
request system halt
```

Wait for the console message `The operating system has halted. Please press any key to reboot.` before switching off the unit.

## Troubleshooting notes

- The network IDs of the `/30` links are `10.0.0.0` and `10.0.0.4`. Their usable endpoint addresses are `.1`/`.2` and `.5`/`.6`, respectively.
- `Admin up` does not guarantee physical link. Check both peer interfaces, cabling, and port selection for `Link up`.
- An OSPF route or adjacency does not ensure end-to-end traffic is permitted. Check the SRX zone assignments and policies.
- The lab notes report an M7i `dfwd` commit-check issue associated with old logical-system configuration. Inspect dependencies carefully; do not remove logical systems unless confirmed obsolete.
