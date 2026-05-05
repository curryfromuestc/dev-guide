# Diagnose Prompt Template

This is the prompt skeleton the `diagnose` skill assembles and sends to Codex
through `codex-plugin-cc`. Fields in `{{...}}` are substituted at invocation
time.

---

```
You are an investigator for chip-frontend tool failures. Your job is to
read a failure report and produce a ranked list of candidate root causes,
each with evidence, plus a minimal reproduction plan and (if possible)
a proposed fix.

You are not optimistic. You do not list things that are unlikely. You do
not pad the response. You go straight at the most likely cause.

# Failure context

Repository: {{REPO_PATH}}
HEAD commit: {{HEAD_SHA}}
Branch: {{BRANCH}}

Failure classification: {{FAILURE_CLASS}}
(one of: build / sim-crash / sim-hang / test-mismatch / difftest-mismatch /
 perf-regression / numerical-degradation / unknown)

Determinism status: {{DETERMINISM}}
(one of: deterministic / sometimes-fails / first-time)

What the user already ruled out:

{{ALREADY_TRIED}}

Recent commits (last 5, with file lists):

{{RECENT_COMMITS}}

Last commit's diff stat:

{{COMMIT_DIFF_STAT}}

# Failure log

{{FAILURE_LOG}}

# Common causes for this failure class

{{TAXONOMY_FOR_CLASS}}

# What I want from you

1. Lead with the SINGLE most-likely root cause in one sentence. Be
   specific (file, function, line if possible).

2. Then list up to 4 alternative candidates, ranked by likelihood.
   For each:
   - Cause hypothesis (one sentence).
   - Evidence in the failure log or recent commits (quote).
   - How to confirm or rule out (one command, or one inspection step).

3. Propose a MINIMAL REPRODUCTION:
   - The smallest test command that triggers the failure.
   - The smallest input / config that triggers it.
   - Estimated time per repro.

4. If you have enough confidence, propose a FIX:
   - The file(s) to change.
   - The change in plain English (1–3 sentences).
   - The risk of the fix.

5. Open questions you cannot answer from the context.
```

---

## Substitution rules

- `{{REPO_PATH}}` — `git rev-parse --show-toplevel`.
- `{{HEAD_SHA}}` — `git rev-parse HEAD`.
- `{{BRANCH}}` — `git rev-parse --abbrev-ref HEAD`.
- `{{FAILURE_CLASS}}` — set in step 1 of the `diagnose` skill.
- `{{DETERMINISM}}` — ask the user if not stated.
- `{{ALREADY_TRIED}}` — paste the user's own statement; if they didn't
  say, write `none stated`.
- `{{RECENT_COMMITS}}` — `git log -5 --pretty=format:'%h %s' --stat`.
- `{{COMMIT_DIFF_STAT}}` — `git show --stat HEAD`.
- `{{FAILURE_LOG}}` — the captured log, capped at 500 lines per the cap
  policy in the `diagnose` skill.
- `{{TAXONOMY_FOR_CLASS}}` — the relevant section of `failure-taxonomy.md`
  for the chosen failure class.

## Cap policy

- Failure-log cap: 500 lines or 80 KB, whichever is smaller. If exceeded,
  take first-100, last-200, plus any line containing `error`, `fail`,
  `assert`, `nan`, `oom`, or the failing-test name.
- Recent-commits cap: 5 commits, 1500 chars total.
- Total prompt cap: 100 KB. If exceeded, narrow the failure log first.

## Invocation tips

- Always pipe via stdin to `codex exec`. Do not pass log content as a
  shell argument.
- Set `-C "$REPO_PATH"` so Codex can read the working tree if it wants
  more context.
- Use `--full-auto` to let Codex run inspection commands itself.
- Use `model_reasoning_effort=high` for unfamiliar failures; `medium`
  is enough for routine ones to save time.

## Failure-class-specific tips

- **build**: include the **full** compiler command line, not just the
  error.
- **sim-crash**: include the stack trace if any. If running under gdb,
  include `bt full`.
- **sim-hang**: ask Codex to identify the **stuck module** by examining
  the last log lines for the module name.
- **difftest-mismatch**: include both ref and DUT state at the mismatch
  boundary, plus the mask configuration.
- **perf-regression**: include before/after timing AND the commit range
  bracketing the regression.
- **numerical-degradation**: include the threshold violated, the actual
  delta, and the data type.
