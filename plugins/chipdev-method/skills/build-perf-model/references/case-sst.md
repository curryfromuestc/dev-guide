# Case: SST `[case: SST]`

The Structural Simulation Toolkit (SST) is a discrete-event simulator
designed for HPC system-level simulation. Like gem5, it illustrates an
alternative to the non-blocking-advance scheduler.

- Repository: https://github.com/sstsimulator/sst-core
- Documentation: https://sst-simulator.org/

---

## Architecture summary

- **Components** are simulation units, similar to gem5 SimObjects.
- **Events** are scheduled on a global event queue.
- **Links** connect components and carry events with optional latency.
- **Distributed simulation** is first-class: components on different
  ranks communicate via MPI; the global event ordering preserves
  determinism.

---

## What SST does that's distinctive

- **Multi-rank parallelism**: SST is designed to scale across MPI ranks.
  Components are assigned to ranks; cross-rank events are conservatively
  scheduled to maintain causality.
- **Component-level checkpointing**: every component can serialize its
  state.
- **Modular component library**: Memory hierarchy, interconnect, and CPU
  models are separate components that can be mixed.

---

## When SST is the right answer

- System-level simulation across many nodes (HPC clusters).
- Memory and interconnect studies that don't need cycle-accurate cores.
- Research projects mixing core models from different sources.

---

## When SST is wrong

- Single-chip cycle-accurate simulation. The MPI infrastructure is overkill.
- Continuous-activity datapath simulation. The eventing overhead dominates.
- Tight integration with bespoke RTL. SST's component interface doesn't
  naturally map to interface DSLs (IDF/HDF).

---

## Takeaway `[abstract]`

SST is the right tool for *system*-level simulation across nodes. For a
*chip*-level cycle-accurate simulator, the non-blocking-advance scheduler
is typically simpler and faster.

Borrow from SST: the discipline of explicit per-link latency annotation,
and the patterns for distributed checkpointing if your simulator might
eventually need to scale beyond one host.
