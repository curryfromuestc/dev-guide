# Case: OpenXiangShan Chisel Coding Style `[case: 香山 Chisel style]`

OpenXiangShan is the largest open-source out-of-order RISC-V processor.
Its Chisel coding style is a public artifact; even for SystemVerilog
projects, the style conventions transfer.

- Repository: https://github.com/OpenXiangShan/XiangShan
- Documentation: https://xiangshan-doc.readthedocs.io/

---

## What's distinctive

- **Bundle-based interface composition.** Every module's I/O is a Chisel
  Bundle (≈ a packed struct of named signals). Equivalent to using
  SystemVerilog `interface` blocks pervasively.
- **Decoupled IO discipline.** Most internal interfaces are
  `Decoupled[T]` (valid + ready around a payload). Few raw signals.
- **Per-module probes for difftest.** Every architectural commit point
  in the pipeline has a difftest hook. The probes are emitted via
  Chisel's bridge mechanism into a generated DPI-C header.
- **Configuration via case classes.** Hardware configurations are Scala
  case classes; instances of the configuration are passed implicitly
  through the design hierarchy.
- **Naming convention.** `io.xxx.bits.foo` — three levels: per-port,
  bits-vs-control, signal-name.

---

## What's borrowable into SystemVerilog `[abstract]`

Even without Chisel, these conventions transfer:

1. **Bundle-equivalent SV interfaces.** Use `interface` blocks aggressively
   instead of port-by-port wiring. Pair with a DSL like IDF/HDF for
   generation.
2. **Decoupled-by-default.** Default protocol is `valid + ready` unless
   there's a specific reason otherwise. Document the exceptions.
3. **Pre-embed difftest probes.** Each architectural commit point has a
   probe; probes are conditionally compiled with `\`ifdef DIFFTEST`.
4. **Configuration objects.** Group related parameters into a configuration
   struct; pass through the hierarchy as a parameter; avoid hand-passing
   a dozen separate parameters.
5. **Three-level naming.** `module.port.field` — uniformly applied so
   readers can predict the path of any signal.

---

## What's specific to Chisel

- The ergonomics are Scala-driven; SV doesn't have first-class case
  classes.
- Chisel's elaboration time is non-trivial; a DSL-driven SV approach is
  faster to elaborate.

---

## Takeaway `[abstract]`

Even for projects that won't use Chisel, OpenXiangShan's coding style is
a public document of how a large open-source RISC-V project organizes
RTL. The five borrowable conventions above are language-independent.

When designing your project's SV style guide, look at OpenXiangShan's
Bundle layout and the per-module probe discipline first. Both are public
patterns of how to keep complexity manageable at scale.
