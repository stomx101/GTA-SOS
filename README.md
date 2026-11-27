# GTA-SOS

**Experimental graphics compatibility research · Rust / Direct3D 12**

GTA-SOS investigates rendering correctness, resource management and performance on memory-constrained Windows PCs. This is an independent research project, not an official game or a playable release.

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

Only code and test material that contributors have permission to distribute will be accepted. No proprietary game binaries, leaked assets, keys, dumps or unauthorized patches are distributed or supported. This project is not affiliated with Rockstar Games or Take-Two.

The repository contains a [GPLv3 license](LICENSE). Original upstream copyright and license notices must be preserved and reviewed before any source publication.
