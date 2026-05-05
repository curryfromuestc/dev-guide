# Case: NEMU `[case: NEMU]`

NEMU is a fast functional simulator originally for RISC-V, used as the
default reference model for the OpenXiangShan project.

- Repository: https://github.com/OpenXiangShan/NEMU

---

## Architecture summary

- C functional simulator with a minimal architectural state.
- Designed for **speed first**: NEMU is significantly faster than Spike
  on most workloads.
- Modular ISA support: RISC-V, LoongArch, x86, and others.
- Linkable as a `.so` for difftest integration.
- Provides the **DiffMem** API: the DUT pushes load results into NEMU
  before NEMU commits the load.

---

## DiffMem — the key contribution

DiffMem solves one of the worst false-positive sources in difftest:
implementation-defined memory regions where ref and DUT can legitimately
diverge.

The pattern:

1. DUT executes a load. RTL retires it with the loaded value.
2. Before NEMU steps the same instruction, DUT calls
   `nemu_difftest_set_mem(addr, value)`.
3. NEMU's load reads from this fed-in value, not from its own memory.
4. NEMU commits the load with the same architectural effect as DUT.

This eliminates the entire class of "ref disagrees with DUT on what's at
address X" mismatches — most of which trace to MMIO, UART, weakly-ordered
shared memory.

---

## Async event integration

NEMU is designed to be **driven** by the DUT, not to drive itself. Async
events (interrupts, exceptions) arrive via API calls from the DUT-side
testbench:

```c
nemu_difftest_inject_irq(irq_id);
```

NEMU then injects the IRQ at its next architectural commit, matching the
DUT's commit boundary.

---

## What's borrowable into a custom behavior model `[abstract]`

NEMU's design choices are very transferable:

1. **Speed-first architecture.** Skip everything not architecturally
   visible. Inline the state struct. No virtual functions in the hot path.
2. **DiffMem-style memory feed.** Don't let the ref have an independent
   memory model.
3. **Driven, not driver.** The ref accepts API calls; it doesn't run
   its own clock.
4. **`.so` packaging.** Avoid IPC.
5. **Modular extension support.** New ISA features are added by extension,
   not by modifying the core.

---

## What's harder to borrow

- NEMU is RISC-V-shaped (and LoongArch / x86, but ISA-shaped). For an
  accelerator (GPU, NPU), the "architectural state" is different —
  NEMU's exact state layout doesn't map.
- NEMU's testing harness is tightly integrated with OpenXiangShan's
  testbench. Extracting it for a different project requires effort.

---

## Takeaway `[abstract]`

NEMU is the strongest open example of a **fast** ref model with
**clear difftest integration semantics** (DiffMem, driven design,
async-event API). The patterns generalize to any ISA-style or
accelerator-style behavior model.

For an accelerator project: build a "DiffMem-equivalent" for the data
buffers your DUT loads from. The principle (DUT feeds ref) transfers
even when the data shape differs.
