# Interface Protocol Patterns

Concrete protocol patterns used across performance models, behavior
models, and RTL. Each pattern is annotation-tagged and generator-friendly.

---

## Three primary protocols

### 1. valid-only `[abstract]`

Sender drives `valid`; receiver always accepts. No backpressure.

```text
sender ──[data, valid]──→ receiver
                          (always accepts)
```

When to use:

- Broadcast / multicast outputs.
- Outputs to bounded-rate consumers (the consumer rate is not the
  bottleneck).
- Intra-cycle decode paths.

When **not** to use:

- Any path where the receiver's queue can fill up.
- Cross-clock-domain paths (use `valid + ready` with handshake-CDC).

DSL annotation: `(* prot_valid = 1 *)`.

### 2. valid + ready `[abstract]`

Full handshake. Sender asserts `valid`; receiver asserts `ready` when
it can accept. Transaction completes when both are high in the same cycle.

```text
sender ──[data, valid]──→ receiver
sender ←──[ready]──────── receiver
```

Rules to enforce (assert via SVA in RTL, via assertion in sim):

- Once `valid` is asserted, sender must hold it until `ready` is observed.
- `ready` may be combinational on `valid`, or registered.
- `data` may change only when `valid` is low.

When to use:

- Any path with a bounded receiver queue.
- Backpressure-sensitive pipelines.
- Cross-module transactions where flow control is required.

DSL annotation: `(* prot_validRdy = 1 *)`.

### 3. no-handshake `[abstract]`

Pure data. No control signals. Combinational only.

```text
sender ──[data]──→ receiver
```

When to use:

- Combinational decode paths within a single module.
- "Always present" signals like processor mode, clock dividers, status.

When **not** to use:

- Any pipelined path.
- Anything that crosses module boundaries (cross-module always implies
  some flow control even if it's just "wait for stable").

DSL annotation: `(* prot_no = 1 *)`.

---

## Variant patterns

### valid + ready with bypass

Variant of valid+ready where the receiver can pass the data combinationally
to its own output:

```text
upstream ──→ this module ──→ downstream
            (bypass when no internal stall)
```

Used for low-latency forwarding (e.g., a buffer with bypass).

### Handshake with retry

When the receiver may transiently reject:

- Sender asserts `valid`.
- Receiver asserts `ready` if accepting; *negative-ready* if rejecting.
- Sender retries on next cycle.

This is more expensive than `valid + ready` and is used when the receiver
truly has a transient busy state (e.g., bank conflict). Avoid unless
necessary.

### Credit-based

Receiver issues credits to sender; sender consumes a credit per
transaction; receiver returns credits on completion.

```text
sender ──[data]──→ receiver
sender ←─[credit_return]── receiver
```

Used for cross-clock-domain or long-latency paths where round-trip
handshake would be too slow. More complex; reserve for specific cases.

---

## Cross-language packing

### C++ representation

Each interface generates a `*_TData` struct:

```cpp
struct Cmd_Packet_IF_TData {
    uint8_t   tag;
    uint8_t   opcode;
    uint64_t  payload;
    bool      valid;
    bool      ready;     // present if prot_validRdy
};
```

Packed for memcpy-able transport through the mempool.

### SystemVerilog representation

Each interface generates an SV `interface`:

```systemverilog
interface Cmd_Packet_IF;
  logic [7:0]  tag;
  logic [3:0]  opcode;
  logic [63:0] payload;
  logic        valid;
  logic        ready;
endinterface
```

The protocol annotation has already been "lowered" at this point — the
control signals are concrete.

### DPI-C representation

For probes, each interface generates a DPI-C function:

```c
extern void diff_observe_Cmd_Packet_IF(
    uint8_t tag, uint8_t opcode, uint64_t payload);
```

Called by the RTL probe block at the appropriate sampling moment.

---

## Bit-width discipline

Every field has an explicit width in the IDF:

```text
logic [7:0]  tag;
logic [3:0]  opcode;
logic [63:0] payload;
```

Why explicit:

- The generator can compute total wire counts.
- No silent zero-extension or truncation.
- Protocol changes (e.g., widening `tag` to 12 bits) propagate
  consistently.

Avoid:

- `logic` without a width (single bit, but easy to misread).
- `[31:0]` as "the default int width" — say `[31:0]` because it's 32 bits,
  not because it's "natural".
- Width parameters baked into the IDF unless the generator handles them.
  Prefer GDF constants for parameterized widths.

---

## Field attributes

### `(* diff_skip = 1 *)`

Skip this field in difftest comparison. Use for non-architectural counters
(sequence numbers that may differ between ref and DUT but don't affect
correctness).

### `(* ack = 1 *)`

Reverse-direction signal (downstream → upstream within the same interface
struct). Used for completion or out-of-band acknowledgments.

### `(* sel_<name> = <value> *)` (on enum-tagged unions)

Maps an enum value to a union branch. Codegen produces the pack/unpack
logic accordingly.

```text
typedef enum logic [3:0] {
  REQ_LOAD  = 0,
  REQ_STORE = 1,
  REQ_ATOMIC= 2
} req_kind_t;

(* prot_validRdy = 1 *)
interface MEM_REQ_IF;
   (* sel_payload_LOAD   = 0 *)
   (* sel_payload_STORE  = 1 *)
   (* sel_payload_ATOMIC = 2 *)
   req_kind_t kind;
   payload_u  payload;
endinterface
```

The generator emits the correct branch based on `kind`.

---

## Common protocol failure modes `[abstract]`

- **Mixing `valid` and `valid+ready` on the same struct.** Some fields
  expect handshake, some don't. The generator can't generate consistent
  control logic. Always pick one protocol per interface.
- **Backpressure asymmetry.** Sender treats it as `valid` (no `ready`
  observation), receiver treats it as `valid+ready` (asserts `ready`
  intermittently). Sender drops transactions silently. Always agree on
  protocol via DSL annotation.
- **`valid` drops without `ready`.** Receiver's state machine assumes
  the transaction was accepted, sender retries, receiver double-counts.
  Always assert "valid stable until ready" via SVA.
- **Combinational `ready` depending on `valid`.** Creates a combinational
  loop across modules. Always register `ready` once leaving a module.
- **Encoding the protocol in field names.** "We use `_v` for valid and
  `_r` for ready" — fragile, drifts, doesn't appear in the generator's
  understanding. Use DSL annotation.
