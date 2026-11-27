# Development progress

Updated 2026-11-27 from local development reports.

## Target PC

ASUS TUF F17 FX706HF, Intel Core i5-11400H, NVIDIA RTX 2050 4 GB, 16 GB RAM, Windows, internal NVMe and external SATA SSD.

| Area | State |
| --- | --- |
| Memory accounting | Candidate implemented; runtime validation pending |
| Commit-aware cache retirement | Integrated; focused tests reported passing |
| DXGI budget-query reliability | Integrated; failed and zero budget reads retried |
| GPU memory comparison | Existing implementation reported |
| Presentation diagnostics | Integrated; focused tests reported passing |
| Pipeline preparation | Earlier readiness improved in local logs |
| Submission and copy-back overlap | Agent patch reported; central integration not yet confirmed |
| Soft-view memory architecture | Development ongoing |
| Lighting, textures, shader mathematics and reflections | Unresolved |
| Sustained rendered performance | Unverified |

## Historical PC observations

Earlier indoor scenes showed some visible faces, geometry and materials at approximately 2 FPS. Correctness remained incomplete. A later manual test used an older executable and stopped at the commit guard before reaching the world. These observations do not establish the latest candidate's performance.

## Verification

A prior local workspace run reported 585 tests passing (10 ignored). A later integration report recorded 179 GPU diagnostic tests passing (3 ignored), Clippy passing and a non-diagnostics build passing. These are separate reported snapshots, not independently reproduced CI results.

## Next acceptance gate

Validate memory consumption, rendering correctness and frame times on matched authorized or synthetic workloads. Performance and graphical accuracy are parallel objectives. No verified release build is available.
