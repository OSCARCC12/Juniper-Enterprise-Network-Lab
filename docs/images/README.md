# Screenshot checklist

Place screenshot files in this directory using the filenames below. README and documentation references are not substitutes for the actual image files; add the captures before presenting them as published evidence.

| Figure / evidence | Filename | Status |
|---|---|---|
| Figure 2 — SRX100 `show interfaces terse fe-0/0/1`, `fe-0/0/1.0` up/up at `10.0.0.5/30` | `figure-02-srx100-downstream-interface.png` | No matching screenshot supplied yet; verify the live interface output before capture. |
| Figure 3 — EX2200-C ping to SRX100 `10.0.0.5` | `figure-03-ex2200-ping-srx.png` | Existing evidence; verify the file is present before publishing. |
| Figure 4 — SRX100 `show ospf neighbor` | `figure-04-srx100-ospf-neighbors.png` | Existing evidence; verify neighbor states and file presence. |
| Figure 5 — EX2200-C `show route protocol ospf` | `figure-05-ex2200-ospf-routes.png` | Existing evidence; verify the file is present before publishing. |
| Figure 6 — SRX100 trust-to-transit policy | `figure-06-srx100-trust-transit-policy.png` | Existing evidence; verify the file is present before publishing. |
| Figure 7 — EX2200-C ping to M7i `10.0.0.1`, 0% loss | `figure-07-ex2200-ping-core.png` | Existing evidence; verify the file is present before publishing. |
| EX4300 — redacted `set` configuration evidence | `ex4300-lab-config-set-redacted.png` | Present in this directory and embedded in [`../ex4300-integration.md`](../ex4300-integration.md); verify redactions before publishing. |
| EX4300 — `show ospf neighbor`, SRX100 neighbor Full via `ge-0/0/0.0` | `ex4300-lab-show-ospf-neighbor.png` | Capture and add. |
| EX4300 — `show route protocol ospf`, including `10.0.0.0/30` and `10.0.0.4/30` | `ex4300-lab-show-route-ospf.png` | Capture and add. |
| EX4300 — ping to EX2200-C `10.0.0.6`, 0% loss | `ex4300-lab-ping-ex2200c-10-0-0-6.png` | Capture and add. |
| Additional — M7i `show interfaces terse fe-0/1/0` | `m7i-interface-terse.png` | Re-capture or verify the published image does not show stale `10.0.0.9/30` on the M7i. |
| Additional — SRX100 `show interfaces terse fe-0/0/0` | `srx100-upstream-interface-terse.png` | Existing evidence; verify the file is present before publishing. |
| Additional — EX2200-C `show interfaces terse ge-0/0/0` | `ex2200c-routed-interface-terse.png` | Existing evidence; verify the file is present before publishing. |
| Additional — EX2200-C ping to M7i `10.0.0.1` | `ex2200c-ping-core.png` | May reuse Figure 7 evidence rather than duplicate it. |
| Additional — EX2200-C ping to SRX100 `10.0.0.5` | `ex2200c-ping-srx.png` | May reuse Figure 3 evidence rather than duplicate it. |
| Lab hardware overview photograph | `lab-hardware-overview.jpg` | Hardware photo, not a terminal screenshot; verify the file is present before publishing. |

Use PNG for terminal captures and JPG/PNG for the hardware photo. Before publishing any full configuration screenshot, redact password hashes, personal usernames and user details, authentication tokens, public IPs, and other sensitive configuration. Prefer sanitized command output that excludes secrets altogether.
