# chipdev-method

Methodology library for chip frontend design — performance model, behavior
model, RTL, and behavior↔RTL difftest.

This is the plugin's own README. The repository-level README lives one
directory up:

- [Repository README (English)](../../README.md)
- [Repository README (中文)](../../README.zh.md)

For installation, the agent-facing routing table, and the skill index,
see those documents.

## Skill catalog

Eight explicit-command-triggered skills, each invoked via
`/chipdev-method:<name>`:

| Skill | Use it when |
|---|---|
| `choose-artifact` | Deciding whether to build performance model, behavior model, or RTL. |
| `define-contracts` | Designing interface DSL, state contracts, observability hooks, alignment points. |
| `build-perf-model` | Implementing a cycle-accurate simulator. |
| `build-behavior-model` | Building a functional reference model for difftest. |
| `build-rtl` | RTL frontend design discipline. |
| `align-and-difftest` | Setting up behavior↔RTL difftest. |
| `audit` | Routes a methodology compliance review to Codex. |
| `diagnose` | Routes a build/sim/test/difftest failure to Codex for root-cause investigation. |

The `INDEX.md` file in this directory is the agent-facing routing table.
