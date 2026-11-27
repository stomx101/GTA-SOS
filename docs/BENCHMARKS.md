# PC benchmark notes

## Reference machine

| Component | Configuration |
| --- | --- |
| Laptop | ASUS TUF F17 FX706HF |
| CPU | Intel Core i5-11400H |
| GPU | NVIDIA RTX 2050 Laptop GPU, 4 GB |
| RAM | 16 GB (15.7 GB usable as displayed) |
| Storage | Internal NVMe SSD; external SATA SSD |
| Platform | Windows / Direct3D 12 |

## Historical observations — November 27, 2026

These are user-reported local observations and screenshot readings. They are not independently reproduced, not matched A/B measurements and not verified results for the current build.

| Observation | Reported reading | Qualification |
| --- | --- | --- |
| Indoor scene A | 2 FPS displayed; 449.5 ms/frame | Visible geometry and materials; lighting defects |
| Indoor scene B | 2 FPS displayed; 416.7 ms/frame | Visible characters; graphical fidelity incomplete |
| Loading artwork | 16–30 FPS displayed | Not gameplay performance |
| Older manual diagnostic attempt | Stopped after 122.27 seconds | Commit guard; world threshold not reached; wrong executable |
| Later candidate diagnostic | Stopped before world | Physical RAM pressure; full validation pending |

No proprietary screenshots or raw game content are published here.

## Methodology

Use only authorized or synthetic workloads. Record source revision, executable hash, driver, hardware, effective settings, cache state and duration. Report median and percentile frame times, rendered FPS separately from generated frames, internal and output resolution, peak private commit, available RAM and local/nonlocal GPU memory usage. Keep safety limits unchanged in matched comparisons.

Reject incomplete or incorrectly rendered runs as gameplay performance evidence. Track visual fidelity independently from performance.

## Current result

No verified sustained gameplay benchmark or measured performance gain has been established for the latest integrated candidate.
