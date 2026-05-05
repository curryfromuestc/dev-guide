# DSL Survey — Public Chip Design DSLs

A survey of public DSLs for chip design, with focus on what each one
optimizes and where it pays. Use this when picking a DSL strategy in
`define-contracts`.

---

## Chisel `[case: Chisel]`

- Origin: UC Berkeley, now widely used (RocketChip, BOOM, OpenXiangShan).
- Embedded in Scala. Generates SystemVerilog.
- Strengths: parameterization, type safety, large library of utilities.
- Weaknesses: simulator-only IR (FIRRTL); generates RTL but not a SystemC
  simulator from the same source. Steep ramp.
- Repo: https://github.com/chipsalliance/chisel

Takeaway: powerful for RTL generation; doesn't directly emit a SystemC
simulator. Pair with a separate sim ref if you need both.

## SpinalHDL `[case: SpinalHDL]`

- Origin: SpinalHDL community (France).
- Embedded in Scala. Generates SystemVerilog and VHDL.
- Strengths: more pragmatic than Chisel for some patterns; explicit
  simulation support via SpinalSim.
- Weaknesses: smaller community than Chisel; same single-target limitation.
- Repo: https://github.com/SpinalHDL/SpinalHDL

## Bluespec `[case: Bluespec / BSV]`

- Origin: Arvind et al., MIT.
- High-level: rule-based atomic transactions; the compiler schedules.
- Strengths: very high-level, formal-friendly.
- Weaknesses: niche; commercial tool until recently; harder talent pool.
- Repo: https://github.com/B-Lang-org/bsc

## Magma `[case: Magma]`

- Origin: Stanford / DARPA.
- Embedded in Python. Generates SystemVerilog and CoreIR.
- Strengths: Python ecosystem; integrates with verification frameworks.
- Weaknesses: less mature than Chisel; Python performance for elaboration.
- Repo: https://github.com/phanrahan/magma

## Custom IDF/HDF + M4 + FLEX/BISON `[industry-pattern]`

The pattern documented in `define-contracts`:

- A bespoke interface DSL (IDF) with SystemVerilog-flavored syntax.
- A bespoke hierarchy DSL (HDF) with module/port semantics.
- A global-constants DSL (GDF) in Python or YAML.
- M4 macro expansion for parameterized instances.
- FLEX/BISON parser generating C++ for the simulator and SV for RTL.

Strengths:

- Language-agnostic at the build level (no Scala/Python dependency in
  the runtime build).
- Same source emits SystemC simulator C++, SystemVerilog RTL, and DPI-C
  difftest probes.
- Simple to extend by adding annotations / output back-ends.

Weaknesses:

- Requires building the parser yourself.
- Less ecosystem (no Chisel-like utility library).

Recommended for projects that need **both** a SystemC simulator and
SystemVerilog RTL from a single source.

---

## Selection guidance `[abstract]`

| Project profile | Recommended DSL |
|---|---|
| RTL only, performance not critical | Chisel or SpinalHDL |
| RTL + SystemC sim, single source important | Custom IDF/HDF |
| Research / one-off | Magma or hand-written SV |
| ASIC team with strong Scala skills | Chisel |
| ASIC team without Scala expertise | Custom IDF/HDF |

The most important question is whether **a single source must emit both
sim and RTL**. If yes, the embedded-language DSLs (Chisel, SpinalHDL,
Magma) usually mean two-step generation (DSL → RTL, separate sim model).
The custom-DSL approach generates both in one pass.
