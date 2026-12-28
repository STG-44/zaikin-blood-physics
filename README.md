# ZAIKIN Blood Physics

A modular rigid-body physics library for Blood, with measurable correctness and performance.

**Status: planning / pre-alpha.** Implementation and performance are not yet verified; this repository establishes the design and initial backlog. This is an independent community project, not an official Blood project.

## Planned scope

- Vector/matrix math, transforms and explicit units; fixed-step integration.
- Collision shapes, broad-phase spatial queries, narrow-phase contact generation, constraints and rigid bodies.
- Deterministic test scenarios; numerical stability and continuous collision detection explored incrementally.

## Roadmap

- [ ] Establish units, error tolerances and a fixed-step integration test harness.
- [ ] Implement sphere/plane and AABB overlap tests, gravity and integration.
- [ ] Add broad phase, contact resolution, friction and restitution, then body sleeping.
- [ ] Add rotations, constraints, joints, CCD and performance comparisons from measured evidence.

## First milestone: Implement fixed-step motion and primitive collision tests

- [ ] Define SI units, coordinate convention, fixed timestep and tolerance policy.
- [ ] Simulate free fall and compare against an analytic reference with a stated numerical tolerance.
- [ ] Implement and test sphere-sphere and AABB overlap/intersection cases (including touching and separated cases).
- [ ] Record toolchain and test commands; do not add a full solver until the primitives are verified.

## Boundaries

Not a replacement for a mature physics engine until validated; no promises of cross-platform bitwise determinism.

## Ecosystem

Planned dependencies or comparison partners: [ZAIKIN Blood Math](https://github.com/STG-44/zaikin-blood-math), [ZAIKIN Blood Benchmarks](https://github.com/STG-44/zaikin-blood-benchmarks).

Other projects: [ZAIKIN Blood Math](https://github.com/STG-44/zaikin-blood-math) · [ZAIKIN Blood Benchmarks](https://github.com/STG-44/zaikin-blood-benchmarks) · [ZAIKIN Blood ECS](https://github.com/STG-44/zaikin-blood-ecs) · [ZAIKIN Blood Vulkan](https://github.com/STG-44/zaikin-blood-vulkan) · [ZAIKIN Blood Assets](https://github.com/STG-44/zaikin-blood-assets) · [ZAIKIN Blood Engine](https://github.com/STG-44/zaikin-blood-engine).

## Development and contributing

- English documentation and issue discussions are preferred for international contributors.
- Linux x86-64 is the first target; other platforms are goals, not confirmed support.
- Pin and document the actual Blood toolchain before introducing code. Keep source, tests, examples and benchmark results reproducible.
- Every change should include tests or a clear validation plan. Report compiler bugs with minimal reproductions and version information; do not publish secrets or third-party code without permission.
- Prefer simple, measurable implementations and small reviewed commits. Track experimental API changes explicitly.

## License

MIT — see [LICENSE](LICENSE).
