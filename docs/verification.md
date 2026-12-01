# Verification and troubleshooting

Run commands from the appropriate Junos operational or configuration mode. Exact command output may vary by platform and Junos release.

## Candidate configuration checks

Review the pending changes and validate them before committing:

```text
show | compare
commit check
```

Keep console access available when changing routing or management configuration.

## Interface and direct-link checks

Use `show interfaces terse` on the devices. The reported lab addresses are:

- M7i `fe-0/1/0.0`: `10.0.0.1/30`
- SRX100 `fe-0/0/0.0`: `10.0.0.2/30`
- SRX100 `fe-0/0/1.0`: `10.0.0.5/30`
- EX2200-C `ge-0/0/0.0`: `10.0.0.6/30`

Verify both physical endpoints show link up. From the EX2200-C, test the directly connected SRX address:

```text
ping 10.0.0.5 count 4
```

Expected result: four replies and no packet loss.

## OSPF

On the SRX100:

```text
show ospf neighbor
```

The expected neighbors are `10.0.0.1` over `fe-0/0/0.0` and `10.0.0.6` over `fe-0/0/1.0`, both in `Full` state. On the EX2200-C:

```text
show route protocol ospf
```

The route output supplied for this lab includes `10.0.0.0/30` via `10.0.0.5` on `ge-0/0/0.0`. It also includes `10.0.0.8/30`, which is not in the supplied addressing plan and should be traced to its source before being documented as part of this topology.

## Inter-zone policy and end-to-end test

The SRX policies in the example configuration are broad permit policies between `trust` and `transit`; restrict them to required traffic outside an isolated lab. With the policy in place, test from the EX2200-C:

```text
ping 10.0.0.1 count 4
```

The supplied successful output shows four replies and 0% packet loss. A ping to `10.0.0.1` is traffic traversing the SRX to the M7i interface, not traffic addressed to the SRX itself. Host-inbound rules govern traffic destined to the SRX; inter-zone security policies govern forwarded traffic.

## Safe shutdown

Halt Junos before removing power:

```text
request system halt
```

Wait for `The operating system has halted. Please press any key to reboot.` before powering off.
