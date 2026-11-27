# GTA-SOS

**Unofficial Grand Theft Auto VI (GTA VI) graphics compatibility research · Rust / Direct3D 12**

<p align="center">
  <a href="https://www.rockstargames.com/VI"><img src="https://upload.wikimedia.org/wikipedia/commons/d/d6/Grand_Theft_Auto_VI_logo_%28with_gradient%29.svg" width="220" alt="Grand Theft Auto VI game logo"></a>
</p>
<p align="center"><sub>Grand Theft Auto VI game logo — Rockstar Games. <a href="https://commons.wikimedia.org/wiki/File:Grand_Theft_Auto_VI_logo_(with_gradient).svg">Image source</a>. Shown for identification only; not the GTA-SOS project logo.</sub></p>

GTA-SOS investigates graphics compatibility challenges relevant to Grand Theft Auto VI, including rendering correctness, resource management and performance on memory-constrained Windows PCs. Research and testing are limited to authorized or synthetic workloads. This is an independent research project, not an official game or a playable release.

> **Status — November 27, 2026:** development documentation only. Source publication and runtime validation are pending. No downloadable build is available.

## Development focus

| Workstream | Status |
| --- | --- |
| Memory budgeting and resource lifetime | Candidate changes implemented; runtime validation pending |
| GPU memory comparison and dirty-range tracking | Candidate implementation reported |
| Presentation and pipeline diagnostics | Integrated; focused tests reported passing |
| Memory mapping and submission efficiency | Under development |
| Texture, lighting and shader mathematics | Correctness investigation ongoing |
| Reflections and advanced rendering | Pending validation |

## Reference hardware

Intel Core i5-11400H, NVIDIA GeForce RTX 2050 (4 GB VRAM), 16 GB RAM, Windows.

## Verification snapshot

The development team reports 585 passing workspace tests (10 ignored) and 174 passing GPU diagnostic tests (3 ignored) on an earlier candidate, with Clippy passing. These are local reports, not CI results for this repository. The most recent integrated candidate has not yet received a complete runtime validation. No current gameplay FPS or memory savings are claimed.

## Documentation

- [Development progress](docs/PROGRESS.md)
- [Benchmark methodology](docs/BENCHMARKS.md)
- [Roadmap](ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Credits and provenance](CREDITS.md)
- [Contributing](CONTRIBUTING.md)

## Scope and licensing

Only code and test material that contributors have permission to distribute will be accepted. No proprietary game binaries, leaked assets, keys, dumps or unauthorized patches are distributed or supported. Grand Theft Auto VI, GTA VI and the game logo are marks of their respective owners. This independent project is not affiliated with, endorsed by or sponsored by Rockstar Games or Take-Two. Third-party marks are not covered by the repository's software license.

The repository contains a [GPLv3 license](LICENSE). Original upstream copyright and license notices must be preserved and reviewed before any source publication.
