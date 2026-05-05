# Decision Matrix — Choosing Artifacts

A long-form decision aid for picking which artifact(s) to build, in what
order, at what fidelity. Use alongside the decision tree in the
`choose-artifact` skill.

---

## The two axes

Decisions can be projected onto two axes:

- **Fidelity demand.** What level of accuracy is required from the
  artifact? Functional / cycle-level / bit-and-cycle synthesizable.
- **Time-to-first-result.** How fast must the artifact produce useful
  output to unblock a downstream consumer (driver team, perf team,
  verification team, tape-out)?

These two axes pick the artifact:

```
                    fidelity →
                  functional   cycle-level   bit + synthesizable
time-to-first  ┌─────────────┬─────────────┬───────────────────┐
   weeks       │ behavior    │             │                   │
               │ model       │             │                   │
               ├─────────────┼─────────────┼───────────────────┤
   months      │             │ performance │                   │
               │             │ model       │                   │
               ├─────────────┼─────────────┼───────────────────┤
   quarters    │             │             │ RTL               │
               └─────────────┴─────────────┴───────────────────┘
```

Most projects need at least one cell on the diagonal and one off-diagonal
cell to support difftest.

---

## Scenario by scenario

### S1. New ISA, validating instruction semantics

**Build first**: behavior model.

**Why**: ISA semantics are functional; cycle-level detail is unnecessary
for the question. A functional model can be running tests in days, not
months. Use it as the difftest reference once RTL exists.

**Risk**: someone tries to use the behavior model for performance estimates.
Document explicitly that it's not a perf model.

### S2. New microarchitecture exploring pipeline depth

**Build first**: performance model, scoped to the subsystem in question.

**Why**: the question is "what cycle count for workload X with pipeline
depth Y". You need cycle-accurate, but you only need it for the
subsystem under exploration. A behavior model would not answer the
question.

**Risk**: scope creep — the perf model gets used for whole-chip
exploration when it was scoped for one subsystem. Resist.

### S3. RTL exists, building difftest

**Build first**: behavior model. The RTL is the DUT; you need the ref.

**Why**: the project already has the cycle-accurate side covered (the RTL).
What's missing is a fast, architectural-only ref. A performance model would
be slower than the RTL itself for difftest purposes.

**Risk**: trying to extract a behavior model from an existing performance
model. Almost always wrong — they have different state contracts. Build
fresh.

### S4. Greenfield: nothing exists, all three planned

**Build first**: contracts (DSL). Then thin slice.

**Why**: see invariants 1 and 2. With three artifacts ahead and no DSL,
drift is guaranteed. With a DSL, all three benefit.

**After contracts**: build a thin slice — one module, end-to-end, in **one**
artifact (typically performance model since it exercises the framework most).
Get the loop closing before adding more modules or more artifacts.

**Risk**: spending too long on the DSL before any artifact runs. Time-box
to two weeks of pure DSL work; force a thin slice end-to-end.

### S5. Solo engineer, side project, one artifact only

**Build**: behavior model.

**Why**: cheapest to build, runs fastest, useful for the most consumers.
A solo engineer cannot maintain a cycle-accurate simulator.

**Risk**: needing performance answers later. Document up-front that perf
is out of scope.

### S6. Tape-out signoff, final phase

**Build**: not new artifacts — verification environment around RTL +
existing reference. If a ref doesn't exist, this project is in trouble.

---

## Fidelity tiers within an artifact

A given artifact can run at multiple fidelity tiers. Project plan should
state the target tier per phase.

### Behavior model tiers

1. **Tier 0**: ISA functional, single-threaded, no exceptions.
2. **Tier 1**: + exceptions, traps.
3. **Tier 2**: + multi-core, sequentially consistent.
4. **Tier 3**: + memory ordering (weak / TSO).
5. **Tier 4**: + per-instruction ULP precision (FP).

### Performance model tiers

1. **Tier 0**: pipeline structure, no cache.
2. **Tier 1**: + cache hierarchy approximated.
3. **Tier 2**: + branch prediction.
4. **Tier 3**: + cycle-accurate alignment with RTL.

### RTL tiers

1. **Tier 0**: simulatable but not synthesizable.
2. **Tier 1**: synthesizable, lint clean.
3. **Tier 2**: + CDC clean, formal-friendly.
4. **Tier 3**: + timing closure at target frequency.

A typical project trajectory walks tiers in parallel across artifacts.

---

## Time and cost factors

For a multi-engineer team, rough cost ratios (no quantitative claims about
absolute calendar time, project-specific):

| Artifact | Build cost | Maintenance cost |
|---|---|---|
| Behavior model (Tier 1–2) | 1× | 0.5× |
| Performance model (Tier 2) | 4×–8× | 2×–4× |
| RTL (Tier 1) | 8×–16× | 4×–8× |
| RTL (Tier 3, signoff-ready) | 20×–40× | 8×–16× |

The ratios make a clear point: behavior model is cheap; RTL is expensive.
A project that has only RTL with no ref is paying full RTL cost without
the leverage of a fast functional check.

---

## Single-question shortcuts

If you have only seconds to recommend:

- "Where do I start?" → contracts, then behavior model.
- "What do I need for difftest?" → behavior model + DSL-driven probes.
- "Why is RTL bring-up taking forever?" → no behavior model. Build one.
- "Is my ref fast enough?" → if it's <10× DUT, yes; if 10–100× DUT,
  marginal; if >100×, you'll regret it.
- "Should I unify perf and ref into one model?" → no.
