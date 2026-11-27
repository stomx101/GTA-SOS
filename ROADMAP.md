# Roadmap

Target development PC: Intel Core i5-11400H, RTX 2050 4 GB, 16 GB RAM.

## Milestone 1 — Repeatable baseline
- Verify build identity, resource lifetime and memory headroom using authorized or synthetic workloads.
- Record correct output and frame timing under matched conditions.

## Parallel engineering tracks

### Performance and memory
- Validate memory budgeting, allocation retirement, mapping and submission changes independently.
- Measure peak commit, local/nonlocal residency and frame-time distribution.

### Rendering correctness
- Develop synthetic tests for texture formats, shader arithmetic, geometry, lighting, shadows and reflections alongside performance work.
- Do not count missing rendering work as a performance gain.

## Source release
- Review provenance, upstream licenses, reproducibility and documentation before publishing source.
- Publish only material authorized for redistribution.

No release date or FPS guarantee is established.
