# Failure Taxonomy

Common failure causes by classification. The `diagnose` skill quotes the
section that matches the user's failure class into the prompt for Codex.

---

## Build failure

Most common patterns:

- **Stale generated code.** A DSL file changed but the generator did not
  re-run. Usually fixed by `cmake --build build --target <gen-target>`
  or a clean rebuild. Surface as the first candidate when build was
  recently working and the diff touches `*.idf` / `*.hdf` / `*.gdf`.
- **Header schema drift.** A generated header changed (e.g., a new field
  in an interface struct) and a downstream module's `proc_*` callback
  signature is now stale. The error is usually a compile error in the
  module file.
- **Static / shared mode toggle.** Project supports both modes and a
  module's `CMakeLists.txt` was updated for one but not the other.
- **Compiler version drift.** A new compiler or stricter version-default
  has promoted a warning to an error. Verify by trying the older compiler.
- **Lint integration regression.** A lint tool integrated into the build
  has been updated and now catches a pre-existing issue.

## Simulation crash

- **Null `Conn` pointer.** A module was added or renamed but the factory
  generation didn't run. The Conn for that module is null when the
  scheduler tries to dispatch.
- **Memory pool double-free.** A transaction is freed by both producer
  and consumer because ownership was unclear. Look for the magic-value
  assertion in the mempool's deallocate.
- **Out-of-bounds queue.** A FIFO `pop()` was called when the FIFO was
  empty because the `idle()` check was not properly synchronized with
  the queue state.
- **Uninitialized state.** A new field added to a module's state struct
  was not initialized in the constructor; `reset()` clears it but the
  first cycle reads garbage.
- **Race in multi-threaded sim mode.** Even rare in deterministic mode;
  if `flags/multi_thread` is enabled, this becomes plausible.

## Simulation hang

- **Stale `idle() == false`.** A module reports busy because a flag was
  set but never cleared on the path that processed the work. Check every
  state-write path for the matching idle flag update.
- **`valid+ready` deadlock.** Both sides waiting on each other. Usually
  introduced when a module was changed to backpressure but downstream
  wasn't updated.
- **Idle threshold not configured.** Sim runs forever even when nothing
  is happening, because the idle-threshold detection never fires. Set a
  hard simulation-time cap as a backstop.
- **External wait.** Sim is waiting for an external input (driver, MMIO,
  socket) that never arrives. Common in test fixtures.

## Test mismatch (output diff)

- **Tolerance too tight.** Test added with bf16 absolute threshold of `1`
  bit, but the workload's accumulation can exceed that. Verify the
  threshold matches the data-type and operation.
- **Golden file regenerated against a wrong version.** Whoever regenerated
  golden ran against a stale RTL or sim version. Verify golden's source.
- **Subnormal handling.** Floating-point edge case. Check whether the
  failing values include subnormals or NaNs.
- **Endianness.** Output stream byte-order differs from golden. Most
  often hits when a new platform or new dump path is introduced.

## Difftest mismatch

Before invoking diagnose, the `align-and-difftest` skill's "Debugging a
mismatch" flow should be tried. If that didn't resolve, common causes:

- **Probe drift.** Ref and DUT have different views of the architectural
  state because the probe set was not regenerated from the DSL.
- **Async event timing.** Interrupt or external event was injected at
  different architectural moments on each side.
- **Memory model independence.** Ref has its own memory; DUT loaded a
  different value from MMIO / weak-region. Switch to DUT-feeds-ref.
- **Floating-point ULP.** Ref uses round-to-nearest-even; DUT uses
  round-to-zero (or vice versa) for some specific instruction.
- **CSR write timing.** A status CSR written at retire vs at fetch creates
  divergence on the next instruction's read.
- **Branch resolution timing.** Mispredict timing differs; ref always
  resolves at commit; DUT may speculate then commit.
- **Memory ordering.** Multi-core: weak-ordering allowed reordering not
  modeled by the ref. Architecture-specific.

## Performance regression

- **New `new`/`delete` in hot path.** Mempool was bypassed.
- **Per-cycle JSON config lookup.** Cached value was invalidated or
  caching was removed.
- **New module added without idle implementation.** It always returns
  `false`, scheduler never skips it.
- **Dump enabled by default.** A debug dump was left on for production
  runs.
- **Profile-driven optimization regressed.** Compiler optimization level
  changed or LTO disabled.
- **Multi-thread mode regression.** Lock contention or false sharing
  introduced.

## Numerical degradation

- **Threshold misconfigured.** Tolerance is tighter than the workload's
  accumulation tolerance.
- **Rounding mode bug.** Different rounding mode on different paths
  (e.g., FMA uses RNE, division uses RTZ).
- **Subnormal flush.** Hardware flushes subnormals to zero; ref doesn't,
  or vice versa.
- **Bit-width mismatch.** Intermediate value gets truncated differently
  on one side (e.g., 32-bit accumulator vs 24-bit on ref).
- **Operator fusion.** RTL fused multiply-add into FMA; ref did separate
  multiply then add — different rounding.

## Unknown

If the user couldn't classify the failure:

- Ask for the full error message verbatim.
- Ask for the command that triggered it.
- Ask whether this is the first time or a regression.
- Ask what they've tried.

If still unclear, route to Codex with classification `unknown` and the
broadest possible context. Codex's first pass should classify the failure;
the second pass narrows.
