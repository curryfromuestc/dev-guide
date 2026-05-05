# Lint Rule Set

A baseline lint rule set for SystemVerilog projects targeting tape-out.
This is a starting point — adjust per project — but accept fewer rules
than this with caution.

---

## Tooling layers `[industry-pattern]`

Three layers of static checking, each with a different cost / coverage
trade-off:

| Layer | Tool examples | Cost | Coverage |
|---|---|---|---|
| **Open-source baseline** | Verilator `--lint-only`, SLang | Free | Catches the most egregious issues |
| **Commercial lint** | SpyGlass, VC SpyGlass, AscentLint | Per-seat license | Catches subtle issues, generates reports |
| **CDC-specific** | SpyGlass-CDC, VC-CDC, Conformal-CDC | Per-seat license | Specifically for clock-domain crossing |

For a serious tape-out target, all three are needed. For an academic /
research project, layer 1 alone is acceptable.

---

## Layer 1 — open-source baseline rules

These should be **errors**, not warnings, in CI.

### Latch inference

- No `always_comb` block with incomplete signal assignments.
- No `if` without `else` in `always_comb` if the assigned signal could
  hold previous value.
- Verilator: `LATCH`.

### Combinational loops

- No combinational loop through any signal.
- Verilator: `UNOPTFLAT`.

### Mixing blocking and non-blocking

- No `<=` and `=` in the same `always_ff`.
- Verilator: `BLKANDNBLK`.

### Undriven and multi-driven signals

- Every internal signal has exactly one driver.
- No `always_ff` and continuous assign on the same signal.
- Verilator: `UNDRIVEN`, `MULTIDRIVEN`.

### Width mismatches

- Every assignment has matched widths on LHS and RHS.
- No silent zero-extend or truncate.
- Verilator: `WIDTH`.

### Implicit wires

- Every signal is declared before use.
- No implicit nets.
- Verilator: `IMPLICIT`.

### Port direction mismatches

- Module instantiation port direction matches declaration.
- Verilator: `PINMISSING`, `PINNOTFOUND`.

### Style — `always_ff` / `always_comb`

- No `always`. Use `always_ff` for sequential, `always_comb` for combinational.
- No `always @(*)`. Use `always_comb`.
- Verilator: enforce with custom rules or via SLang strict mode.

### Sensitivity lists

- `always_comb` auto-derives. Don't write explicit sensitivity for combinational.
- Sequential `always_ff @(posedge clk)` only — no `always_ff @(*)`, no
  `always_ff @(posedge a or posedge b)` (use a single clock).

---

## Layer 2 — commercial lint additional rules

These typically come pre-configured in SpyGlass / VC SpyGlass policy
files. Highlights:

### Clock and reset

- Single clock per module.
- Reset is consistent (sync vs async, polarity).
- Reset is connected through the hierarchy (no dangling reset inputs).

### Naming

- Module name matches file name.
- Port names follow direction suffix convention.
- No reserved word collisions.

### Generate blocks

- Each `generate` is named.
- No nested generate without intermediate scope.

### Case statements

- `case` has `default` branch.
- `unique case` / `priority case` used where intent allows synthesis
  optimization.
- `case` does not enumerate parametric values without bounds check.

### Coverage

- Every state machine has 100% reachable state coverage.
- Every multi-bit case has every value coverage requirement met (or
  explicit waiver).

### Combinational paths through module boundaries

- No combinational path from input to output without a flop.
- Exception: bypass paths must be marked.

---

## Layer 3 — CDC rules

These are typically a separate tool from general lint.

### Synchronizer requirements

- Every CDC has a documented synchronizer.
- Synchronizer is in a dedicated module, not inline.
- Synchronizer style matches the project policy (2-flop, async-FIFO,
  handshake).

### Reset CDC

- Reset crossing clock domains is properly synchronized.
- Reset deassertion is synchronous to its clock domain.

### Glitch immunity

- Combinational logic before a CDC flop is bounded (often, no
  combinational logic at all).
- No glitchy signals (multi-bit changing values asynchronously) cross
  without async-FIFO.

### Documentation

- Every CDC is in the project's CDC document.
- The CDC report has been reviewed and signed off.

---

## Introducing lint to a mid-project codebase `[abstract]`

If lint hasn't been enforced from day one:

1. **Run lint, count violations per file.** Don't try to fix them all at once.
2. **Add a CI gate that blocks regressions.** New violations cause build
   failures. Existing ones are tolerated for now.
3. **Allocate cleanup work in priority order**: CDC first, latches second,
   width mismatches third.
4. **Drive count to zero** over 2–4 weeks of background work.
5. **Once at zero, flip the gate** — even existing violations now block
   the build.

This works because the **regression gate** stops the bleeding immediately;
the **cleanup work** drains the backlog.

---

## Waivers `[abstract]`

Some lint findings are legitimate. Waiver them, don't suppress them.

A waiver:

- Names the specific finding (file, line, rule).
- Justifies why it's acceptable.
- Has an expiry (review at end of phase).
- Is reviewed at code review time, not bypassed.

Bad: `// lint_off LATCH` with no comment.
Good: `// lint_off LATCH (intentional latch for power-gate retention; reviewed phase 4)`.

---

## CI integration `[abstract]`

Lint runs as a separate CI job, not as part of the simulation regression.

- Per-commit: layer 1 (open-source baseline) on changed files.
- Per-PR: layer 1 on the whole project.
- Nightly: layer 2 + layer 3 on the whole project.
- Weekly: full report aggregation, waiver review.

Failures in layer 1 block the merge. Layer 2 and 3 generate reports that
are reviewed in scheduled meetings, not necessarily blocking.

---

## Common lint failure modes `[abstract]`

- **Lint passes locally, fails in CI.** Tool version mismatch. Pin tool
  versions in CI.
- **Lint result depends on synthesis library.** Some rules check
  library-specific properties. Document library version.
- **Lint accepts something the simulator rejects (or vice versa).** They
  have different parsers. The CI should run both.
- **Waivers accumulate.** A waiver review process is essential. Without
  it, the rule set effectively decays.
- **A new rule is enabled, hundreds of violations appear.** Disable, fix
  in batch, re-enable. Don't merge a rule expansion that fails CI.
