# Roadmap Phases — Long Form

A typical sequence of phases for a chip frontend project, with deliverables,
acceptance criteria, and the most common phase-specific failure modes.

This is `[industry-pattern]` — the order of phases is robust across
projects, but absolute durations vary widely with team size, complexity,
and tooling maturity.

---

## Phase 0 — Infrastructure

**Goal**: build system compiles, DSL toolchain runs end-to-end, framework
boots, one dummy module schedules and idles correctly.

**Key deliverables**:

- CMake (or chosen build system) configured.
- DSL parser (FLEX/BISON or chosen) builds and runs.
- Code generator emits a stub `Base.cpp` for a one-port one-interface
  test module.
- Framework: `ModuleBase`, scheduler, `PhysicalMem`, runtime config.
- Sim launches, runs zero modules, terminates on idle.
- One dummy module registers, schedules, idles, simulation completes.

**Milestone M0**: above all green.

**Common failure modes**:

- Spending two months on the DSL before any artifact runs.
- Skipping the DSL ("we'll add it later") and building artifacts directly.
- Choosing a parser generator the team doesn't know.
- Skipping the runtime config layer ("we'll add JSON later") and
  hard-coding everything.

---

## Phase 1 — Core data path

**Goal**: end-to-end thin slice from chip top through one functional unit
to memory and back. One workload runs.

**Key deliverables**:

- Top-level command processor.
- One subsystem with one functional unit.
- Memory subsystem (sparse).
- Functional model that can run a synthetic test (e.g., a single load /
  store).
- First sanity test passes.

**Milestone M1**: end-to-end synthetic test passes.

**Common failure modes**:

- Building all subsystems in parallel before any one is end-to-end working.
- Implementing speculative microarchitecture before functional path is
  proven.

---

## Phase 2 — Compute units to bit-accuracy

**Goal**: ALUs, FPUs, FMA, type conversion match RTL bit-for-bit (subject
to the agreed ULP tier).

**Key deliverables**:

- Integer and floating-point ALU, with mode and exception handling.
- Special functions (sin/cos/exp/log/rsqrt) at agreed precision.
- TCore / matrix-multiply if applicable.
- SIMT / vectorization model if applicable.

**Milestone M2**: compute kernel matches RTL within tolerance.

**Common failure modes**:

- Not aligning ULP precision policy with RTL team in Phase 0. Discovery
  happens in Phase 2 and forces refactoring.
- Subnormal handling not specified up-front.
- Floating-point fused-multiply-add modeled as separate operations.

---

## Phase 3 — Module split / parallel implementation

**Goal**: all modules have IDF/HDF defined, code generated, can compile
even as stubs. Per-module work parallelized across team.

**Key deliverables**:

- All modules listed in the project's module registry.
- All interfaces defined as IDF.
- All hierarchy defined as HDF.
- All `*Base.cpp` / `*Conn.cpp` / `*Impl.h` generated.
- All modules compile as stubs (every callback returns true; idle returns
  true; advance is empty).

**Milestone M3**: all-stub project compiles cleanly.

**Common failure modes**:

- IDFs and HDFs written in inconsistent styles by different engineers.
  Mitigation: a style guide and a stage-3 review pass.
- Module ownership unclear.
- "Group A finishes before Group B can start" — the dependency graph was
  not analyzed up-front.

---

## Phase 4 — Functional completeness

**Goal**: real workloads run end-to-end. Cache subsystem works. Multi-
instance configurations boot. Test harness mature.

**Key deliverables**:

- Cache hierarchy functional.
- Command processor's full command set.
- Multi-instance config (e.g., 4×4×4 lanes).
- Test vector replay engine.
- Golden comparison tool.
- CTest (or chosen) integration.
- Debug environment variables and dump infrastructure.

**Milestone M4**: project-defined large workload runs and matches golden.

**Common failure modes**:

- Cache miss handling pipeline becomes the dominant complexity. Plan
  compute/memory budget for it.
- Multi-instance fanout causes performance collapse (Phase 5 fixes via
  mempool, idle skip — but Phase 0 should have these in place).
- "It works on the unit tests but not on the workload" — bring up a real
  workload as early as Phase 1, even if it's degenerate.

---

## Phase 5 — Hardening / cycle alignment

**Goal**: cycle-accuracy aligned with RTL. Performance optimized. Stability
hardened.

**Key deliverables**:

- Pipeline depths, arbitration policies, queue sizes match RTL.
- VCD/FSDB cross-comparison runs clean.
- Mempool integrated.
- Idle-skip enforced.
- Debug filtering (per-instance disable).
- Long-running tests pass (10M+ cycles).
- Memory leak tooling (Valgrind / ASan) clean.

**Milestone M5**: cycle alignment within tolerance over the full
sanity suite. No leaks. Full sanity passes 100%.

**Common failure modes**:

- Cycle alignment chases tail-latency outliers for weeks; bound the
  scope.
- Optimizations break determinism (e.g., a shortcut that depends on
  malloc ordering).
- Long-running tests hit a memory leak that small tests don't.

---

## Phase 6 — Maintenance

**Goal**: CI in place. RTL drift tracked. Version control disciplined.

**Key activities (continuous)**:

- CI pipeline runs sanity per commit, regression nightly.
- Branch policy: `master` for tagged releases; `dev` for daily.
- RTL revision pinning: each tag of the simulator pins to an RTL revision.
- Documentation maintenance: when interfaces change, the relevant
  `references/` is updated.

**Common failure modes**:

- CI rotted (everyone ignores red builds).
- RTL changes faster than simulator can absorb them (build a change-
  notification process).
- "It works locally" — pin all environment versions.

---

## Phase parallelism

Phases overlap:

```
Phase 0 ────████████─────────────────────────────────────────
Phase 1 ──────────████████──────────────────────────────────
Phase 2 ────────────────████████████████────────────────────
Phase 3 ──────────────────████████ (parallel with P2) ──────
Phase 4 ─────────────────────────████████████████████──────
Phase 5 ────────────────────────────────────────████████────
Phase 6 ────────────────────────────────────────────────────────  ← continuous
```

Phase 2 and Phase 3 are typically the longest. Phase 5 absorbs cycle
alignment debt accumulated in 1–4.

---

## Acceptance criteria summary

| Milestone | Criterion |
|---|---|
| M0 | Build green; DSL e2e; framework boots zero modules. |
| M1 | First sanity test passes; one workload e2e. |
| M2 | Compute units bit-accurate; FP ULP at agreed tier. |
| M3 | All modules registered; all-stub compile clean. |
| M4 | Project workload (e.g., LeNet-class) matches golden. |
| M5 | Cycle alignment with RTL; perf budget met; no leaks. |

Phase 6 is acceptance-by-policy: CI green for N consecutive days, RTL
drift queue empty.
