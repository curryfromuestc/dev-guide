# Scheduler Comparison

Different cycle-accurate simulators take different scheduling approaches.
This compares the main public approaches against the non-blocking
`advance(cycles)` recommended in `build-perf-model`.

---

## Custom non-blocking advance `[industry-pattern]`

The default recommendation in this plugin.

- Each module exposes `advance(int cycles)` and `idle()`.
- Scheduler walks all registered modules per simulation step in fixed
  order; calls `advance` only on non-idle modules.
- No coroutines, no `wait()`.

Pros: deterministic, fast, easy to debug, supports idle skip.
Cons: needs framework code; a learning curve for engineers used to SC_THREAD.

---

## SystemC SC_THREAD `[industry-pattern]`

Classic SystemC. Each module is a thread; `wait()` yields to the scheduler.

- Strong ecosystem, mature kernel.
- Fits naturally for state-machine-style modules.

Pros: idiomatic SystemC; existing TLM IP works directly.
Cons: stack switches cost; non-deterministic scheduling order; harder to
debug with concurrent tracebacks. Idle skip not natively supported.

When to use: legacy IP integration, or workloads that genuinely benefit
from per-module concurrency. Default to non-blocking advance otherwise.

---

## gem5 SimObject + tick scheduling `[case: gem5]`

- Repository: https://github.com/gem5/gem5
- Each component is a `SimObject`.
- Events scheduled on a global event queue keyed by simulation tick.
- Tick advances to the next scheduled event (discrete-event).

Pros: efficient when events are sparse (long quiet periods).
Cons: every interaction is an event scheduling call; throughput drops
under dense traffic.

When to use: simulators where activity is sparse (memory-system-only
models, infrequent NoC traffic). Less suited for fully active datapath
simulators.

---

## SST `[case: SST]`

- Repository: https://github.com/sstsimulator/sst-core
- Discrete-event scheduling at component granularity.
- Designed for distributed multi-node simulation.

Pros: scales to massively parallel simulation.
Cons: eventing overhead; coupling between components is via event sends.

When to use: HPC-system-level simulation, multi-node interconnect
research.

---

## Verilator + custom driver `[case: Verilator]`

- Repository: https://github.com/verilator/verilator
- Verilator generates a `eval()` function for the RTL design.
- A custom C++ driver calls `eval()` per cycle and orchestrates I/O.

Pros: cycle-accurate by construction (it's running RTL).
Cons: it's the RTL; there's no simulator-side abstraction. A C++ "scheduler"
in this context is the testbench, not a simulator.

When to use: when the project's "performance model" is actually
"Verilator-on-RTL". Common for research projects without a separate
SystemC simulator.

---

## Selection summary `[abstract]`

| Project profile | Scheduler |
|---|---|
| Fully active datapath simulator, custom modules | Non-blocking advance |
| Mostly idle, event-driven workload | gem5-style discrete event |
| Multi-node distributed | SST |
| Direct RTL co-simulation | Verilator + driver |
| Legacy SystemC IP integration | SC_THREAD where required, advance everywhere else |

The non-blocking advance approach combines well with all the
recommendations elsewhere in the plugin (idle skip from invariant 6,
mempool from `build-perf-model`, deterministic ordering from invariant 6).
