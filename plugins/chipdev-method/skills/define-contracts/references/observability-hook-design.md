# Observability Hook Design

How to design probes so the same set of points serves debug, dump, and
difftest — without scattering ad-hoc instrumentation across the project.

---

## What a probe is `[abstract]`

A probe is a named, typed sample point in a module. It carries:

- A **scope** — which module, which sub-block.
- A **time anchor** — when in the module's tick is the sample taken.
- A **data shape** — what fields it carries.
- A **purpose** — debug log, dump file, difftest comparison, performance
  counter.

A probe is **not** "every signal exposed for debugging". It is a curated
contract.

---

## Probe categories

| Category | Time anchor | Consumer |
|---|---|---|
| Architectural commit probe | At architectural state change | Difftest |
| Transaction-edge probe | At interface transaction completion | Difftest, dump, monitor |
| Event probe | On event fire | Counter, debug |
| State sample probe | On configurable cadence | Dump, perf trace |
| Internal probe | Wherever module developer chose | Debug only |

The first three are part of the **observability contract** (see
`define-contracts`). The last two are local debug aids and should not
become load-bearing for difftest.

---

## Generating probes from the DSL `[industry-pattern]`

A pattern only available when the project uses an interface DSL (IDF/HDF):

For every interface, the generator emits:

1. C++ struct + serialization (for the simulator).
2. SystemVerilog interface (for RTL).
3. **DPI-C probe header** (for difftest).
4. Optionally: a Python class (for verification env).

The DPI-C probe header is the third emission target. Both ref model and
RTL include it. Signal sets cannot drift between sides because they come
from the same source.

```c
// Generated DPI header for an interface.
extern "C" void diff_probe_Cmd_Packet_IF(
    uint8_t  tag,
    uint8_t  opcode,
    uint64_t payload);
```

The RTL calls `$diff_probe_Cmd_Packet_IF(...)` at every transaction edge;
the simulator implements it to forward to the difftest framework. Both
sides agree on the field set.

---

## Architectural commit probes `[abstract]`

The behavior model exposes architectural state via probes. The RTL DUT
calls into the same probe interface at architectural commit moments.

For an ISA design, the typical probe set:

```c
extern void diff_probe_commit_pc(uint64_t pc);
extern void diff_probe_commit_register(uint8_t id, uint64_t value);
extern void diff_probe_commit_csr(uint16_t id, uint64_t value);
extern void diff_probe_commit_memwr(uint64_t addr, uint64_t data, uint8_t size);
extern void diff_probe_inject_irq(uint8_t irq_id);
```

For an accelerator design, the probes are at transaction boundaries:

```c
extern void diff_probe_input_transaction(uint8_t kind, uint64_t* data);
extern void diff_probe_output_transaction(uint8_t kind, uint64_t* data);
```

---

## Transaction-edge probes `[abstract]`

Whenever an interface transaction completes (sender/receiver agree, or
`valid` rises with `ready` high), a probe fires.

This is what `prot_valid` and `prot_validRdy` interfaces support: the
generator emits the probe call at the protocol's "transaction commit"
moment.

Used by:

- Difftest at transaction-driven sampling.
- Dump infrastructure (per-interface logs).
- Monitor / scoreboard in verification environments.

---

## Probe time anchor — the critical decision `[abstract]`

The most common probe bug: the probe fires at slightly different moments
on ref and DUT.

For RTL: probes always fire on `posedge clk`, after the transaction
commits in that cycle. The probe is "post-commit".

For the simulator: probes fire after the `advance(cycles)` step that
processed the transaction. This is also "post-commit".

For the behavior model: probes fire at the architectural step that
matches the architectural moment in the DUT. **Not** at the simulator's
internal time progression — at the architectural moment.

If these three time anchors don't match, difftest false positives proliferate.

---

## Probe gating — keep them out of synthesis `[abstract]`

In RTL:

```systemverilog
`ifdef DIFFTEST
  always_ff @(posedge clk) begin
    if (commit_valid) begin
      $diff_probe_commit_pc(commit_pc);
    end
  end
`endif
```

The `\`ifdef DIFFTEST` block is excluded from synthesis builds. Synthesis
sees no probe; simulation with `+define+DIFFTEST` sees probes.

In simulator:

```cpp
if (cfg->difftest_enabled) {
  diff_probe_commit_register(reg_id, reg_value);
}
```

Default-off; enabled by config.

In behavior model:

The probes are **always on**. The behavior model exists to be observed.

---

## Probe field skip — `diff_skip` `[abstract]`

Some fields are part of the interface but should not participate in
difftest comparison:

- Sequence numbers.
- Per-implementation latency counters.
- Timestamps that depend on sim-time.

Mark these with `(* diff_skip = 1 *)` in the IDF. The generator emits the
probe but excludes the field from the difftest comparison.

---

## Internal probes for debugging `[abstract]`

Module developers can add ad-hoc internal probes for their own debugging:

```cpp
if (mLog->is_enabled("module.internal.fifo_state")) {
  *mLog->get_stream() << "fifo size: " << mFifo.size() << "\n";
}
```

These are not part of the observability contract; they're local. They're
filtered by name through the dump configuration.

Do not promote internal probes to the observability contract without the
DSL backing. Promotion without DSL produces drift.

---

## Common observability failure modes `[abstract]`

- **Probes added after module is functional.** Bolting them on later
  forces re-architecting the module's tick to expose state. Pre-embed.
- **Probes drift between ref and DUT.** Add a field to ref's state,
  forget to add it to the DUT's probe — mismatch on noise. Generate
  from DSL.
- **Probe fires too early on one side.** Same architectural moment, but
  ref samples one tick early. Difftest produces false positives that
  trace to "probe location wrong". Anchor probes at architectural commit.
- **Probes always on in synthesis builds.** Wastes silicon. Always wrap
  in `\`ifdef DIFFTEST`.
- **Probe parameters don't match across the project.** One module uses
  `(uint64_t pc)`, another uses `(uint64_t pc, uint8_t hart_id)`.
  Standardize via the DSL.
