# Threaded Maestro Reading Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add multi-threaded reading to OEMaestroReader via a producer-consumer pipeline, and change default perception to skip redundant steps.

**Architecture:** Single producer thread parses CT blocks into MaestroMol IR objects. N-1 worker threads convert+perceive in parallel. Bounded queues with backpressure. Reorder buffer on main thread. When num_threads=1, zero overhead — identical to current sequential path.

**Tech Stack:** C++17 `<thread>`, `<mutex>`, `<condition_variable>`, `<variant>`, `<optional>`. GoogleTest. SWIG 4.0+.

**Branch:** `perf/threaded-reading`

**Spec:** `docs/superpowers/specs/2026-03-25-threaded-reading-design.md`

---

### Task 1: Create Branch and Add PERCEPTION_DEFAULT

**Files:**
- Modify: `include/oemaestro/Enums.h`
- Modify: `swig/oemaestro.i`
- Modify: `tests/cpp/test_oemaestro_reader.cpp`

- [ ] **Step 1: Create branch**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git checkout -b perf/threaded-reading
```

- [ ] **Step 2: Write failing test for PERCEPTION_DEFAULT**

In `tests/cpp/test_oemaestro_reader.cpp`, add:

```cpp
TEST(OEMaestroReaderTest, DefaultPerceptionIsReduced) {
    // Default config should use PERCEPTION_DEFAULT (no connectivity or bond orders)
    OEMaestro::OEMaestroReaderConfig cfg;
    EXPECT_EQ(cfg.perception, OEMaestro::PERCEPTION_DEFAULT);
    EXPECT_TRUE(cfg.perception & OEMaestro::PERCEPTION_RINGS);
    EXPECT_TRUE(cfg.perception & OEMaestro::PERCEPTION_IMPLICIT_HYDROGENS);
    EXPECT_TRUE(cfg.perception & OEMaestro::PERCEPTION_FORMAL_CHARGES);
    EXPECT_FALSE(cfg.perception & OEMaestro::PERCEPTION_CONNECTIVITY);
    EXPECT_FALSE(cfg.perception & OEMaestro::PERCEPTION_BOND_ORDERS);
}
```

- [ ] **Step 3: Run test to verify it fails**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests 2>&1 | tail -5
```
Expected: Compile error — `PERCEPTION_DEFAULT` not defined.

- [ ] **Step 4: Add PERCEPTION_DEFAULT to Enums.h**

In `include/oemaestro/Enums.h`, after `PERCEPTION_ALL`, add:

```cpp
    PERCEPTION_DEFAULT            = PERCEPTION_RINGS | PERCEPTION_IMPLICIT_HYDROGENS
                                  | PERCEPTION_FORMAL_CHARGES
```

Change the default in `OEMaestroReaderConfig`:

```cpp
struct OEMaestroReaderConfig {
    OEMaestroTag tags = TAG_ALL;
    OEMaestroPerception perception = PERCEPTION_DEFAULT;
};
```

- [ ] **Step 5: Add PERCEPTION_DEFAULT to SWIG interface**

In `swig/oemaestro.i`, in the `OEMaestroPerception` enum redeclaration, add after `PERCEPTION_ALL`:

```cpp
    PERCEPTION_DEFAULT            = 0x1a
```

- [ ] **Step 6: Update existing test that checks default config**

The test `OEMaestroReaderTest.GetConfig` at line 64-72 of `test_oemaestro_reader.cpp` explicitly sets perception to `PERCEPTION_NONE`, so it should still pass. But verify the `MolConverter` default constructor test in `test_mol_converter.cpp` — if it checks `PERCEPTION_ALL` as the default for `MolConverter`, that's fine since `MolConverter`'s own default is independent of `OEMaestroReaderConfig`.

- [ ] **Step 7: Build and run tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests && ctest --output-on-failure
```
Expected: All tests pass including the new `DefaultPerceptionIsReduced`.

- [ ] **Step 8: Commit**

```bash
git add include/oemaestro/Enums.h swig/oemaestro.i tests/cpp/test_oemaestro_reader.cpp
git commit -m "feat: add PERCEPTION_DEFAULT, skip redundant connectivity/bond order detection"
```

---

### Task 2: Add num_threads to OEMaestroReaderConfig

**Files:**
- Modify: `include/oemaestro/Enums.h`
- Modify: `src/OEMaestroReader.cpp`
- Modify: `swig/oemaestro.i`
- Modify: `tests/cpp/test_oemaestro_reader.cpp`

- [ ] **Step 1: Write failing test for num_threads in config**

In `tests/cpp/test_oemaestro_reader.cpp`, add:

```cpp
TEST(OEMaestroReaderTest, ConfigNumThreadsDefault) {
    OEMaestro::OEMaestroReaderConfig cfg;
    EXPECT_EQ(cfg.num_threads, 1u);
}

TEST(OEMaestroReaderTest, ConfigNumThreadsZeroTreatedAsOne) {
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 0;
    OEMaestro::OEMaestroReader reader(std::string(TEST_DATA_DIR) + "/simple.mae", cfg);
    auto config = reader.GetConfig();
    EXPECT_EQ(config.num_threads, 1u);
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests 2>&1 | tail -5
```
Expected: Compile error — `num_threads` not a member of `OEMaestroReaderConfig`.

- [ ] **Step 3: Add num_threads to OEMaestroReaderConfig**

In `include/oemaestro/Enums.h`, update the struct:

```cpp
struct OEMaestroReaderConfig {
    OEMaestroTag tags = TAG_ALL;
    OEMaestroPerception perception = PERCEPTION_DEFAULT;
    unsigned int num_threads = 1;
};
```

- [ ] **Step 4: Store num_threads in OEMaestroReader::Impl and return via GetConfig**

In `src/OEMaestroReader.cpp`, add `unsigned int num_threads_ = 1;` to `Impl`. In constructors, normalize `num_threads`:

```cpp
num_threads_ = (config.num_threads == 0) ? 1 : config.num_threads;
```

Update `GetConfig()`:

```cpp
OEMaestroReaderConfig OEMaestroReader::GetConfig() const {
    return {pimpl_->converter.GetTagFormat(), pimpl_->converter.GetPerception(), pimpl_->num_threads_};
}
```

- [ ] **Step 5: Update SWIG interface for num_threads**

In `swig/oemaestro.i`, update the `OEMaestroReaderConfig` struct:

```cpp
struct OEMaestroReaderConfig {
    OEMaestroTag tags;
    OEMaestroPerception perception;
    unsigned int num_threads;
    OEMaestroReaderConfig();
};
```

- [ ] **Step 6: Build and run tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests && ctest --output-on-failure
```
Expected: All tests pass.

- [ ] **Step 7: Commit**

```bash
git add include/oemaestro/Enums.h src/OEMaestroReader.cpp swig/oemaestro.i tests/cpp/test_oemaestro_reader.cpp
git commit -m "feat: add num_threads to OEMaestroReaderConfig"
```

---

### Task 3: Implement BoundedQueue

**Files:**
- Create: `include/oemaestro/BoundedQueue.h`
- Create: `tests/cpp/test_bounded_queue.cpp`
- Modify: `tests/CMakeLists.txt`

- [ ] **Step 1: Write BoundedQueue tests**

Create `tests/cpp/test_bounded_queue.cpp`:

```cpp
#include <gtest/gtest.h>
#include "oemaestro/BoundedQueue.h"
#include <thread>
#include <vector>
#include <algorithm>
#include <numeric>

using OEMaestro::BoundedQueue;

TEST(BoundedQueueTest, PushPopBasic) {
    BoundedQueue<int> q(4);
    ASSERT_TRUE(q.Push(1));
    ASSERT_TRUE(q.Push(2));
    auto v1 = q.Pop();
    auto v2 = q.Pop();
    ASSERT_TRUE(v1.has_value());
    ASSERT_TRUE(v2.has_value());
    EXPECT_EQ(*v1, 1);
    EXPECT_EQ(*v2, 2);
}

TEST(BoundedQueueTest, PopReturnsNulloptWhenClosedAndEmpty) {
    BoundedQueue<int> q(4);
    q.Push(1);
    q.Pop();  // drain
    q.Close();
    auto v = q.Pop();
    EXPECT_FALSE(v.has_value());
}

TEST(BoundedQueueTest, PushReturnsFalseWhenClosed) {
    BoundedQueue<int> q(4);
    q.Close();
    EXPECT_FALSE(q.Push(42));
}

TEST(BoundedQueueTest, CloseUnblocksBlockedPop) {
    BoundedQueue<int> q(4);
    std::thread t([&] {
        auto v = q.Pop();  // blocks until close
        EXPECT_FALSE(v.has_value());
    });
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
    q.Close();
    t.join();
}

TEST(BoundedQueueTest, CloseUnblocksBlockedPush) {
    BoundedQueue<int> q(1);
    q.Push(1);  // fills queue
    std::thread t([&] {
        bool ok = q.Push(2);  // blocks until close
        EXPECT_FALSE(ok);
    });
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
    q.Close();
    t.join();
}

TEST(BoundedQueueTest, CloseDrainsRemainingItems) {
    BoundedQueue<int> q(4);
    q.Push(1);
    q.Push(2);
    q.Close();
    auto v1 = q.Pop();
    auto v2 = q.Pop();
    auto v3 = q.Pop();
    EXPECT_TRUE(v1.has_value());
    EXPECT_TRUE(v2.has_value());
    EXPECT_FALSE(v3.has_value());  // closed + empty
}

TEST(BoundedQueueTest, MultiThreadedStress) {
    const int N = 1000;
    BoundedQueue<int> q(8);
    std::vector<int> results;
    std::mutex results_mu;

    std::thread producer([&] {
        for (int i = 0; i < N; i++) q.Push(i);
        q.Close();
    });

    std::vector<std::thread> consumers;
    for (int c = 0; c < 4; c++) {
        consumers.emplace_back([&] {
            while (auto v = q.Pop()) {
                std::lock_guard lk(results_mu);
                results.push_back(*v);
            }
        });
    }

    producer.join();
    for (auto& t : consumers) t.join();

    std::sort(results.begin(), results.end());
    ASSERT_EQ(results.size(), static_cast<size_t>(N));
    for (int i = 0; i < N; i++) {
        EXPECT_EQ(results[i], i);
    }
}

TEST(BoundedQueueTest, MoveOnlyType) {
    BoundedQueue<std::unique_ptr<int>> q(4);
    q.Push(std::make_unique<int>(42));
    auto v = q.Pop();
    ASSERT_TRUE(v.has_value());
    EXPECT_EQ(**v, 42);
}
```

- [ ] **Step 2: Add test file to CMakeLists.txt**

In `tests/CMakeLists.txt`, add `cpp/test_bounded_queue.cpp` to the `add_executable` source list.

- [ ] **Step 3: Run tests to verify compile failure**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests 2>&1 | tail -5
```
Expected: Compile error — `BoundedQueue.h` not found.

- [ ] **Step 4: Implement BoundedQueue**

Create `include/oemaestro/BoundedQueue.h`:

```cpp
#ifndef OEMAESTRO_BOUNDEDQUEUE_H
#define OEMAESTRO_BOUNDEDQUEUE_H

#include <condition_variable>
#include <deque>
#include <mutex>
#include <optional>

namespace OEMaestro {

template <typename T>
class BoundedQueue {
public:
    explicit BoundedQueue(size_t capacity) : capacity_(capacity) {}

    bool Push(T item) {
        std::unique_lock lock(mutex_);
        not_full_.wait(lock, [&] { return closed_ || queue_.size() < capacity_; });
        if (closed_) return false;
        queue_.push_back(std::move(item));
        not_empty_.notify_one();
        return true;
    }

    std::optional<T> Pop() {
        std::unique_lock lock(mutex_);
        not_empty_.wait(lock, [&] { return closed_ || !queue_.empty(); });
        if (queue_.empty()) return std::nullopt;
        T item = std::move(queue_.front());
        queue_.pop_front();
        not_full_.notify_one();
        return item;
    }

    void Close() {
        std::lock_guard lock(mutex_);
        closed_ = true;
        not_full_.notify_all();
        not_empty_.notify_all();
    }

    bool IsClosed() const {
        std::lock_guard lock(mutex_);
        return closed_;
    }

private:
    std::deque<T> queue_;
    size_t capacity_;
    bool closed_ = false;
    mutable std::mutex mutex_;
    std::condition_variable not_full_;
    std::condition_variable not_empty_;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_BOUNDEDQUEUE_H
```

- [ ] **Step 5: Build and run tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests && ctest -R BoundedQueue --output-on-failure
```
Expected: All 7 BoundedQueue tests pass.

- [ ] **Step 6: Run full test suite**

```bash
ctest --output-on-failure
```
Expected: All existing tests still pass.

- [ ] **Step 7: Commit**

```bash
git add include/oemaestro/BoundedQueue.h tests/cpp/test_bounded_queue.cpp tests/CMakeLists.txt
git commit -m "feat: add BoundedQueue thread-safe bounded blocking queue"
```

---

### Task 4: Implement Threaded OEMaestroReader

**Files:**
- Modify: `src/OEMaestroReader.cpp`
- Modify: `include/oemaestro/OEMaestroReader.h` (add `<stdexcept>` include if needed)
- Create: `tests/cpp/test_threaded_reader.cpp`
- Modify: `tests/CMakeLists.txt`

This is the core task. The implementation adds threading to `OEMaestroReader::Impl` behind the `num_threads > 1` gate.

- [ ] **Step 1: Write threaded reader tests**

Create `tests/cpp/test_threaded_reader.cpp`:

```cpp
#include <gtest/gtest.h>
#include "oemaestro/OEMaestroReader.h"
#include "oemaestro/OEReadMaestro.h"
#include "oemaestro/Error.h"
#include <oechem.h>
#include <vector>
#include <string>

static const std::string DATA_DIR = TEST_DATA_DIR;

// Helper: read all molecules from a file with given config
static std::vector<std::string> read_all_titles(const std::string& path,
                                                 OEMaestro::OEMaestroReaderConfig cfg) {
    OEMaestro::OEMaestroReader reader(path, cfg);
    OEChem::OEMol mol;
    std::vector<std::string> titles;
    while (reader.Read(mol)) {
        titles.push_back(mol.GetTitle());
    }
    return titles;
}

// Helper: read all molecules and collect atom counts
static std::vector<unsigned int> read_all_atom_counts(const std::string& path,
                                                       OEMaestro::OEMaestroReaderConfig cfg) {
    OEMaestro::OEMaestroReader reader(path, cfg);
    OEChem::OEMol mol;
    std::vector<unsigned int> counts;
    while (reader.Read(mol)) {
        counts.push_back(mol.NumAtoms());
    }
    return counts;
}

TEST(ThreadedReaderTest, IdenticalResultsMultiFile) {
    std::string path = DATA_DIR + "/multi.mae";
    OEMaestro::OEMaestroReaderConfig cfg1;
    cfg1.num_threads = 1;
    OEMaestro::OEMaestroReaderConfig cfg4;
    cfg4.num_threads = 4;

    auto titles1 = read_all_titles(path, cfg1);
    auto titles4 = read_all_titles(path, cfg4);
    ASSERT_EQ(titles1.size(), titles4.size());
    for (size_t i = 0; i < titles1.size(); i++) {
        EXPECT_EQ(titles1[i], titles4[i]) << "Mismatch at index " << i;
    }

    auto counts1 = read_all_atom_counts(path, cfg1);
    auto counts4 = read_all_atom_counts(path, cfg4);
    ASSERT_EQ(counts1.size(), counts4.size());
    for (size_t i = 0; i < counts1.size(); i++) {
        EXPECT_EQ(counts1[i], counts4[i]) << "Mismatch at index " << i;
    }
}

TEST(ThreadedReaderTest, IdenticalResultsProtein) {
    std::string path = DATA_DIR + "/protein.mae";
    OEMaestro::OEMaestroReaderConfig cfg1;
    cfg1.num_threads = 1;
    OEMaestro::OEMaestroReaderConfig cfg4;
    cfg4.num_threads = 4;

    auto titles1 = read_all_titles(path, cfg1);
    auto titles4 = read_all_titles(path, cfg4);
    EXPECT_EQ(titles1, titles4);
}

TEST(ThreadedReaderTest, OrderPreserved) {
    std::string path = DATA_DIR + "/multi.mae";
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 4;

    auto titles = read_all_titles(path, cfg);
    // multi.mae has 2 CTs -- verify they come in file order
    ASSERT_EQ(titles.size(), 2u);
    // Read with single thread and compare
    OEMaestro::OEMaestroReaderConfig cfg1;
    cfg1.num_threads = 1;
    auto titles1 = read_all_titles(path, cfg1);
    EXPECT_EQ(titles[0], titles1[0]);
    EXPECT_EQ(titles[1], titles1[1]);
}

TEST(ThreadedReaderTest, ReadMolBase) {
    // Test the Read(OEMolBase&) path used by SWIG
    std::string path = DATA_DIR + "/multi.mae";
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 4;
    OEMaestro::OEMaestroReader reader(path, cfg);
    OEChem::OEGraphMol mol;
    int count = 0;
    while (reader.Read(static_cast<OEChem::OEMolBase&>(mol))) count++;
    EXPECT_EQ(count, 2);
}

TEST(ThreadedReaderTest, MoreThreadsThanCTs) {
    // Edge case: 1 CT, 8 threads
    std::string path = DATA_DIR + "/simple.mae";
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 8;
    OEMaestro::OEMaestroReader reader(path, cfg);
    OEChem::OEMol mol;
    ASSERT_TRUE(reader.Read(mol));
    EXPECT_EQ(mol.NumAtoms(), 9u);
    ASSERT_FALSE(reader.Read(mol));
}

TEST(ThreadedReaderTest, EarlyDestruction) {
    // Destroy reader after reading 1 of 2 molecules -- must not hang
    std::string path = DATA_DIR + "/multi.mae";
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 4;
    {
        OEMaestro::OEMaestroReader reader(path, cfg);
        OEChem::OEMol mol;
        reader.Read(mol);  // read only 1
        // destructor runs here -- should join cleanly
    }
    SUCCEED();
}

TEST(ThreadedReaderTest, SetPerceptionThrowsWhenThreaded) {
    std::string path = DATA_DIR + "/simple.mae";
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 4;
    OEMaestro::OEMaestroReader reader(path, cfg);
    EXPECT_THROW(reader.SetPerception(OEMaestro::PERCEPTION_NONE), std::logic_error);
    EXPECT_THROW(reader.SetTagFormat(OEMaestro::TAG_NAME), std::logic_error);
}

TEST(ThreadedReaderTest, ConformerGroupingThreaded) {
    // Conformer grouping should work post-reorder in threaded mode
    std::string path = DATA_DIR + "/conformers.mae";
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 4;
    OEMaestro::OEMaestroReader reader(path, cfg);
    reader.SetConfTest(new OEChem::OEIsomericConfTest());
    OEChem::OEMol mol;
    int count = 0;
    while (reader.Read(mol)) count++;
    EXPECT_EQ(count, 1);
    EXPECT_EQ(mol.NumConfs(), 2);
}

TEST(ThreadedReaderTest, SingleThreadUnchanged) {
    // num_threads=1 should work identically to default
    std::string path = DATA_DIR + "/simple.mae";
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.num_threads = 1;
    OEMaestro::OEMaestroReader reader(path, cfg);
    OEChem::OEMol mol;
    ASSERT_TRUE(reader.Read(mol));
    EXPECT_EQ(mol.NumAtoms(), 9u);
    EXPECT_STREQ(mol.GetTitle(), "Ethanol");
    // SetPerception should NOT throw for single-threaded
    EXPECT_NO_THROW(reader.SetPerception(OEMaestro::PERCEPTION_NONE));
}
```

- [ ] **Step 2: Add test file to CMakeLists.txt**

In `tests/CMakeLists.txt`, add `cpp/test_threaded_reader.cpp` to the `add_executable` source list.

- [ ] **Step 3: Run tests to verify they fail**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests && ctest -R ThreadedReader --output-on-failure
```
Expected: Tests fail (threading not implemented — `num_threads > 1` does nothing yet).

- [ ] **Step 4: Implement threading in OEMaestroReader::Impl**

Modify `src/OEMaestroReader.cpp`. Add includes at the top:

```cpp
#include "oemaestro/BoundedQueue.h"
#include <thread>
#include <map>
#include <variant>
```

Replace the `Impl` struct with the threaded version. Key changes:

1. Add threading members: `num_threads_`, `input_queue_`, `output_queue_`, `producer_`, `workers_`, `reorder_buf_`, `next_seq_`.
2. Type aliases: `InputItem = std::pair<uint64_t, MaestroMol>`, `OutputItem = std::pair<uint64_t, std::variant<OEChem::OEMol, std::exception_ptr>>`.
3. Constructor: when `num_threads_ > 1`, allocate queues (capacity `2 * num_threads_`), spawn producer thread and `num_threads_ - 1` worker threads.
4. Producer lambda: loop calling `reader->Read(buf)`, tag with sequence number, push to input queue. On exception, push error to output queue. On EOF, close input queue.
5. Worker lambda: own `MolConverter`. Loop popping from input queue. Convert + perceive. Push `(seq, OEMol)` or `(seq, exception_ptr)` to output queue. Exit when input returns nullopt.
6. `ReadThreaded()` helper for main thread: pop from output queue into `reorder_buf_`. Loop until `next_seq_` is in the map. Extract, check for exception_ptr (rethrow if so), assign to `mol`, increment `next_seq_`.
7. `Read(OEMol&)`: if `num_threads_ > 1`, delegate to `ReadThreaded()` then apply conformer grouping on main thread. If `num_threads_ == 1`, existing sequential path.
8. `Read(OEMolBase&)`: if `num_threads_ > 1`, use same `ReadThreaded()` into a temp `OEMol`, then assign to `OEMolBase`. If `num_threads_ == 1`, existing path.
9. Destructor: close both queues, join all threads.
10. `SetPerception`/`SetTagFormat`: throw `std::logic_error` if `num_threads_ > 1`.

The complete implementation should look like:

```cpp
struct OEMaestroReader::Impl {
    std::unique_ptr<MaestroReader> reader;
    MolConverter converter;
    std::unique_ptr<OEChem::OEConfTestBase> conf_test;
    OEChem::OEMol pending_mol;
    bool has_pending = false;
    MaestroMol maestro_buf;

    unsigned int num_threads_ = 1;

    // Threading infrastructure (only used when num_threads_ > 1)
    using InputItem = std::pair<uint64_t, MaestroMol>;
    using OutputItem = std::pair<uint64_t, std::variant<OEChem::OEMol, std::exception_ptr>>;

    std::unique_ptr<BoundedQueue<InputItem>> input_queue_;
    std::unique_ptr<BoundedQueue<OutputItem>> output_queue_;
    std::thread producer_;
    std::vector<std::thread> workers_;
    std::map<uint64_t, std::variant<OEChem::OEMol, std::exception_ptr>> reorder_buf_;
    uint64_t next_seq_ = 0;

    Impl(const std::string& filename, OEMaestroReaderConfig config)
        : converter(config.tags, config.perception),
          conf_test(std::make_unique<OEChem::OEDefaultConfTest>()),
          num_threads_((config.num_threads == 0) ? 1 : config.num_threads) {
        reader = std::make_unique<MaestroReader>(filename);
        if (num_threads_ > 1) StartThreads();
    }

    Impl(OEPlatform::oeifstream& ifs, OEMaestroReaderConfig config)
        : converter(config.tags, config.perception),
          conf_test(std::make_unique<OEChem::OEDefaultConfTest>()),
          num_threads_((config.num_threads == 0) ? 1 : config.num_threads) {
        reader = std::make_unique<MaestroReader>(make_maeparser_stream(ifs));
        if (num_threads_ > 1) StartThreads();
    }

    ~Impl() {
        if (num_threads_ > 1) StopThreads();
    }

    void StartThreads() {
        size_t cap = 2 * num_threads_;
        input_queue_ = std::make_unique<BoundedQueue<InputItem>>(cap);
        output_queue_ = std::make_unique<BoundedQueue<OutputItem>>(cap);

        // Producer thread
        producer_ = std::thread([this] {
            uint64_t seq = 0;
            MaestroMol buf;
            try {
                while (reader->Read(buf)) {
                    if (!input_queue_->Push({seq++, std::move(buf)})) break;
                    buf = MaestroMol{};
                }
            } catch (...) {
                output_queue_->Push({seq, std::current_exception()});
            }
            input_queue_->Close();
        });

        // Worker threads
        OEMaestroTag tags = converter.GetTagFormat();
        OEMaestroPerception perception = converter.GetPerception();
        for (unsigned int i = 0; i < num_threads_ - 1; i++) {
            workers_.emplace_back([this, tags, perception] {
                MolConverter local_converter(tags, perception);
                while (auto item = input_queue_->Pop()) {
                    auto& [seq, maestro_mol] = *item;
                    try {
                        OEChem::OEMol mol;
                        local_converter.Convert(maestro_mol, mol);
                        output_queue_->Push({seq, std::move(mol)});
                    } catch (...) {
                        output_queue_->Push({seq, std::current_exception()});
                    }
                }
            });
        }
    }

    void StopThreads() {
        input_queue_->Close();
        output_queue_->Close();
        if (producer_.joinable()) producer_.join();
        for (auto& w : workers_) {
            if (w.joinable()) w.join();
        }
    }

    // Pull next molecule in sequence order from threaded pipeline
    bool ReadThreaded(OEChem::OEMol& mol) {
        while (true) {
            auto it = reorder_buf_.find(next_seq_);
            if (it != reorder_buf_.end()) {
                auto& val = it->second;
                if (std::holds_alternative<std::exception_ptr>(val)) {
                    auto eptr = std::get<std::exception_ptr>(val);
                    reorder_buf_.erase(it);
                    std::rethrow_exception(eptr);
                }
                mol = std::move(std::get<OEChem::OEMol>(val));
                reorder_buf_.erase(it);
                next_seq_++;
                return true;
            }
            auto item = output_queue_->Pop();
            if (!item) return false;  // all done
            auto& [seq, val] = *item;
            if (seq == next_seq_) {
                if (std::holds_alternative<std::exception_ptr>(val)) {
                    next_seq_++;
                    std::rethrow_exception(std::get<std::exception_ptr>(val));
                }
                mol = std::move(std::get<OEChem::OEMol>(val));
                next_seq_++;
                return true;
            }
            reorder_buf_.emplace(seq, std::move(val));
        }
    }

    bool Read(OEChem::OEMol& mol) {
        if (num_threads_ > 1) {
            // Threaded path with conformer grouping on main thread
            if (!conf_test->HasCompareMols()) {
                return ReadThreaded(mol);
            }
            // Conformer grouping (post-reorder)
            if (has_pending) {
                mol = std::move(pending_mol);
                has_pending = false;
            } else {
                if (!ReadThreaded(mol)) return false;
            }
            while (true) {
                OEChem::OEMol next;
                if (!ReadThreaded(next)) break;
                if (conf_test->CompareMols(mol, next)) {
                    conf_test->CombineMols(mol, next);
                } else {
                    pending_mol = std::move(next);
                    has_pending = true;
                    return true;
                }
            }
            return true;
        }

        // Sequential path (unchanged from current)
        if (!conf_test->HasCompareMols()) {
            if (!reader->Read(maestro_buf)) return false;
            converter.Convert(maestro_buf, mol);
            return true;
        }
        if (has_pending) {
            mol = pending_mol;
            has_pending = false;
        } else {
            if (!reader->Read(maestro_buf)) return false;
            converter.Convert(maestro_buf, mol);
        }
        while (reader->Read(maestro_buf)) {
            pending_mol = OEChem::OEMol();
            converter.Convert(maestro_buf, pending_mol);
            if (conf_test->CompareMols(mol, pending_mol)) {
                conf_test->CombineMols(mol, pending_mol);
            } else {
                has_pending = true;
                return true;
            }
        }
        return true;
    }
};
```

Update the `Read(OEMolBase&)` method:

```cpp
bool OEMaestroReader::Read(OEChem::OEMolBase& mol) {
    if (pimpl_->num_threads_ > 1) {
        OEChem::OEMol temp;
        if (!pimpl_->ReadThreaded(temp)) return false;
        mol = temp;
        return true;
    }
    // Sequential path (existing code)
    if (pimpl_->has_pending) {
        mol = pimpl_->pending_mol;
        pimpl_->has_pending = false;
        return true;
    }
    if (!pimpl_->reader->Read(pimpl_->maestro_buf)) return false;
    pimpl_->converter.Convert(pimpl_->maestro_buf, mol);
    return true;
}
```

Update `SetPerception` and `SetTagFormat` to guard against threaded mutation:

```cpp
void OEMaestroReader::SetPerception(OEMaestroPerception perception) {
    if (pimpl_->num_threads_ > 1) {
        throw std::logic_error("SetPerception() cannot be called in threaded mode");
    }
    pimpl_->converter.SetPerception(perception);
}

void OEMaestroReader::SetTagFormat(OEMaestroTag tags) {
    if (pimpl_->num_threads_ > 1) {
        throw std::logic_error("SetTagFormat() cannot be called in threaded mode");
    }
    pimpl_->converter.SetTagFormat(tags);
}
```

Add destructor that handles thread cleanup (already done via Impl destructor).

- [ ] **Step 5: Build and run threaded reader tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --target oemaestro_tests && ctest -R ThreadedReader --output-on-failure
```
Expected: All 10 ThreadedReader tests pass.

Note: `SetConfTest` remains safe in threaded mode because `conf_test` is only accessed from the main thread (in the post-reorder conformer grouping path). No mutation guard is needed for it, unlike `SetPerception`/`SetTagFormat` which affect worker-local converters.

- [ ] **Step 6: Run full test suite**

```bash
ctest --output-on-failure
```
Expected: All tests pass (existing + new).

- [ ] **Step 7: Commit**

```bash
git add src/OEMaestroReader.cpp tests/cpp/test_threaded_reader.cpp tests/CMakeLists.txt
git commit -m "feat: add producer-consumer threading to OEMaestroReader"
```

---

### Task 5: SWIG GIL Release

**Files:**
- Modify: `swig/oemaestro.i`

- [ ] **Step 1: Add %threadallow directives**

In `swig/oemaestro.i`, before the `OEMaestroReader` class declaration (before line 389), add:

```cpp
%threadallow OEMaestroReader::Read;
```

This tells SWIG to release the GIL when calling `Read()`, allowing Python threads to run while the C++ threaded pipeline does its work.

- [ ] **Step 2: Build Python bindings**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . 2>&1 | tail -10
```
Expected: Builds successfully. The SWIG wrapper regenerates with `Py_BEGIN_ALLOW_THREADS` / `Py_END_ALLOW_THREADS` around `Read()`.

- [ ] **Step 3: Run Python tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
/Users/johnss51/Applications/miniforge3/envs/main/bin/python -m pytest tests/python -v
```
Expected: All Python tests pass.

- [ ] **Step 4: Commit**

```bash
git add swig/oemaestro.i
git commit -m "feat: release GIL during OEMaestroReader::Read for threaded mode"
```

---

### Task 6: Python Integration Test

**Files:**
- Modify: `tests/python/test_oemaestro.py`
- Modify: `python/oemaestro/__init__.py` (add `PERCEPTION_DEFAULT` to imports and `__all__`)

- [ ] **Step 1: Add PERCEPTION_DEFAULT to Python exports**

In `python/oemaestro/__init__.py`, add `PERCEPTION_DEFAULT` to the import from `.oemaestro` and to `__all__`.

- [ ] **Step 2: Add Python threading tests**

Add to `tests/python/test_oemaestro.py`:

Add these tests to the existing `tests/python/test_oemaestro.py` file. The tests use the existing `data_dir` fixture:

```python
class TestThreadedReading:
    def test_threaded_reader_config(self):
        """Verify num_threads passes through to C++ reader."""
        from oemaestro import OEMaestroReaderConfig
        cfg = OEMaestroReaderConfig()
        assert cfg.num_threads == 1
        cfg.num_threads = 4
        assert cfg.num_threads == 4

    def test_threaded_reader_reads_molecules(self, data_dir):
        """Verify threaded reader produces same results as single-threaded."""
        from oemaestro import OEMaestroReader, OEMaestroReaderConfig

        cfg1 = OEMaestroReaderConfig()
        cfg1.num_threads = 1
        titles1 = [mol.GetTitle() for mol in OEMaestroReader(f"{data_dir}/multi.mae", cfg1)]

        cfg4 = OEMaestroReaderConfig()
        cfg4.num_threads = 4
        titles4 = [mol.GetTitle() for mol in OEMaestroReader(f"{data_dir}/multi.mae", cfg4)]

        assert titles1 == titles4

    def test_perception_default(self):
        """Verify PERCEPTION_DEFAULT is accessible from Python."""
        from oemaestro import PERCEPTION_DEFAULT, PERCEPTION_ALL
        assert PERCEPTION_DEFAULT != PERCEPTION_ALL
```

- [ ] **Step 3: Run Python tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
/Users/johnss51/Applications/miniforge3/envs/main/bin/python -m pytest tests/python -v
```
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add tests/python/test_oemaestro.py python/oemaestro/__init__.py
git commit -m "test: add Python tests for threaded reading and PERCEPTION_DEFAULT"
```

---

### Task 7: Final Validation

- [ ] **Step 1: Clean rebuild**

```bash
cd /Users/johnss51/Development/cpp/oemaestro/build
cmake --build . --clean-first 2>&1 | tail -5
```

- [ ] **Step 2: Run all C++ tests**

```bash
ctest --output-on-failure
```
Expected: All tests pass (existing + BoundedQueue + ThreadedReader).

- [ ] **Step 3: Run all Python tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
/Users/johnss51/Applications/miniforge3/envs/main/bin/python -m pytest tests/python -v
```
Expected: All tests pass.

- [ ] **Step 4: Verify git log looks clean**

```bash
git log --oneline perf/threaded-reading ^master
```
Expected: 6 focused commits.
