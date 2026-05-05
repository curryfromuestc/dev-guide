# Case: libsystemctlm-soc `[case: libsystemctlm-soc]`

libsystemctlm-soc is Xilinx's open-source bridge library between
SystemC/TLM-2.0 models and Verilator-driven RTL. It illustrates the
"transactor" approach to RTL co-simulation.

- Repository: https://github.com/Xilinx/libsystemctlm-soc

---

## Architecture summary

- **SystemC/TLM-2.0 environment** runs the high-level SoC model, often
  including QEMU as a CPU model.
- **Verilator-driven RTL** runs the design-under-test.
- **Transactor modules** in `libsystemctlm-soc` translate between TLM-2.0
  payloads and AXI / AHB / wire-level signals.

The transactor is the bridge: it accepts TLM transactions on one side,
asserts SV signals to drive RTL, captures the RTL response, and converts
it back to TLM.

---

## When libsystemctlm-soc is the right tool

- The SoC model is in SystemC/TLM-2.0 (e.g., a Xilinx Versal model).
- A specific RTL block (an accelerator, a custom IP) needs to run inside
  the SoC simulation.
- The integration point is at the bus level (AXI / AHB), not at the
  retirement / commit level.

This is **transaction-level cosim**, not retirement-level cosim. It's
the right pattern when:

- The DUT doesn't have a meaningful "retirement" semantic (e.g., it's a
  DMA engine, an accelerator, or a peripheral).
- The reference is a SystemC/TLM-2.0 model that already speaks bus
  semantics.

---

## How it differs from RISC-V difftest

| Dimension | libsystemctlm-soc | OpenXiangShan/difftest |
|---|---|---|
| Granularity | Bus transaction | Instruction retirement |
| Reference | SystemC TLM-2.0 model (often QEMU) | NEMU or Spike `.so` |
| Bridge | TLM ↔ SV transactor | DPI-C with packed structs |
| Sampling | On bus transaction edge | On retire boundary |
| Memory model | Shared TLM memory | DiffMem-style feed |

Both are valid for their respective use cases.

---

## Borrowable patterns `[abstract]`

For accelerator-style projects where retirement-level isn't applicable:

1. **Transactor abstraction.** Whether using libsystemctlm-soc or rolling
   your own, separate the bridge logic from the rest of the testbench.
2. **TLM-2.0 payload format.** Standardized format makes mixing
   different ref models easier.
3. **Bus-level memory sharing.** For accelerators, the ref model and DUT
   often share memory naturally via bus transactions.

---

## What's specific

- libsystemctlm-soc is Xilinx-flavored; the AXI/AHB transactors assume
  Xilinx conventions.
- The library targets Verilator; using a different RTL simulator
  requires hooking via TLM bridges.

---

## Takeaway `[abstract]`

For accelerator difftest, libsystemctlm-soc is the strongest public
template for transaction-level co-simulation. When the reference is a
SystemC/TLM-2.0 model and the DUT is in a SystemVerilog environment,
this library or its patterns are usually the right starting point.

For ISA-style cores (CPUs), prefer retirement-level cosim
(OpenXiangShan/difftest, Ibex cosim) — libsystemctlm-soc's bus-level
bridge is too coarse for instruction-level alignment.
