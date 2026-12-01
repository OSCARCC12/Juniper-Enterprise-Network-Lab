# Screenshot checklist

Place the screenshot files in this directory using the filenames below. The README embeds Figures 2–7 at the corresponding verification steps. Screenshots supplied in the conversation are not automatically committed as binary files, so upload/copy the image assets into these paths for the embeds to render.

| Figure / evidence | Filename | Status |
|---|---|---|
| Figure 2 — SRX100 `show interfaces terse fe-0/0/1`, `fe-0/0/1.0` up/up at `10.0.0.5/30` | `figure-02-srx100-downstream-interface.png` | No matching screenshot supplied yet; the supplied SRX interface screenshot is for `fe-0/0/0`. |
| Figure 3 — EX2200-C ping to SRX100 `10.0.0.5` | `figure-03-ex2200-ping-srx.png` | Supplied |
| Figure 4 — SRX100 `show ospf neighbor`, both neighbors Full | `figure-04-srx100-ospf-neighbors.png` | Supplied |
| Figure 5 — EX2200-C `show route protocol ospf` | `figure-05-ex2200-ospf-routes.png` | Supplied |
| Figure 6 — SRX100 trust-to-transit policy | `figure-06-srx100-trust-transit-policy.png` | Supplied |
| Figure 7 — EX2200-C ping to M7i `10.0.0.1`, 0% loss | `figure-07-ex2200-ping-core.png` | Supplied |
| Additional — M7i `show interfaces terse fe-0/1/0` | `m7i-interface-terse.png` | Supplied; output also shows `10.0.0.9/30`, an address not explained in the stated topology. |
| Additional — SRX100 `show interfaces terse fe-0/0/0` | `srx100-upstream-interface-terse.png` | Supplied |
| Additional — EX2200-C `show interfaces terse ge-0/0/0` | `ex2200c-routed-interface-terse.png` | Supplied |
| Additional — EX2200-C OSPF ping to M7i `10.0.0.1` | `ex2200c-ping-core.png` | Supplied (same evidence as Figure 7 may be reused rather than duplicated). |
| Additional — EX2200-C OSPF ping to SRX100 `10.0.0.5` | `ex2200c-ping-srx.png` | Supplied (same evidence as Figure 3 may be reused rather than duplicated). |
| Lab hardware overview photograph | `lab-hardware-overview.jpg` | Supplied; not a terminal screenshot. |

Use PNG for terminal captures and JPG/PNG for the hardware photo. Avoid screenshots containing passwords, authentication tokens, public IPs, or other sensitive configuration.
