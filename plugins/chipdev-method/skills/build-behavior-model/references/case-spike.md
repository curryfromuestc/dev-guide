# Case: Spike (riscv-isa-sim) `[case: Spike]`

Spike is the official RISC-V ISA simulator. It's the canonical reference
behavior model for RISC-V designs.

- Repository: https://github.com/riscv-software-src/riscv-isa-sim
- Maintainer: RISC-V International.

---

## Architecture summary

- C++ functional simulator of the RISC-V ISA.
- Supports user-mode and privileged spec.
- Per-hart simulation; multi-hart by lockstep.
- ISA extensions modularized (M, A, F, D, V, etc.).
- Runs as a binary or as a linked `.so` library.

---

## State contract

Spike exposes architectural state cleanly:

- General-purpose registers (`processor_t::state.XPR`).
- FP and vector registers.
- PC.
- All architectural CSRs.
- Memory (via a host-side memory map).

This state contract is what makes Spike usable as a difftest reference:
external code can compare every architectural element against a DUT.

---

## Difftest integration patterns

Spike is used as a reference model in several published difftest setups:

- **lowRISC Ibex cosim** uses Spike with RVFI-style retire records pushed
  from the DUT.
- **Chipyard** projects diff Spike's commit log against RTL execution
  traces (offline).
- **OpenXiangShan/difftest** can be configured to use Spike (though NEMU
  is the more common ref).

---

## What makes Spike effective as a ref

- **Clear architectural state contract**, exposed without micro-arch
  contamination.
- **Modular ISA implementation**, so adding a custom extension is
  straightforward.
- **Linkable as a `.so`**, avoiding IPC overhead.
- **Memory model is a flat byte array**, easy to feed externally.

---

## What makes Spike imperfect as a ref

- **Spike runs ahead by default**: it doesn't naturally accept "here's
  the DUT's loaded value" without modification. Forks like NEMU
  (with DiffMem) solve this; vanilla Spike requires custom hooking.
- **Async events**: Spike can take interrupts at any retire boundary,
  but coordinating that with a DUT's pipeline requires the standard
  forwarding pattern (`build-behavior-model` "Async event handling").
- **Non-architectural CSRs** (`mcycle`, perf counters) drift; need to
  be masked from comparison or fed from DUT.

---

## Takeaway `[abstract]`

Spike is the cleanest example of an architectural-state-only ref model
(`build-behavior-model` invariants applied). When designing a custom
behavior model for a non-RISC-V ISA or for an accelerator, study Spike's
state contract layout — it's what made the project usable across so many
DUTs.

For a project building its own ref:

- Match Spike's discipline: separate `state_t` from runtime.
- Expose every architectural element via probes.
- Don't model micro-architecture (no pipeline buffers, no caches).
- Pack as `.so`.
