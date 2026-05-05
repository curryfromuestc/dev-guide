# Case: RVVI `[case: RVVI]`

RVVI (RISC-V Verification Interface) is an open SystemVerilog interface
standard for connecting reference models to RTL DUTs at retirement
granularity. It's the most concrete public template for retirement-level
cosim interfaces.

- Repository: https://github.com/riscv-verification/RVVI
- Background: https://github.com/riscv-verification/RVVI/blob/master/README.md

---

## Three sub-interfaces

### RVVI-TRACE

A SV `interface` carrying per-retire records:

- PC of retired instruction.
- Instruction encoding.
- Written register (id + value).
- Mode change (privilege, debug).
- Trap entry / exit info.
- Memory access (read / write, address, value).

The DUT drives this on every architectural retirement.

### RVVI-STATE

A SV `interface` carrying the ref model's architectural state at any
retirement boundary:

- All architectural registers (GPR, FPR, CSR).
- PC.
- Privilege state.
- Memory at queryable addresses.

The testbench reads this and compares to the DUT's state.

### RVVI-MEM

A SV `interface` for memory feed (DiffMem-equivalent):

- The DUT calls when it has a load result.
- The ref accepts the value into its memory before committing the load.

---

## Configurable state mask

A standard part of RVVI: state comparison is masked. Common phases:

- Phase A — only PC.
- Phase B — + general-purpose registers.
- Phase C — + CSRs.
- Phase D — + memory writes.
- Phase E — full state.

This staging is not unique to RVVI but is *standardized* by it.

---

## What RVVI standardizes

- The SV interface shape (signal names, types, semantics).
- The retirement record granularity.
- The memory-feed protocol.
- The async-event forwarding mechanism.
- The state-mask configuration.

These standardizations let multiple reference models (Spike, NEMU,
ImperasDV) and multiple DUTs interoperate.

---

## Borrowable patterns `[abstract]`

For a non-RISC-V difftest project:

1. **Define your project's "RVVI-equivalent."** A SV interface for the
   DUT-to-ref boundary. Document signal names and semantics.
2. **Three sub-interfaces.** Trace (DUT pushes retires), State (ref
   exposes architectural state), Mem (DUT pushes load values).
3. **Configurable state mask.** Always start narrow and widen.
4. **Generate from the IDF.** The probe interface, like the regular
   interfaces, should come from the project's DSL.

---

## Specifics

- RVVI is RISC-V-shaped. The SV interface declarations have RISC-V-specific
  field widths and CSR enums. For non-RISC-V projects, the *shape*
  transfers; the specific signals don't.
- RVVI-TRACE assumes in-order retirement at multi-commit granularity.
  Out-of-order architectures (BOOM-class) need extension.

---

## Takeaway `[abstract]`

RVVI is the strongest public template for difftest interface shape.
Even when not building RISC-V, the three-sub-interface pattern (trace +
state + memory feed) and the configurable-state-mask pattern transfer
directly.

For any new difftest project: study RVVI's `interface` definitions before
designing your own. Most engineering decisions have already been made by
the standard's authors; reuse them.
