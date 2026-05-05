# Pipeline Primitives — Long Form

Three primitives cover almost every flop-pipeline / FIFO / ring-buffer
modeling need in a cycle-accurate simulator. Implementing them once means
modules don't reinvent them.

This document gives:

- The semantic contract of each primitive.
- A reference C++ API.
- When to use each.
- Common implementation pitfalls.

---

## DelayQueue<T> — fixed-latency pipeline `[abstract]`

### Semantic

Models a fixed-latency flop chain. Insert with a delay; advance time by
N cycles; entries that have aged past their delay are released to a
callback.

### API

```cpp
template <class T>
class DelayQueue {
public:
    // Insert data with the given delay (cycles from now).
    void insert(int delay, T data);

    // Advance time by `cycles`; for each entry whose delay reached zero,
    // call `func(entry)` and remove the entry.
    void advance(int cycles, std::function<void(T&)> func);

    // Iterate entries without consuming them.
    void iterate(std::function<void(T&)> func);

    // Clear all pending entries.
    void clear();

    // Number of pending entries.
    size_t size() const;
};
```

### Internal representation — differential delay encoding

Rather than `(absolute_time, data)` tuples, store
`(delay_relative_to_previous, data)` tuples:

```
[ (3, A), (0, B), (2, C) ]    // A in 3 cycles, B same as A, C 2 after B
```

Advancing by 1 cycle decrements only the head's delay (which is O(1)),
not every entry's delay. This makes `advance(1, ...)` O(1) per cycle
regardless of queue depth.

### When to use

- Fixed-latency arithmetic units (multipliers, dividers).
- Fixed-latency NoC hops.
- Configurable retry timers.
- Any "process this in N cycles" pattern.

### Implementation pitfalls

- **`advance(N, ...)` for N > 1**: the first iteration may release multiple
  entries whose cumulative delay is ≤ N. Don't assume one release per cycle.
- **Concurrent inserts during advance**: don't allow `insert()` from inside
  the callback. If needed, queue the inserts and apply after `advance`
  returns.

---

## StagingFifo<T> — bounded FIFO with backpressure `[abstract]`

### Semantic

A FIFO with a fixed depth. Producer-side `stage_transaction()` returns
`false` when full, signaling the upstream module to stall. Consumer-side
`nb_read()` returns `nullptr` when empty.

### API

```cpp
template <class T>
class StagingFifo {
public:
    explicit StagingFifo(size_t depth);

    // Producer side: try to insert. Returns false if full.
    bool stage_transaction(T* trans);

    // Consumer side: try to read. Returns nullptr if empty.
    T* nb_read();

    // Look at head without consuming.
    T* peek();

    // Status.
    bool   is_full()    const;
    bool   is_empty()   const;
    size_t num_free()   const;
    size_t num_avail()  const;

    // Set a callback fired when nb_read() drains the FIFO from full to
    // not-full. Used to wake the upstream Conn's protocol logic.
    void set_callback(std::function<void()> cb);

    void clear();
};
```

### When to use

- Module input ports that need backpressure.
- Pipeline stages with bounded buffer.
- Anywhere `valid + ready` semantics meet the simulator.

### The reverse-protocol callback

The most subtle aspect. When the FIFO is full, `stage_transaction()` returns
false. The upstream Conn's protocol logic stalls. When the consumer drains
an entry via `nb_read()`, the FIFO transitions from full to not-full.
The callback wakes the upstream Conn.

```cpp
// In end_of_elaboration:
mInputFifo.set_callback(
    std::bind(&MyConn::input_request_ready, conn));
```

Without the callback, the upstream Conn never knows to retry — and the
sim hangs.

### Implementation pitfalls

- **Forgetting to set the callback**: silent hang under backpressure.
- **Callback fires too aggressively**: every `nb_read()` triggers a wake.
  Should only fire on the full→not-full transition.

---

## RingBuffer<T> — hardware ring buffer `[abstract]`

### Semantic

Models a circular hardware buffer. Supports two modes: FIFO (Push then
Pop), and random-access (Push then EntryRemove(index)). Tracks
`write_offset`, `read_offset`, `free_size` mirroring hardware pointers.

### API

```cpp
template <class T>
class RingBuffer {
public:
    RingBuffer(size_t total_size, size_t max_entries, std::string name);

    // Push an entry occupying `slots` slots in the buffer.
    bool Push(const T& entry, size_t slots);

    // FIFO operations.
    T*   Front();
    void Pop();

    // Random-access operations.
    size_t EntryNum() const;
    T*     EntryGet(size_t index);
    void   EntryRemove(size_t index);
    void   EntryRemove(const T& entry);  // by value match

    // Status.
    size_t FreeSize() const;
    size_t TotalSize() const;
    bool   IsEmpty()   const;
    bool   IsFull()    const;
};
```

### When to use

- Command rings (host-driver to device).
- Scoreboard queues.
- Reorder buffers.
- Any structure that mirrors a hardware ring with read/write offsets.

### Two modes — pick one per buffer

- **FIFO mode**: only `Push` and `Pop`/`Front`. Entries always leave in
  insertion order. Simplest to model.
- **Random-access mode**: `Push` adds entries at the write offset, but
  `EntryRemove(index)` lets out-of-order completion. The internal
  `free_size` accounting must handle non-contiguous holes.

Mixing the two modes in one buffer is a recipe for bugs. Pick at
construction.

### Implementation pitfalls

- **Slot accounting under random removal**: when entry N is removed,
  the slot is free, but the read offset doesn't advance until earlier
  entries are also removed. Track free_size separately.
- **Wrap-around bookkeeping**: read_offset and write_offset modulo
  total_size. Underflow on subtraction is a common bug.
- **Multi-slot entries**: a single push that occupies 4 slots means
  free_size decreases by 4 but EntryNum() increases by 1. Be explicit
  about which counter is which.

---

## Selection guide `[abstract]`

| Use case | Primitive |
|---|---|
| Input port with backpressure | StagingFifo |
| Input port without backpressure | direct `proc_*` callback |
| Fixed-latency pipeline (e.g., 5-cycle ALU) | DelayQueue |
| Variable-latency queue (e.g., bank conflicts) | StagingFifo + DelayQueue inside |
| Hardware ring buffer (commands, ROB) | RingBuffer |
| Out-of-order completion buffer | RingBuffer in random-access mode |
| Cross-module send (with handshake) | `conn->send_*()` (generated) |

---

## Composing primitives `[abstract]`

Real modules often compose all three:

```cpp
class FrontendImpl : public FrontendBase {
public:
    FrontendImpl()
        : mInputFifo(/*depth=*/4),       // input backpressure
          mIssuePipe(),                   // 3-cycle issue latency
          mInflightRing(0x1000, 64, "inflight") {}  // outstanding requests

    void end_of_elaboration() override {
        mInputFifo.set_callback(
            std::bind(&FrontendConn::input_request_ready, conn));
        FrontendBase::end_of_elaboration();
    }

    bool proc_input_request(InputReq_TData* trans, int delay) override {
        return mInputFifo.stage_transaction(trans);
    }

    void advance(int cycles) override {
        // Drain pipe outputs into the inflight ring.
        mIssuePipe.advance(1, [this](IssuedReq& r) {
            mInflightRing.Push(r, /*slots=*/1);
        });
        // Bring fresh inputs through to the pipe.
        if (auto* req = mInputFifo.nb_read()) {
            mIssuePipe.insert(/*delay=*/3, issue(req));
        }
        // Drain inflight ring on completion responses.
        // ...
    }

    bool idle() override {
        m_is_idle = mInputFifo.is_empty()
                 && mIssuePipe.size() == 0
                 && mInflightRing.IsEmpty();
        return ModuleBase::idle();
    }
};
```

This pattern — input FIFO + delay pipeline + inflight ring — covers the
majority of pipeline-style modules.
