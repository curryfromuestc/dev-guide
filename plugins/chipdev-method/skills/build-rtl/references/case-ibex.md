# Case: lowRISC Ibex `[case: Ibex]`

Ibex is a small, lowRISC-developed open-source RISC-V CPU widely used as
a teaching and integration example. Its SystemVerilog code is a strong
reference for clean RTL discipline.

- Repository: https://github.com/lowRISC/ibex
- Documentation: https://ibex-core.readthedocs.io/

---

## What Ibex does well

- **Lint-clean baseline.** Ibex maintains lint-clean status against
  Verilator and Verible. CI enforces this.
- **Module boundary discipline.** Each pipeline stage is its own module
  with clear ports.
- **Configurability via parameters.** Ibex supports multiple
  configurations (RV32E, RV32IMC, etc.) without hand-coding.
- **Reset strategy is documented.** Synchronous active-low across all
  modules.
- **CDC handling.** External signals (debug, irq) cross to the core
  clock through documented synchronizers.
- **Difftest-ready.** RVFI ports expose retirement information for
  cosim with Spike or other refs.

---

## What's borrowable `[abstract]`

For a new SystemVerilog project:

1. **Adopt Ibex's lint posture.** Run Verilator `--lint-only` in CI from
   day one. Treat warnings as errors.
2. **Adopt Ibex's RVFI-like retirement port.** Even if your DUT isn't
   RISC-V, expose architectural retirement events via a dedicated
   `interface` for difftest.
3. **Adopt Ibex's parameterization style.** Configurations are top-level
   parameters; modules accept them via parameter ports; no `\`define`
   for configuration.
4. **Adopt Ibex's documentation style.** Each module's header has a
   one-paragraph purpose statement.

---

## What's specific to Ibex

- It's small. Patterns scale with care; Ibex has no out-of-order issue,
  no cache, no MMU. Larger designs need additional discipline.
- The configuration space is enumerated; for designs with many
  micro-architecture options, parameter explosion is real.

---

## Takeaway `[abstract]`

Ibex is the cleanest small-CPU SystemVerilog reference. For first-time
RTL projects, study Ibex's directory layout, module boundary discipline,
and CI enforcement. Most of these patterns work at any scale; the ones
that don't (e.g., the small-design simplifications) are obvious as you
grow.
