# Case: BOOM `[case: BOOM]`

BOOM (Berkeley Out-of-Order Machine) is an open-source out-of-order
RISC-V core in Chisel. It's a good study case for *complex* RTL design,
in contrast to Ibex's small-design simplicity.

- Repository: https://github.com/riscv-boom/riscv-boom
- Documentation: https://docs.boom-core.org/

---

## What BOOM does well

- **Modular pipeline.** Each pipeline stage is a Chisel module.
- **Parameterized issue width, ROB size, etc.** Configurations are
  top-level Chisel parameters.
- **Difftest-ready.** Compatible with the OpenXiangShan/difftest cosim
  setup and Spike commit-log diff.
- **Public methodology.** The team publishes design papers and tracks
  RTL evolution openly.

---

## Why study BOOM

For projects that need to scale beyond an in-order datapath, BOOM is the
public reference for:

- Out-of-order issue and ROB design.
- Memory-disambiguation and load-store unit handling.
- Branch prediction and recovery.

The Chisel source is more compact than equivalent SystemVerilog would be,
but the RTL discipline questions are the same: module boundaries,
synthesizability, observability.

---

## What's borrowable `[abstract]`

- **Pipeline modularity at scale.** BOOM's stage-by-stage decomposition
  is a guide for how to slice a larger design into reviewable modules.
- **Parameter-driven configuration.** BOOM scales from "BoomConfig" to
  "MegaBoomConfig" by parameter; no separate codebases.
- **Test infrastructure integration.** BOOM ships with regression suites
  and CI gates that catch architectural regressions.

---

## What's specific to BOOM

- It's Chisel, not SystemVerilog. Translating Chisel patterns to SV
  works but isn't 1:1.
- BOOM's complexity assumes a research-team scale of contributors.
  Small projects probably should not start at BOOM-level sophistication.

---

## Takeaway `[abstract]`

For a project that's transitioning from "small simple design" to
"complex out-of-order design", BOOM is the public reference for
microarchitectural decisions and for the level of RTL discipline needed
at that scale. The lessons transfer across HDL choices.

When in doubt about scaling discipline, look at BOOM's history of how
they handled growth, not at how they look today.
