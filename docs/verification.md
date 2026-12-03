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
- SRX100 `fe-0/0/2.0`: `10.0.0.9/30` (`trust` zone)
- EX4300 `ge-0/0/0.0`: `10.0.0.10/30`
- EX4300 `lo0.0`: `10.255.255.4/32` (router ID `10.255.255.4`)

Verify both physical endpoints show link up. From the EX2200-C, test its directly connected SRX address:

```text
ping 10.0.0.5 count 4
```

Expected result: four replies and no packet loss.

## OSPF

On the SRX100:

```text
show ospf neighbor
```

Expected neighbors are `10.0.0.1` over `fe-0/0/0.0`, `10.0.0.6` over `fe-0/0/1.0`, and `10.0.0.10` over `fe-0/0/2.0`, all in `Full` state. On the EX2200-C and EX4300:

```text
show route protocol ospf
```

The EX2200-C learns `10.0.0.0/30` via `10.0.0.5` on `ge-0/0/0.0`. The EX4300 learns `10.0.0.0/30` and `10.0.0.4/30` through the SRX100 neighbor `10.0.0.9` on `ge-0/0/0.0`.

## SRX policies and end-to-end tests

The SRX100 example keeps broad `trust`-to-`transit` and `transit`-to-`trust` permits and adds `allow-intra-trust` for traffic between the two switch links. These any/any rules are for an isolated lab only; restrict them to required traffic outside the lab.

Test from the EX2200-C to the M7i:

```text
ping 10.0.0.1 count 4
```

Test from the EX4300 to the M7i and EX2200-C:

```text
ping 10.0.0.1 count 4
ping 10.0.0.6 count 4
```

Expected result for the reported tests is 0% packet loss. A ping to `10.0.0.1` traverses the SRX to the M7i interface; it is not traffic addressed to the SRX itself. If EX4300-to-EX2200-C traffic fails while routing is present, check that both SRX interfaces are in `trust` and that the `trust`-to-`trust` `allow-intra-trust` policy is committed and matching traffic.

## Management and screenshot safety

Use console-based management and keep the home network (`192.168.4.x`) isolated from lab subnets (`10.0.0.x`). Before publishing full configuration screenshots, redact password hashes, personal user details, tokens, and other sensitive information. See [the screenshot checklist](images/README.md).

## Safe shutdown

Halt Junos before removing power:

```text
request system halt
```

Wait for `The operating system has halted. Press any key to reboot.` before powering off.
