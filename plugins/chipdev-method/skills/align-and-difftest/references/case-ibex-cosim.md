# Case: lowRISC Ibex Cosim `[case: Ibex cosim]`

Ibex's cosim setup is a clean, smaller-scale reference for retirement-
level difftest. It uses Spike (with a lowRISC fork) as the reference and
RVFI as the trace interface.

- Documentation: https://ibex-core.readthedocs.io/en/latest/03_reference/cosim.html
- lowRISC Spike fork: https://github.com/lowRISC/riscv-isa-sim

---

## Architecture summary

- **Reference model**: Spike, lowRISC fork, packaged as a `.so`.
- **DUT**: Ibex core, instrumented with RVFI ports.
- **Trace interface**: RVFI (RISC-V Formal Interface) — provides per-retire
  records: PC, instruction, written-register, memory access.
- **Cross-language**: DPI-C, with the Spike `.so` linked into the
  testbench.
- **Sampling**: retirement-driven; each Ibex retire triggers a Spike step.
- **Drive direction**: DUT pushes ref via DPI calls.

---

## What Ibex cosim does well

- **Small and readable.** The whole cosim wrapper is a few hundred lines
  of code. Easy to study end-to-end.
- **RVFI standard interface.** The DUT-side trace is a documented SV
  interface; not a proprietary format.
- **Memory feed.** Load results are forwarded to Spike before Spike
  commits the load — same pattern as NEMU's DiffMem.
- **Async event forwarding.** Interrupts injected at the Ibex side are
  forwarded to Spike before Spike commits the next instruction.

---

## What's borrowable `[abstract]`

For a small or first-time difftest setup:

1. **RVFI as the trace interface.** Even non-RISC-V designs benefit from
   adopting RVFI's *shape* (retire-record + memory access + trap
   information).
2. **The minimal cosim wrapper.** Ibex's wrapper code is a tutorial in
   how few lines it takes to get a difftest running.
3. **The lowRISC Spike fork.** Demonstrates how to take a vanilla Spike
   and add the DiffMem-equivalent + async-event-injection APIs.

---

## Limitations

- **Single-hart only** out of the box. Multi-core requires hand-extension.
- **No snapshot/rollback.** Mismatch debugging is "open the wave from
  the start" — fine for short tests, painful for long.
- **In-order pipeline only.** No multi-commit support; assumes one
  retire per cycle.

---

## Takeaway `[abstract]`

Ibex cosim is the smallest viable difftest reference. For projects
starting out, study Ibex cosim before OpenXiangShan/difftest — it's
easier to understand, and the patterns scale up.

Specifically: get a one-hart, no-snapshot, retirement-driven difftest
working in the style of Ibex cosim **first**. Add OpenXiangShan-style
features (multi-commit, LightSSS, multi-core) as they become necessary.
