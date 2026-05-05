# Case: gem5 `[case: gem5]`

gem5 is a public-license cycle-accurate simulator widely used for
microarchitecture research. It illustrates an alternative to the
non-blocking-advance scheduler recommended in `build-perf-model`.

- Repository: https://github.com/gem5/gem5
- Documentation: https://www.gem5.org/

---

## Architecture summary

- **SimObjects** are the units of simulation. Each is a Python-configured
  C++ class.
- **Events** are scheduled on a global priority queue keyed by simulation
  tick. The scheduler advances time to the next event.
- **Ports** connect SimObjects via packet send/receive. Ports are typed
  (master / slave) and route packets through the connection graph.
- **Configuration** is via Python scripts that instantiate and connect
  SimObjects.

---

## Comparison to the non-blocking-advance approach `[abstract]`

| Dimension | gem5 | Non-blocking advance |
|---|---|---|
| Tick model | Discrete-event (advance to next event) | Fixed-interval (advance N every step) |
| Module entry | Event handler called when scheduled | `advance(cycles)` called every step |
| Idle handling | Naturally handled by no events scheduled | Explicit `idle()` check + skip |
| Coupling | Via Port packets | Via `Conn` / `proc_*` callbacks |
| Determinism | Strong (priority queue is deterministic) | Strong (fixed module order) |
| Performance under heavy traffic | Eventing overhead grows | Constant per-tick overhead |
| Performance under light traffic | Excellent (advance to next event) | Skips idle modules but still walks the list |

When to prefer gem5-style:

- Activity is sparse and bursty.
- Events naturally occur at known absolute simulation times.
- Multi-instance simulation where most instances are idle most of the time.

When to prefer non-blocking advance:

- Activity is dense and continuous.
- Cycle-accurate datapath simulation with most modules active most of
  the time.

---

## What's borrowable into a custom simulator

Even if not adopting the full gem5 model, several gem5 ideas transfer
cleanly:

- **Python configuration** — gem5's Python scripts are a pleasant alternative
  to JSON/YAML for non-trivial topology configuration. You give up some
  validation but gain expressiveness.
- **Port-based connection graph** — packets-as-first-class transactions
  with sender/receiver flow control.
- **Statistics infrastructure** — gem5 has a mature stats system that
  aggregates per-instance counters. Borrowable as a design template.

---

## What doesn't transfer

- The discrete-event scheduler doesn't replace `advance(cycles)` for
  fully active datapath simulation. Mixing the two is possible but
  complex.
- gem5's checkpointing is feature-rich but tied to its serialization;
  use as inspiration only.

---

## Takeaway `[abstract]`

gem5 is a successful counterpoint: a different scheduler choice that
fits its workload (microarchitecture research with bursty activity).
For a fully-active accelerator simulator, non-blocking advance is
typically the better default — but gem5's stats and configuration
infrastructure are worth studying.
