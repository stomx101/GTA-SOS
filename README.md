<p align="center">
  <img src="assets/logo.svg" width="300" alt="GTA-SOS original gradient VI PC monogram">
</p>

<h1 align="center">GTA-SOS</h1>

<p align="center"><strong>Unofficial GTA VI graphics compatibility research</strong><br>PC · Rust · Direct3D 12 · Performance &amp; rendering correctness</p>

GTA-SOS investigates graphics compatibility challenges relevant to GTA VI, including rendering correctness, resource management and performance on memory-constrained Windows PCs. Research and testing are limited to authorized or synthetic workloads. This is an independent research project, not an official game or a playable release.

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

| Component | Development PC |
| --- | --- |
| System | ASUS TUF F17 laptop (FX706HF) |
| CPU | Intel Core i5-11400H |
| Dedicated GPU | NVIDIA GeForce RTX 2050, 4 GB VRAM |
| Integrated GPU | Intel UHD Graphics |
| System memory | 16 GB RAM (15.7 GB shown by Windows) |
| Storage | Internal NVMe SSD and external SATA SSD |
| Platform | Windows / Direct3D 12 |

## PC development observations

Earlier local observations showed visible character geometry, facial details and materials in indoor scenes, with approximately 2 FPS displayed and frame times of 416.7–449.5 ms. Lighting and other visual defects remained. This is historical, preliminary evidence, not a validated gameplay benchmark or a performance claim for the latest candidate.

A subsequent loading attempt ended before the world marker because of a memory guard; it was later identified as using an older executable. The current build still requires matched runtime validation. See [benchmark notes](docs/BENCHMARKS.md).

## Verification snapshot

Local development reports record 585 passing workspace tests (10 ignored) and, after further integration, 179 passing GPU diagnostic tests (3 ignored), with Clippy passing. These are separate test snapshots, not a single final build result. These are local reports, not CI results for this repository. The most recent integrated candidate has not yet received a complete runtime validation. No validated current gameplay FPS or memory savings are claimed.

## Documentation

- [Development progress](docs/PROGRESS.md)
- [Benchmark methodology](docs/BENCHMARKS.md)
- [Roadmap](ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Credits and provenance](CREDITS.md)
- [Contributing](CONTRIBUTING.md)

## Community

- [Discussions](https://github.com/stomx101/GTA-SOS/discussions)
- [Issue tracker](https://github.com/stomx101/GTA-SOS/issues)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Accessibility](ACCESSIBILITY.md)

## Scope and licensing

Only code and test material that contributors have permission to distribute will be accepted. No proprietary game binaries, leaked assets, keys, dumps or unauthorized patches are distributed or supported. GTA VI and related marks are marks of their respective owners. This independent project is not affiliated with, endorsed by or sponsored by Rockstar Games or Take-Two. Third-party marks are not covered by the repository's software license.

The repository contains a [GPLv3 license](LICENSE). Original upstream copyright and license notices must be preserved and reviewed before any source publication.

GtaSOS > stomx o snufx
