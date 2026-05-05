# Audit Checklist

This is the rubric the `audit` skill applies via Codex. Each item maps to one
of the plugin's six invariants or four contract types. Codex is asked to
flag any change that violates an item, plus its severity and recommended fix.

---

## Section 1 — Six invariants

For each, check whether the diff introduces a new violation.

### I1. Generation over hand-writing

- [ ] No hand-written interface bindings or connection code in the diff
      (those should be generated from the IDF/HDF DSL).
- [ ] No hand-written module factory entries.
- [ ] Generated files (under `build/`, `gen/`, or marked-generated paths)
      are not edited by hand.
- [ ] If a module pattern is repeated 3+ times in the diff with parameter
      changes, it should be macro-expanded or DSL-driven, not duplicated.

### I2. Contract over convention

- [ ] Every new module port has an explicit protocol annotation
      (`valid` / `valid+ready` / no-handshake) in the IDF, not implied
      by signal names.
- [ ] No "implicit handshake by convention" — every protocol is in the
      DSL or is at least asserted by an SVA.
- [ ] State that crosses module boundaries is in the formal state contract,
      not maintained by ad-hoc tracking on each side.

### I3. Composition over inheritance

- [ ] No inheritance chains deeper than 2 levels
      (`GeneratedBase → HandwrittenImpl` is the legitimate one).
- [ ] Subsystems are aggregated via `unique_ptr` / `shared_ptr` ownership,
      not nested inheritance.

### I4. Configuration over hard-coding

- [ ] Sim interval, idle threshold, dump filters, MMIO map, memory size —
      none of these are literal constants in code; they live in JSON / YAML.
- [ ] No `#define`-driven configuration that requires recompilation. Prefer
      runtime config + (small) compile-time constants from the GDF DSL.
- [ ] Test parameters not hard-coded in test source — driven by config or
      test-vector JSON.

### I5. Sparse over preallocated

- [ ] Memory model uses sparse allocation for any address space larger
      than the working set.
- [ ] Lookup tables sized to the maximum config rather than to the actual
      enabled instances are flagged.
- [ ] Per-module per-port stat counters aggregated, not pre-allocated for
      all possible port pairs.

### I6. Determinism over concurrency

- [ ] No `wait()`, `yield()`, coroutine entry, or thread spawn in
      `advance()` paths.
- [ ] No data races introduced — modules don't share mutable state without
      explicit synchronization.
- [ ] Module scheduling order is fixed and reproducible across runs.

---

## Section 2 — Four contract types

### C1. Interface protocol contract

- [ ] New interfaces declare protocol via DSL annotation, not via comment
      or naming convention.
- [ ] Bit widths are explicit on every field.
- [ ] Optional `diff_skip` / `ack` annotations applied where appropriate.

### C2. State contract

- [ ] New architectural state is documented in the module's state contract.
- [ ] Micro-architectural state (pipeline buffers, cache micro-state) is
      not exposed as architectural.
- [ ] State written by `reset()` matches state read after reset.

### C3. Observability contract

- [ ] New module exposes the standard probe interface for difftest.
- [ ] Every architectural state element has a corresponding probe.
- [ ] Probes are wrapped in `\`ifdef DIFFTEST` (RTL) or guarded by config
      (sim) so they don't impact synthesis or non-difftest runs.

### C4. Alignment contract

- [ ] New transactions / commits have a defined sampling point for difftest.
- [ ] Async events have a documented forward path from RTL to ref.
- [ ] Memory accesses are coordinated (DUT-feed pattern), not independently
      modeled.

---

## Section 3 — Lint and build hygiene (RTL diffs only)

- [ ] No new lint violations against the project's baseline rule set.
- [ ] `always_ff` / `always_comb` discipline followed (no `always`,
      no `always @(*)`).
- [ ] `unique case` / `priority case` used; every `case` has a `default`.
- [ ] No new combinational paths through module boundaries unless
      explicitly justified.
- [ ] No new clock-domain crossings without a synchronizer module.

---

## Section 4 — Difftest readiness (if change affects ref or DUT)

- [ ] Behavior model and RTL changes are paired; probes match on both
      sides.
- [ ] State mask configuration not regressed (no field newly excluded
      from comparison without justification).
- [ ] No new independent memory model in the ref — always feed from DUT.
- [ ] No new ref-side async event generation — always RTL-forwards.

---

## Section 5 — Documentation and changelog

- [ ] If the change touches a public skill or contract, the relevant
      `SKILL.md` or `references/` is updated.
- [ ] `CHANGELOG.md` has an entry under `[Unreleased]`.
- [ ] If the change introduces a new failure class, `failure-taxonomy.md`
      is updated.

---

## Output format Codex should produce

For each finding, in priority order:

```
[severity: critical | high | medium | low | info]
Principle / contract violated: <one of I1–I6 / C1–C4 / lint / difftest / docs>
Location: <file>:<line>
Evidence: "<short quote from diff>"
Recommended fix: <one sentence>
```

End with a summary:

```
Total findings: <n>
By severity: critical=<a>, high=<b>, medium=<c>, low=<d>, info=<e>
Recommended action: block | fix-then-merge | acknowledge | no-action
```

If no findings, state so plainly with the reviewer's confidence note.
