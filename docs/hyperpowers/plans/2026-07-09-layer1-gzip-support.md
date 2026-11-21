# Layer-1 gzip support (MaestroReader / MaestroWriter filename constructors) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use hyperpowers:subagent-driven-development (recommended) or hyperpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the low-level `MaestroReader(filename)` and `MaestroWriter(filename)` constructors honor `.mae.gz` / `.maegz` filenames, so Layer-1 consumers can read and write gzip-compressed Maestro files as their headers already document.

**Architecture:** The bundled maeparser was compiled without boost::iostreams, so it cannot open gzip by filename. oemaestro already decompresses with its own zlib-based `make_gzip_istream` / `make_gzip_ostream` (in `StreamAdapter`), and every Layer-3 entry point wraps gzip filenames in those streams before handing them to maeparser. The Layer-1 filename constructors are the only file-opening paths that skip this wrapping. The fix teaches both Layer-1 constructors the same detect-and-wrap step, and consolidates the five duplicated `IsGzipFilename` copies into one shared `OEMaestro::is_gzip_filename` helper in `StreamAdapter`.

**Tech Stack:** C++17, maeparser (private dependency), zlib (already used by `StreamAdapter`), GoogleTest (C++ tests), SWIG 4.x + pytest (Python bindings/tests), CMake presets, `micromamba` `main` interpreter for Python.

## Global Constraints

- Namespace: `OEMaestro`. Free functions use `lower_snake_case` (matches the neighboring `make_gzip_istream` / `make_gzip_ostream`); the new shared helper is therefore named `is_gzip_filename`, replacing the PascalCase `IsGzipFilename` copies.
- Keep maeparser types out of public headers (pimpl pattern is already in place; do not change it).
- APPEND mode with a gzip filename must keep throwing `OEMaestroError` ("APPEND mode is not supported for compressed files") — appending to a gzip stream is not supported.
- No public API signature changes: the `MaestroReader` / `MaestroWriter` constructors keep the same signatures, so the SWIG interface (`swig/oemaestro.i`) and the generated wrapper (`python/oemaestro/oemaestro.py`) do NOT change. The compiled `_oemaestro.so` must be rebuilt for the Python behavior tests.
- Version: bump `0.8.0` → `0.8.1` (patch; fixes documented-but-broken behavior) across the six `vrzn.toml`-tracked locations: `pyproject.toml`, `python/pyproject.toml`, `python/oemaestro/__init__.py` (`__version__` and `__version_info__`), `CMakeLists.txt` (`project(... VERSION ...)`), `include/oemaestro/oemaestro.h` (`OEMAESTRO_VERSION_*`), `swig/oemaestro.i` (`OEMAESTRO_VERSION_*`).
- Build/verify against OpenEye 2025.2.3 via the `default` CMake preset (already updated); reuse the already-fetched `build/_deps` sources. Set the corporate proxy env before any networked command.
- Git: no AI attribution lines; do not push; do not commit the plan/spec docs.

## Design decisions (baked into this plan — adjust on review)

1. **Fix, not document-only.** The report offers an alternative of documenting gzip as Layer-3-only and raising a clear error. This plan implements the fix, because the decompression capability already exists in the library, the headers already promise gzip, and downstream (`oepandas-mae`) gains support with no downstream change.
2. **Fix the write side too.** `MaestroWriter(filename)` CREATE has the same gap (it currently throws on `.mae.gz`, asserted by an existing test). Fixing both keeps the low-level read/write APIs symmetric.
3. **Promote `IsGzipFilename` to a shared `is_gzip_filename`** in `StreamAdapter` and delete the five anonymous-namespace copies, rather than adding a sixth copy for `MaestroReader.cpp`.
4. **Version bump to 0.8.1 + CHANGELOG "Fixed" entry.** Remove if you prefer to release separately.

---

## File Structure

- `include/oemaestro/StreamAdapter.h` — declare `bool is_gzip_filename(const std::string&)` next to the gzip stream factories.
- `src/StreamAdapter.cpp` — define `is_gzip_filename`.
- `src/MaestroReader.cpp` — include `StreamAdapter.h`; wrap gzip filenames in `make_gzip_istream` inside `Impl(const std::string&)`.
- `src/MaestroWriter.cpp` — include `StreamAdapter.h`; wrap gzip filenames in `make_gzip_ostream` inside `Impl(filename, CREATE)`; delete local `IsGzipFilename`; keep the APPEND+gzip throw via `is_gzip_filename`.
- `src/OEMaestroReader.cpp`, `src/OEReadMaestro.cpp`, `src/OEMaestroWriter.cpp`, `src/OEMaestroDesignUnitReader.cpp` — delete local `IsGzipFilename`; call `is_gzip_filename` (all already `#include "oemaestro/StreamAdapter.h"`).
- `tests/cpp/test_maestro_reader.cpp` — replace `GzipFilenameThrowsWithoutBoost` with a gzip round-trip read test.
- `tests/cpp/test_maestro_writer.cpp` — replace `GzipFilenameThrowsWithoutBoost` with a gzip write + read-back test; keep `AppendGzipThrows`.
- `tests/python/test_oemaestro.py` — add a Layer-1 `MaestroReader` gzip read test.
- `tests/python/test_oemaestro_writer.py` — add a Layer-1 `MaestroWriter` gzip write+read-back test.
- `CHANGELOG.md` — add a `[0.8.1]` "Fixed"/"Changed" entry.
- Six version-string locations (see Global Constraints) — bump to `0.8.1`.

---

### Task 1: Shared `is_gzip_filename` helper in StreamAdapter

**Files:**
- Modify: `include/oemaestro/StreamAdapter.h` (declaration, near `make_gzip_istream` ~line 133)
- Modify: `src/StreamAdapter.cpp` (definition, near `make_gzip_istream` ~line 107)
- Modify: `src/OEMaestroReader.cpp:16`, `src/OEReadMaestro.cpp:9`, `src/OEMaestroWriter.cpp:9`, `src/OEMaestroDesignUnitReader.cpp:11`, `src/MaestroWriter.cpp:18` (delete local copies, call shared)
- Test: `tests/cpp/test_maestro_reader.cpp` (add a small unit test)

**Interfaces:**
- Produces: `bool OEMaestro::is_gzip_filename(const std::string& filename)` — returns true for names ending in `.mae.gz` or `.maegz`, false otherwise.

- [ ] **Step 1: Write the failing test** — add `#include "oemaestro/StreamAdapter.h"` near the top of `tests/cpp/test_maestro_reader.cpp` (it currently includes only `MaestroReader.h` and `Error.h`), then append:

```cpp
TEST(StreamAdapterTest, IsGzipFilename) {
    EXPECT_TRUE(OEMaestro::is_gzip_filename("x.mae.gz"));
    EXPECT_TRUE(OEMaestro::is_gzip_filename("x.maegz"));
    EXPECT_FALSE(OEMaestro::is_gzip_filename("x.mae"));
    EXPECT_FALSE(OEMaestro::is_gzip_filename("x.gz"));
    EXPECT_FALSE(OEMaestro::is_gzip_filename(""));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cmake --build build --target oemaestro_tests -j && ./build/tests/cpp/oemaestro_tests --gtest_filter='StreamAdapterTest.IsGzipFilename'`
Expected: FAIL to compile — `is_gzip_filename` not declared.

- [ ] **Step 3: Declare in `include/oemaestro/StreamAdapter.h`** (immediately above `make_gzip_istream`):

```cpp
/// Returns true if the filename has a gzip Maestro extension (.mae.gz or .maegz).
bool is_gzip_filename(const std::string& filename);
```

- [ ] **Step 4: Define in `src/StreamAdapter.cpp`** (near the other gzip factories):

```cpp
bool is_gzip_filename(const std::string& filename) {
    return (filename.size() >= 7 && filename.substr(filename.size() - 7) == ".mae.gz") ||
           (filename.size() >= 6 && filename.substr(filename.size() - 6) == ".maegz");
}
```

- [ ] **Step 5: Delete the five local copies and call the shared helper.** In each of `src/OEMaestroReader.cpp`, `src/OEReadMaestro.cpp`, `src/OEMaestroWriter.cpp`, `src/OEMaestroDesignUnitReader.cpp`, `src/MaestroWriter.cpp`: remove the anonymous-namespace `bool IsGzipFilename(...) {...}` definition, and replace every `IsGzipFilename(` call with `is_gzip_filename(`. (If removing the definition leaves an empty `namespace { }`, leave the namespace for the file's other helpers — only `MaestroWriter.cpp` and the Layer-3 files that have other anon-namespace helpers keep the block; `OEMaestroReader.cpp`/`OEReadMaestro.cpp`/`OEMaestroDesignUnitReader.cpp` may end with an empty anon namespace, which is harmless, or drop it if `IsGzipFilename` was its only member.)

- [ ] **Step 6: Run to verify the unit test passes and nothing else broke**

Run: `cmake --build build --target oemaestro_tests -j && ./build/tests/cpp/oemaestro_tests --gtest_filter='StreamAdapterTest.*:MaestroReaderTest.*:MaestroWriterTest.*:OEMaestro*'`
Expected: PASS (existing Layer-3 gzip tests still pass; new unit test passes).

- [ ] **Step 7: Verify no `IsGzipFilename` remains**

Run: `grep -rn 'IsGzipFilename' src include`
Expected: no matches.

- [ ] **Step 8: Commit**

```bash
git add include/oemaestro/StreamAdapter.h src/StreamAdapter.cpp src/OEMaestroReader.cpp src/OEReadMaestro.cpp src/OEMaestroWriter.cpp src/OEMaestroDesignUnitReader.cpp src/MaestroWriter.cpp tests/cpp/test_maestro_reader.cpp
git commit -m "refactor(stream): consolidate gzip filename check into is_gzip_filename"
```

---

### Task 2: Layer-1 `MaestroReader(filename)` reads gzip

**Files:**
- Modify: `src/MaestroReader.cpp` (add `#include "oemaestro/StreamAdapter.h"`; edit `Impl(const std::string&)`)
- Test: `tests/cpp/test_maestro_reader.cpp:64` (replace `GzipFilenameThrowsWithoutBoost`)

**Interfaces:**
- Consumes: `OEMaestro::is_gzip_filename`, `OEMaestro::make_gzip_istream` (from Task 1 / `StreamAdapter`).

- [ ] **Step 1: Replace the failing-behavior test** in `tests/cpp/test_maestro_reader.cpp` — delete `TEST(MaestroReaderTest, GzipFilenameThrowsWithoutBoost)` and add:

```cpp
TEST(MaestroReaderTest, ReadsGzipFilename) {
    OEMaestro::MaestroReader reader(DATA_DIR + "/simple.mae.gz");
    OEMaestro::MaestroMol mol;
    ASSERT_TRUE(reader.Read(mol));
    EXPECT_EQ(mol.title, "Ethanol");
    EXPECT_EQ(mol.NumAtoms(), 9u);
}
```

- [ ] **Step 2: Run to verify it fails**

Run: `cmake --build build --target oemaestro_tests -j && ./build/tests/cpp/oemaestro_tests --gtest_filter='MaestroReaderTest.ReadsGzipFilename'`
Expected: FAIL — throws `MaestroParseError` ("...compiled without boost::iostreams support").

- [ ] **Step 3: Add the include** at the top of `src/MaestroReader.cpp` (with the other project includes):

```cpp
#include "oemaestro/StreamAdapter.h"
```

- [ ] **Step 4: Wrap gzip filenames** — replace the body of `MaestroReader::Impl`'s filename constructor:

```cpp
    explicit Impl(const std::string& filename) {
        try {
            if (is_gzip_filename(filename)) {
                reader = std::make_unique<schrodinger::mae::Reader>(
                    make_gzip_istream(filename));
            } else {
                reader = std::make_unique<schrodinger::mae::Reader>(filename);
            }
        } catch (const std::exception& e) {
            throw MaestroParseError("Failed to open Maestro file '" +
                                    filename + "': " + e.what());
        }
    }
```

- [ ] **Step 5: Run to verify it passes**

Run: `cmake --build build --target oemaestro_tests -j && ./build/tests/cpp/oemaestro_tests --gtest_filter='MaestroReaderTest.*'`
Expected: PASS (including `ReadsGzipFilename`, `NonExistentFileThrows`, `StreamConstructor`, `EndOfFileReturnsFalse`).

- [ ] **Step 6: Commit**

```bash
git add src/MaestroReader.cpp tests/cpp/test_maestro_reader.cpp
git commit -m "fix(reader): read .mae.gz/.maegz in Layer-1 MaestroReader filename ctor"
```

---

### Task 3: Layer-1 `MaestroWriter(filename)` writes gzip (CREATE)

**Files:**
- Modify: `src/MaestroWriter.cpp` (add `#include "oemaestro/StreamAdapter.h"`; edit `Impl(filename, WRITE_CREATE)`)
- Test: `tests/cpp/test_maestro_writer.cpp:125` (replace `GzipFilenameThrowsWithoutBoost`; keep `AppendGzipThrows`)

**Interfaces:**
- Consumes: `OEMaestro::is_gzip_filename`, `OEMaestro::make_gzip_ostream`.

- [ ] **Step 1: Replace the failing-behavior test** in `tests/cpp/test_maestro_writer.cpp` — delete `TEST_F(MaestroWriterTest, GzipFilenameThrowsWithoutBoost)` and add (do NOT touch `AppendGzipThrows`):

```cpp
TEST_F(MaestroWriterTest, WritesGzipFilenameRoundTrip) {
    std::string path = (tmp_dir_ / "test.mae.gz").string();
    auto mol = make_simple_maestro_mol();
    mol.title = "gztest";
    {
        MaestroWriter writer(path);
        EXPECT_TRUE(writer.Write(mol));
        writer.Close();
    }
    MaestroReader reader(path);
    MaestroMol read_mol;
    ASSERT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "gztest");
    EXPECT_EQ(read_mol.NumAtoms(), mol.NumAtoms());
}
```

- [ ] **Step 2: Run to verify it fails**

Run: `cmake --build build --target oemaestro_tests -j && ./build/tests/cpp/oemaestro_tests --gtest_filter='MaestroWriterTest.WritesGzipFilenameRoundTrip'`
Expected: FAIL — the `MaestroWriter(path)` construction throws ("...without boost::iostreams support"). (`MaestroReader` already handles gzip after Task 2.)

- [ ] **Step 3: Add the include** at the top of `src/MaestroWriter.cpp`:

```cpp
#include "oemaestro/StreamAdapter.h"
```

- [ ] **Step 4: Wrap gzip filenames in the CREATE branch** — replace the `else` (CREATE) branch of `MaestroWriter::Impl(const std::string& filename, OEMaestroWriteMode m)`:

```cpp
        } else {
            try {
                if (is_gzip_filename(filename)) {
                    writer = std::make_unique<mae::Writer>(make_gzip_ostream(filename));
                } else {
                    writer = std::make_unique<mae::Writer>(filename);
                }
            } catch (const std::exception& e) {
                throw MaestroParseError("Failed to open file for writing: " + filename + ": " + e.what());
            }
        }
```

(The APPEND branch above it keeps its existing `is_gzip_filename(filename)` → `throw OEMaestroError(...)` guard from Task 1's rename.)

- [ ] **Step 5: Run to verify it passes**

Run: `cmake --build build --target oemaestro_tests -j && ./build/tests/cpp/oemaestro_tests --gtest_filter='MaestroWriterTest.*'`
Expected: PASS (including `WritesGzipFilenameRoundTrip` and the retained `AppendGzipThrows`).

- [ ] **Step 6: Commit**

```bash
git add src/MaestroWriter.cpp tests/cpp/test_maestro_writer.cpp
git commit -m "fix(writer): write .mae.gz/.maegz in Layer-1 MaestroWriter CREATE ctor"
```

---

### Task 4: Python Layer-1 regression tests

**Files:**
- Modify: `tests/python/test_oemaestro.py` (add a Layer-1 reader gzip test to `class TestLowLevelAPI`, near `test_mol_converter`)
- Modify: `tests/python/test_oemaestro_writer.py` (add a Layer-1 writer gzip test; `tmp_dir` fixture and `_make_simple_mol` exist)

**Interfaces:**
- Consumes: rebuilt `_oemaestro.so` (Task 6 rebuilds; run these after the module is rebuilt).

- [ ] **Step 1: Add the Layer-1 reader test** to `class TestLowLevelAPI` in `tests/python/test_oemaestro.py`:

```python
    def test_layer1_reader_reads_gzip(self, data_dir):
        from oemaestro import MaestroReader, MaestroMol
        reader = MaestroReader(f"{data_dir}/simple.mae.gz")
        mm = MaestroMol()
        assert reader.Read(mm)
        assert mm.NumAtoms() == 9
```

- [ ] **Step 2: Add the Layer-1 writer test** to `tests/python/test_oemaestro_writer.py` (inside `class TestOEMaestroWriter`):

```python
    def test_layer1_writer_gzip_round_trip(self, tmp_dir):
        from oemaestro import MaestroReader, MaestroWriter, MaestroMol
        path = tmp_dir / "layer1.mae.gz"
        mmol = MaestroMol()
        # Populate via the writer converter path: read a known file, write gz, read back.
        src = MaestroReader("tests/data/simple.mae")
        assert src.Read(mmol)
        writer = MaestroWriter(str(path))
        assert writer.Write(mmol)
        writer.Close()
        back = MaestroMol()
        assert MaestroReader(str(path)).Read(back)
        assert back.NumAtoms() == mmol.NumAtoms()
```

- [ ] **Step 3: Run (after Task 6 rebuild) to verify pass**

Run: `/Users/johnss51/Applications/micromamba/envs/main/bin/python -m pytest tests/python/test_oemaestro.py::TestLowLevelAPI::test_layer1_reader_reads_gzip tests/python/test_oemaestro_writer.py -q`
Expected: PASS.

- [ ] **Step 4: Commit**

```bash
git add tests/python/test_oemaestro.py tests/python/test_oemaestro_writer.py
git commit -m "test: Layer-1 MaestroReader/MaestroWriter gzip round-trip (Python)"
```

---

### Task 5: Version bump to 0.8.1 + CHANGELOG

**Files:**
- Modify: `pyproject.toml`, `python/pyproject.toml`, `python/oemaestro/__init__.py`, `CMakeLists.txt`, `include/oemaestro/oemaestro.h`, `swig/oemaestro.i`
- Modify: `CHANGELOG.md`

- [ ] **Step 1: Bump the six version locations** `0.8.0` → `0.8.1`:
  - `pyproject.toml`: `version = "0.8.1"`
  - `python/pyproject.toml`: `version = "0.8.1"`
  - `python/oemaestro/__init__.py`: `__version__ = "0.8.1"` and `__version_info__ = (0, 8, 1)`
  - `CMakeLists.txt`: `project(oemaestro VERSION 0.8.1 LANGUAGES CXX)`
  - `include/oemaestro/oemaestro.h`: `OEMAESTRO_VERSION_PATCH 1`
  - `swig/oemaestro.i`: `OEMAESTRO_VERSION_PATCH 1`

- [ ] **Step 2: Prepend a `[0.8.1]` section** to `CHANGELOG.md` (above `[0.8.0]`):

```markdown
## [0.8.1]

### Fixed

- Layer-1 `MaestroReader(filename)` and `MaestroWriter(filename)` now honor
  `.mae.gz` / `.maegz` filenames, matching the Layer-3 readers/writers and the
  behavior documented in their headers. Previously the filename constructors
  passed the path straight to maeparser, which cannot open gzip in this build
  (compiled without boost::iostreams), so compressed files failed to open.

### Changed

- Consolidated the duplicated `IsGzipFilename` extension check into a single
  shared `OEMaestro::is_gzip_filename` helper in `StreamAdapter`.

```

- [ ] **Step 3: Verify**

Run: `grep -rn '0\.8\.0' pyproject.toml python/pyproject.toml python/oemaestro/__init__.py CMakeLists.txt include/oemaestro/oemaestro.h swig/oemaestro.i`
Expected: no matches (all bumped).

- [ ] **Step 4: Commit**

```bash
git add pyproject.toml python/pyproject.toml python/oemaestro/__init__.py CMakeLists.txt include/oemaestro/oemaestro.h swig/oemaestro.i CHANGELOG.md
git commit -m "chore(release): 0.8.1 (Layer-1 gzip fix)"
```

---

### Task 6: Build, rebuild the Python module, run full test suites

**Files:** none (build + verify)

- [ ] **Step 1: Set proxy and build everything from the default preset**

```bash
export HTTP_PROXY=<corporate proxy URL> HTTPS_PROXY=<corporate proxy URL> NO_PROXY=<corporate NO_PROXY list>
cmake --build --preset default -j
```
Expected: builds `oemaestro`, `oemaestro_tests`, and `oemaestro_python`; copies `_oemaestro.so` into `python/oemaestro/`. (No `oemaestro.py` change expected — no signature change.)

- [ ] **Step 2: Run the C++ suite**

Run: `ctest --test-dir build --output-on-failure`
Expected: 100% pass (count = 134 existing minus 2 removed throw-tests plus 3 added = 135; confirm all green).

- [ ] **Step 3: Run the Python suite**

Run: `/Users/johnss51/Applications/micromamba/envs/main/bin/python -m pytest tests/python -q`
Expected: all pass (previous 73 + 2 new Layer-1 tests).

- [ ] **Step 4: Confirm the reproduction from the bug report is fixed**

Run:
```bash
/Users/johnss51/Applications/micromamba/envs/main/bin/python - <<'PY'
import oemaestro as m
r = m.MaestroReader("tests/data/8G66.maegz")
mm = m.MaestroMol()
print("Layer-1 gzip read:", r.Read(mm), "atoms:", mm.NumAtoms())
PY
```
Expected: `Layer-1 gzip read: True atoms: 11092`.

- [ ] **Step 5: Confirm the generated wrapper is unchanged** (sanity — no signature change)

Run: `git diff --stat python/oemaestro/oemaestro.py`
Expected: no changes (empty). If it changed, investigate before finishing.

---

## Verification before completion

- All C++ tests green via `ctest`; all Python tests green via `pytest`.
- Bug-report reproduction reads `8G66.maegz` at Layer 1 (11092 atoms).
- `grep -rn 'IsGzipFilename' src include` returns nothing; `is_gzip_filename` is the single definition in `StreamAdapter`.
- `MaestroReader.h` / `MaestroWriter.h` gzip documentation is now accurate (no doc change needed).
- Working tree contains only intended changes; plan/spec docs remain uncommitted.

## Risks / notes

- **gzip write lifetime:** `mae::Writer(make_gzip_ostream(filename))` holds the gzip `ostream` via `shared_ptr`; `Close()` calls `writer.reset()`, which flushes maeparser's buffer and then releases the stream so `GzipOutputStream`'s destructor flushes and `gzclose`s. This is the same path the Layer-3 `OEMaestroWriter` already uses successfully (`make_gzip_ostream` → `MaestroWriter` stream ctor), so no new lifetime handling is required.
- **APPEND semantics unchanged:** gzip + APPEND still throws; `AppendGzipThrows` stays.
- **Existing tests encode the old bug:** the two `GzipFilenameThrowsWithoutBoost` tests are the deliverable's proof they must be replaced, not kept.
- **No SWIG/API change:** constructors keep their signatures, so no `.i` edit and no wrapper regeneration; only the compiled extension is rebuilt.
