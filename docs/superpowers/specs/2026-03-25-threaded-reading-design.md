# Multi-Threaded Maestro File Reading

**Date:** 2026-03-25
**Branch:** `perf/threaded-reading`
**Status:** Design

## Problem

Reading a Maestro file with 1500 proteins (10k+ atoms each) takes 5+ minutes. The bottleneck is the per-molecule conversion and perception pipeline, which runs sequentially despite each molecule being independent.

## Two Changes

### 1. Default Perception Change

Maestro files contain explicit bonds and bond orders. Running `OEDetermineConnectivity` and `OEPerceiveBondOrders` on top of that is redundant and expensive (especially connectivity detection on large 3D structures).

**Current default:** `PERCEPTION_ALL` (all five perception steps)

**New default:** `PERCEPTION_DEFAULT = PERCEPTION_RINGS | PERCEPTION_IMPLICIT_HYDROGENS | PERCEPTION_FORMAL_CHARGES`

Add `PERCEPTION_DEFAULT` to the `OEMaestroPerception` enum. Change `OEMaestroReaderConfig` to use it. Users can still pass `PERCEPTION_ALL` explicitly.

### 2. Producer-Consumer Threading

When `num_threads > 1`, parallelize the conversion+perception pipeline using a producer-consumer architecture.

## Architecture

### Config Extension

```cpp
struct OEMaestroReaderConfig {
    OEMaestroTag tags = TAG_ALL;
    OEMaestroPerception perception = PERCEPTION_DEFAULT;
    unsigned int num_threads = 1;
};
```

### Fast Path (num_threads = 1)

Identical to current implementation. No threads, no queues, no mutexes. The `if (num_threads_ > 1)` check in `Read()` is the only addition to the hot path.

### Threaded Path (num_threads > 1)

```
Main thread         Producer thread        Worker pool (N-1 threads)
-----------         ---------------        -------------------------
                    maeparser::Reader
                    → MaestroMol + seq#
                    → input_queue_.Push()
                                           input_queue_.Pop()
                                           MolConverter::Convert()
                                           RunPerception()
                                           → output_queue_.Push(seq#, OEMol)
Read() called
→ output_queue_.Pop()
→ reorder by seq#
→ return OEMol
```

**Producer thread:** Runs `MaestroReader::Read()` in a loop. Each `MaestroMol` is tagged with a monotonically increasing sequence number and pushed into the bounded input queue. On EOF, closes the input queue.

**Worker pool (N-1 threads):** Each worker has its own `MolConverter` instance (stateless after construction — only holds `tags_` and `perception_` config). Workers pull `(seq_num, MaestroMol)` from the input queue, run `Convert()` + perception on a local `OEMol`, and push `(seq_num, OEMol)` to the output queue. Workers exit when the input queue is closed and empty.

**Main thread (Read() caller):** Pulls from the output queue into a reorder buffer (`std::map<uint64_t, OEMol>`). If the next expected sequence number is present, returns it immediately. Otherwise blocks on the output queue until it arrives.

### Thread Count Semantics

- `num_threads = 0`: Treated as 1 (sequential).
- `num_threads = 1`: Sequential (default, zero overhead).
- `num_threads = N > 1`: 1 producer + (N-1) workers = N threads total.

Note: `num_threads = 2` gives pipeline parallelism (parsing overlaps with conversion) but not worker parallelism. Meaningful speedup for CPU-bound conversion requires `num_threads >= 3`.

### Conformer Grouping Interaction

Conformer grouping (via `SetConfTest`) requires comparing consecutive molecules in file order. This is fundamentally incompatible with parallel conversion where molecules complete out of order.

**Rule:** When `num_threads > 1` and a non-default conf test is set (i.e., `conf_test->HasCompareMols()` is true), conformer grouping runs on the main thread *after* reordering. The main thread pulls reordered molecules from the output queue and applies the same lookahead logic that exists today. This works because the reorder buffer already guarantees sequential delivery.

The `Read(OEMolBase&)` path (SWIG/Python) does not support conformer grouping regardless of threading — this is unchanged from current behavior. Python-side conformer grouping in `__init__.py` continues to work since it calls `Read()` sequentially.

### BoundedQueue<T>

New header-only template: `include/oemaestro/BoundedQueue.h`

```cpp
template <typename T>
class BoundedQueue {
public:
    explicit BoundedQueue(size_t capacity);

    bool Push(T item);              // blocks if full; returns false if closed
    std::optional<T> Pop();         // blocks if empty; returns nullopt when closed+empty
    void Close();                   // signal no more items; unblocks all waiters
    bool IsClosed() const;

private:
    std::deque<T> queue_;
    size_t capacity_;
    bool closed_ = false;
    mutable std::mutex mutex_;
    std::condition_variable not_full_;
    std::condition_variable not_empty_;
};
```

- `Push()` returns `false` if the queue has been closed (caller should stop producing).
- `Pop()` returns `std::nullopt` when the queue is closed and empty.
- `Close()` unblocks all threads waiting in `Push()` or `Pop()`.
- Default capacity: `2 * num_threads` for both input and output queues. Provides natural backpressure — producer blocks when workers are saturated, preventing unbounded memory growth.

## Thread Lifecycle

- **Construction:** When `num_threads > 1`, the `OEMaestroReader` constructor spawns the producer thread and worker pool immediately.
- **Destruction:** Destructor closes *both* input and output queues (unblocking all threads), then joins all threads. Safe even if `Read()` hasn't been called or the file hasn't been fully consumed.
- **Early exit:** If the reader is destroyed before EOF, closing the output queue unblocks workers stuck on `Push()`, and closing the input queue stops the producer. All threads detect the closed state and exit cleanly. All threads join in the destructor.

### Exception Propagation

Worker threads catch all exceptions from `MolConverter::Convert()` and perception. A failed conversion pushes an error item into the output queue:

```cpp
using OutputItem = std::pair<uint64_t, std::variant<OEChem::OEMol, std::exception_ptr>>;
```

When the main thread's `Read()` pulls an error item from the reorder buffer, it rethrows the stored exception. This preserves the exception type and message from the worker thread.

**Producer exceptions:** If `MaestroReader::Read()` throws during parsing, the producer catches the exception, pushes an error `OutputItem` with `std::current_exception()` into the output queue, closes the input queue, and exits. The main thread sees the error on the next `Read()` call.

### Movability

`MaestroMol` contains `std::string`, `std::vector<MaestroAtom>`, and `std::map<std::string, std::string>` — all implicitly movable. No user-declared destructor or copy constructor suppresses move generation. `OEChem::OEMol` supports copy and move. Both types are safe for `BoundedQueue<std::pair<uint64_t, T>>` usage.

### Reorder Buffer Bounds

The reorder buffer (`std::map<uint64_t, OEMol>`) is implicitly bounded by the output queue capacity. Since the output queue holds at most `2 * num_threads` items and workers block on `Push()` when it is full, the reorder buffer can accumulate at most `2 * num_threads` molecules beyond what has been returned to the caller. No explicit size limit is needed.

## MolConverter Thread Safety

`MolConverter` members (`tags_`, `perception_`) are set at construction and read-only during `Convert()`. The tag name cache is a lambda-local `unordered_map` created per `ApplyDataTags()` call. Each worker constructs its own `MolConverter` instance. No shared mutable state — no synchronization needed.

OpenEye perception functions (`OEFindRingAtomsAndBonds`, `OEAssignImplicitHydrogens`, `OEAssignFormalCharges`) operate on independent `OEMolBase` objects with no global state.

### Mutation After Construction

`SetPerception()` and `SetTagFormat()` on `OEMaestroReader` throw `std::logic_error` if called when `num_threads > 1` and threads are running. These methods modify the converter's config, which cannot safely propagate to worker-local converters mid-flight. Users must set all config before construction (via `OEMaestroReaderConfig`) when using threaded mode.

## OEMaestroReader::Impl Changes

```cpp
struct OEMaestroReader::Impl {
    // Existing members (unchanged)
    std::unique_ptr<MaestroReader> reader;
    MolConverter converter;
    std::unique_ptr<OEChem::OEConfTestBase> conf_test;
    OEChem::OEMol pending_mol;
    bool has_pending = false;
    MaestroMol maestro_buf;

    // New members (only allocated when num_threads > 1)
    unsigned int num_threads_ = 1;

    // Threading infrastructure
    using InputItem = std::pair<uint64_t, MaestroMol>;
    using OutputItem = std::pair<uint64_t, std::variant<OEChem::OEMol, std::exception_ptr>>;

    std::unique_ptr<BoundedQueue<InputItem>> input_queue_;
    std::unique_ptr<BoundedQueue<OutputItem>> output_queue_;
    std::thread producer_;
    std::vector<std::thread> workers_;

    // Reorder buffer
    std::map<uint64_t, OEChem::OEMol> reorder_buf_;
    uint64_t next_seq_ = 0;
};
```

## OEMaestroDesignUnitReader

Deferred to a follow-up. The DesignUnit reader has additional complexity:

- Workers need copies of the ligand/solvent/cofactor predicates (via `CreateCopy()`).
- `OEDesignUnit` movability needs verification.
- `SetLigandPredicate()` etc. have the same mutation-while-running concern.

The `BoundedQueue` and threading pattern from `OEMaestroReader` will be directly reusable. The DesignUnit reader will be threaded in a separate PR once the molecule reader is validated.

## SWIG / Python

- `OEMaestroReaderConfig.num_threads` is a plain `unsigned int` — no SWIG interface changes needed beyond re-running SWIG.
- `PERCEPTION_DEFAULT` must be added to the enum redeclaration in `oemaestro.i`.
- `GetConfig()` must return the `num_threads` field in addition to `tags` and `perception`.
- Python `OEMaestroReader.__init__` passes config through to C++ — no Python changes needed.
- GIL release: Add `%threadallow OEMaestroReader::Read` directive in the SWIG `.i` file so the GIL is released during `Read()` in threaded mode. SWIG's `%threadallow` generates `Py_BEGIN_ALLOW_THREADS` / `Py_END_ALLOW_THREADS` blocks that correctly re-acquire the GIL before entering the `%exception` catch block, so no special handling is needed.

## Files Changed

| File | Change |
|------|--------|
| `include/oemaestro/Enums.h` | Add `PERCEPTION_DEFAULT`; update `OEMaestroReaderConfig` default + `num_threads` |
| `include/oemaestro/BoundedQueue.h` | New header-only bounded blocking queue |
| `src/OEMaestroReader.cpp` | Producer-consumer threading in Impl; exception propagation; mutation guards |
| `swig/oemaestro.i` | `PERCEPTION_DEFAULT` in enum; `%threadallow` for Read methods |
| `tests/cpp/test_bounded_queue.cpp` | Unit tests for queue |
| `tests/cpp/test_threaded_reader.cpp` | Correctness, ordering, early-exit, edge case tests |

## Testing Strategy

1. **BoundedQueue unit tests:** Push/pop, blocking behavior, close semantics, multi-threaded stress test.
2. **Correctness test:** Read a multi-CT file with `num_threads=1` and `num_threads=4`. Assert identical molecules in identical order (atom count, title, coordinates, SD data).
3. **Regression test:** Verify `num_threads=1` produces identical results to current implementation (no overhead).
4. **Python test:** Verify `OEMaestroReaderConfig(num_threads=4)` works through SWIG.
5. **Early-exit test:** Destroy reader after reading only a few molecules — verify clean shutdown (no hangs, no crashes).
6. **Edge case test:** Read a file with fewer CTs than threads (e.g., 3 CTs with `num_threads=8`) — workers should exit cleanly.
7. **Exception test:** Verify that a conversion error in a worker thread propagates correctly to the `Read()` caller.
