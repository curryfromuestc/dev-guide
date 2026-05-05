# Six Invariants — Long Form

The six invariants are the spine of the methodology. They appear in every
skill because every artifact and every contract is judged against them.

This document gives the long form: the rationale for each invariant, what
"compliance" looks like, the most common violation pattern, and the cost
of violating it.

---

## Invariant 1 — Generation over hand-writing `[abstract]`

### Statement

Anything that can be derived from a formal source — interface bindings,
hierarchy connections, module factories, register-decode logic — should
be generated, not hand-written.

### Rationale

Across a chip frontend project, connection code dominates by line count.
Twenty-four modules with twenty-nine interfaces produce hundreds of
thousands of lines of binding code. The largest single generated file in
mature projects routinely exceeds 400 KB. Hand-writing this is
unmaintainable. Hand-maintaining it under interface change is impossible.

### Compliance signs

- A DSL toolchain produces interface and hierarchy bindings.
- Adding a new module is `idf` + `hdf` + `Impl.cpp` + register, no edits
  to existing module files.
- An interface field rename propagates everywhere by re-running codegen.

### Common violation

"We just need this one connection by hand because the DSL doesn't support
X yet." That hand-written connection becomes load-bearing, then exempt
from refactor, then a permanent special case.

### Cost of violating

Linear in module count for the first few; super-linear once interfaces
start changing. By Phase 4, hand-coded bindings consume more engineer-time
than module behavior.

---

## Invariant 2 — Contract over convention `[abstract]`

### Statement

Interfaces are formal contracts. Protocols are explicit annotations, not
naming conventions. State boundaries are explicit, not implied.

### Rationale

Conventions drift. Names change in one place, fail to change in another.
A protocol bug that should have been caught at compile time costs three
months to find at simulation time. Formal contracts close this.

### Compliance signs

- Every interface declares its protocol via DSL annotation
  (`prot_valid`, `prot_validRdy`, `prot_no`).
- Every architectural state element is documented in the state contract.
- SVA assertions express invariants the contract implies.

### Common violation

"This interface is `valid + ready` because the receiver has a queue —
everyone knows that." Three months later someone changes the queue to
infinite, removes the `ready` from one side but not the other, and
simulation hangs occasionally.

### Cost of violating

Quadratic in protocol-types times number of integrators. One mistake
compounds across modules.

---

## Invariant 3 — Composition over inheritance `[abstract]`

### Statement

Aggregate subsystems by composition (owned pointer to a member). Reserve
inheritance for the single line `GeneratedBase → HandwrittenImpl`.

### Rationale

Deep inheritance hides where state lives. Composition exposes it. Chip
frontend models have many subsystems with overlapping responsibilities; a
deep class hierarchy makes them indistinguishable.

### Compliance signs

- The chip top is a `class CMod` that holds `unique_ptr` to each subsystem.
- Subsystems hold `unique_ptr` to sub-blocks.
- The only inheritance is `ModuleBase → GeneratedBase → HandwrittenImpl`.

### Common violation

A "`SubsystemBase`" that's neither generated nor minimal — it accretes
helpers, then becomes a god-class with members that some subclasses use
and others don't. Refactoring it is risky because it has dozens of
subclasses.

### Cost of violating

High. Refactoring a deep hierarchy is high-risk and is usually deferred
until forced by a new architecture demand.

---

## Invariant 4 — Configuration over hard-coding `[abstract]`

### Statement

Runtime parameters live in JSON / YAML / TOML config. Compile-time
constants come from a single global-constants DSL. No magic numbers in
source.

### Rationale

Two reasons: (a) the same binary should run multiple topologies and
configurations without recompilation; (b) constants in source files diverge
across artifacts when only one is updated.

### Compliance signs

- A `runtimeCfg.json` (or similar) holds sim interval, idle threshold,
  memory size, dump filters.
- A `main_def.gdf` (or similar) holds compile-time constants in a single
  source.
- No literal `1024` or `32` in module source for things that vary by config.

### Common violation

A hard-coded `1024` for an array size in one module that "obviously" ties
to the cache size. When cache size changes, this module silently fails
in a non-obvious way.

### Cost of violating

Slow leak. Each violation costs only a few hours, but they accumulate
over the project's life and produce the long-tail of "weird config-
dependent bugs".

---

## Invariant 5 — Sparse over preallocated `[abstract]`

### Statement

Memory and resources allocate on first touch. Support large address spaces
without committing memory.

### Rationale

Chip simulators routinely target 128 TB+ address spaces. Preallocating is
infeasible. Sparse allocation lets the simulator run with realistic memory
usage.

### Compliance signs

- Memory model uses `std::map<page_addr, vector<uint8_t>>` keyed on
  aligned page addresses, not a flat array.
- Per-module statistics counters allocate per-instance, not for all
  possible instances.
- Lookup tables sized to the *enabled* configuration, not the *max*.

### Common violation

A new feature added with `array[MAX_THINGS]` where MAX_THINGS is large.
The simulator works on a 4-thing config but OOMs on a 32-thing config.

### Cost of violating

Variable. If the violator is in the hot path, it's a perf regression. If
in a peripheral, it's an OOM lurking in a config nobody runs yet.

---

## Invariant 6 — Determinism over concurrency `[abstract]`

### Statement

Modules schedule sequentially under a non-blocking `advance(cycles)`
contract. No `wait()`, `yield()`, coroutine, or thread spawn in the
advance path.

### Rationale

Concurrent simulators are 10×–100× harder to debug. SC_THREAD-style
designs incur stack-switch costs and produce non-reproducible execution
orders. A deterministic, sequential scheduler is faster, easier to debug,
and easier to integrate.

### Compliance signs

- No `SC_THREAD`, no `wait()`, no coroutine entry in advance.
- A single `run_all()` loop in the scheduler.
- `flags/multi_thread` either off, or only for embarrassingly-parallel
  workloads with explicit synchronization.

### Common violation

A new module is implemented with `SC_THREAD` + `wait` because "it's the
SystemC way". It runs slower than the sequential modules, breaks idle
detection (because threads aren't accountable), and surfaces as a
non-reproducible bug under load.

### Cost of violating

High but binary. One non-deterministic module can ruin the whole sim's
reproducibility for difftest. Once introduced, it's politically hard to
remove.

---

## How invariants compound

The six are not independent. Violating one tends to make others harder to
maintain:

- I1 + I2: hand-written code without a DSL contract drifts even faster.
- I3 + I4: deep inheritance is often justified by "we want to share this
  config", but config should be in JSON, not in a base class.
- I5 + I6: pre-allocated state is harder to reset deterministically.

Auditing diffs (`audit` skill) checks all six because any one finding
often signals the presence of the others.
