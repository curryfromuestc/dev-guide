# chipdev-method — Agent-Facing Routing Index

This file is the routing table for the `chipdev-method` plugin. When a user
expresses a task signal that matches a row below, route them to the indicated
skill via `/chipdev-method:<skill-name>`. All skills are explicit-trigger only;
do not autoload them on keyword.

## Routing table

| User signal | Route to |
|---|---|
| starting a new chip / new module / "怎么选模型" / "should I write cmodel or RTL first" | `choose-artifact` |
| designing an interface / DSL / state contract / probe / "how should I define the protocol" | `define-contracts` |
| cycle-accurate simulator / "性能模拟器怎么写" / pipeline timing model / idle detection | `build-perf-model` |
| reference model / functional simulator / "行为模型边界" / pre-embed difftest hooks | `build-behavior-model` |
| writing SystemVerilog / "RTL 怎么分层" / synthesizability / lint clean | `build-rtl` |
| difftest setup / "行为模型对不上 RTL" / commit-driven sampling / probe design | `align-and-difftest` |
| methodology compliance review of a diff / "审一下我这版改动" | `audit` |
| build / sim / test / difftest failure / "为什么挂了" / NaN / OOM | `diagnose` |

## Cross-references between skills

```
choose-artifact ──┬──> define-contracts (after picking artifact, define its contracts)
                  ├──> build-perf-model
                  ├──> build-behavior-model
                  └──> build-rtl

define-contracts ─┬──> build-perf-model      (contracts feed the perf model)
                  ├──> build-behavior-model  (contracts feed the behavior model)
                  ├──> build-rtl             (contracts feed the RTL)
                  └──> align-and-difftest    (contracts include alignment points)

build-behavior-model ──> align-and-difftest   (behavior model is the ref for difftest)
build-rtl ───────────-> align-and-difftest    (RTL is the DUT in difftest)

audit / diagnose ── orthogonal: invoked at any time on a diff or a failure.
```

## Provenance taxonomy used inside skills

- `[abstract]` — cross-implementation methodology judgment
- `[case: <project>]` — sourced from a named open-source project
- `[industry-pattern]` — pattern attested across multiple public sources
- `[inferred]` — reasoned extrapolation, not yet validated
- `[TBD]` — placeholder for future contribution

When writing or revising any skill, use these labels at section granularity.
