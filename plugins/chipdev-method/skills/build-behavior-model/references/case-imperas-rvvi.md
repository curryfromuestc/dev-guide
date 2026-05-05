# Case: ImperasDV + RVVI `[case: Imperas DV / RVVI]`

ImperasDV is a commercial RISC-V verification environment from Imperas
(now Synopsys). It uses the open RVVI (RISC-V Verification Interface)
standard for cosim integration.

- Imperas DV: https://www.synopsys.com/verification/imperasdv.html
- RVVI standard: https://github.com/riscv-verification/RVVI

---

## What RVVI standardizes

RVVI is an open SystemVerilog interface for connecting a reference model
to a DUT for retirement-level cosim. It defines:

- A **trace interface** (`RVVI-TRACE`): per-retire records the DUT pushes
  to the ref. Includes PC, written register, load/store data, mode change,
  trap entry/exit.
- A **state interface** (`RVVI-STATE`): the ref's architectural state at
  any retirement boundary, queryable by the testbench for comparison.
- A **memory interface** (`RVVI-MEM`): DiffMem-equivalent — DUT feeds
  load values to the ref.

These interfaces are SystemVerilog `interface` declarations with DPI-C
backing. The DUT and ref both bind to them.

---

## Configurable state mask

The ImperasDV implementation supports staged enabling of state comparison:

- Phase A: only PC and instruction encoding compared.
- Phase B: + general-purpose registers.
- Phase C: + CSRs.
- Phase D: + memory writes.
- Phase E: full state.

This staged enabling is what lets a verification team bring up difftest
incrementally without drowning in mismatches on day one.

---

## Architecture summary

- ImperasDV ships a SystemVerilog testbench front-end.
- The reference model is a riscvOVPsim binary (commercial), linked via
  DPI-C.
- The DUT (RTL) instruments its retire signals to drive RVVI-TRACE.
- The testbench compares state at each retirement boundary using RVVI-STATE.
- Mismatches are reported with the offending field and value on each side.

---

## What's borrowable into a custom difftest setup `[abstract]`

Even if not using ImperasDV commercially, several patterns transfer:

1. **Standardize the SV interface.** Whether RVVI or a project-specific
   equivalent, having a documented `interface` for the ref-DUT boundary
   prevents drift.
2. **Configurable state mask.** Stage in PC → +GPR → +CSR → +memory.
   Don't compare everything from day one.
3. **Standardize the memory feed.** The DUT pushes load results; the ref
   doesn't model memory independently.
4. **Async events via the trace channel.** Don't have the ref generate
   its own.

---

## What's specific to commercial use

- Imperas's reference (riscvOVPsim) is closed-source. For open projects,
  Spike or NEMU substitute.
- Some RVVI features depend on specific Imperas extensions.

---

## Takeaway `[abstract]`

RVVI is the most concrete public template for retirement-level cosim
between a custom ref and a DUT. Even when using NEMU or Spike, adopting
the **interface shape** (RVVI-TRACE / RVVI-STATE / RVVI-MEM) gives the
project a documented contract that survives ref-model substitution.

Recommendation: for any new difftest setup, look at RVVI before defining
your own interface. Borrow the shape; let the implementation be your
own.
