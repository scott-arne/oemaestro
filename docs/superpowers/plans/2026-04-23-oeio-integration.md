# oeio Integration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Register Maestro file formats (`.mae`, `.mae.gz`, `.maegz`) with oeio's plugin system so `oeio::read("file.mae")` and `oeio.read("file.mae")` work transparently in C++ and Python.

**Architecture:** Two repositories, two branches. First, add Python entry-point plugin discovery to oeio (`feat/entry-point-plugins` in `/Users/johnss51/Development/cpp/oeio`). Then implement a Maestro `FormatHandler` in oemaestro (`feat/oeio-integration` in `/Users/johnss51/Development/cpp/oemaestro`) that self-registers via `OEIO_REGISTER_FORMAT`. oemaestro declares a `oeio.plugins` entry point so `import oeio` auto-discovers it.

**Tech Stack:** C++17, CMake 3.16+, SWIG 4.0, scikit-build-core, GoogleTest 1.15.2, Python 3.10+, `importlib.metadata`

**Spec:** `docs/superpowers/specs/2026-04-23-oeio-integration-design.md`

---

## File Map

### oeio (`feat/entry-point-plugins`)

| File | Action | Responsibility |
|------|--------|---------------|
| `python/oeio/__init__.py` | Modify | Add `_load_plugins()` entry-point discovery |
| `tests/python/test_plugin_discovery.py` | Create | Test plugin discovery, warning on bad plugin |

### oemaestro (`feat/oeio-integration`)

| File | Action | Responsibility |
|------|--------|---------------|
| `CMakeLists.txt` | Modify | Add oeio FetchContent, option, conditional compile |
| `src/oeio_handler.cpp` | Create | MolSource, MolSink, FormatHandler, registration |
| `tests/cpp/test_oeio_handler.cpp` | Create | C++ handler tests |
| `tests/cpp/CMakeLists.txt` | Modify | Add test_oeio_handler.cpp, link oeio |
| `pyproject.toml` | Modify | Add entry point, add oeio dependency |
| `tests/python/test_oeio_integration.py` | Create | Python integration tests |

---

## Part 1: oeio Entry-Point Plugin Discovery

All tasks in Part 1 are performed in `/Users/johnss51/Development/cpp/oeio`.

### Task 1: Create branch and add `_load_plugins()` to oeio

**Files:**
- Modify: `python/oeio/__init__.py`

- [ ] **Step 1: Create the feature branch**

```bash
cd /Users/johnss51/Development/cpp/oeio
git checkout master
git pull origin master
git checkout -b feat/entry-point-plugins
```

- [ ] **Step 2: Add `_load_plugins()` function**

In `python/oeio/__init__.py`, add the following function after the `_check_openeye_version()` function definition and before the init calls at module level:

```python
def _load_plugins():
    """Discover and load oeio format handler plugins via entry points.

    Scans for packages that declare an ``oeio.plugins`` entry point group.
    Each entry point should point to a module whose import triggers
    OEIO_REGISTER_FORMAT registration at the C++ level.

    A broken or missing plugin emits a warning but does not prevent oeio
    from loading.
    """
    from importlib.metadata import entry_points

    for ep in entry_points(group="oeio.plugins"):
        try:
            ep.load()
        except Exception as exc:
            warnings.warn(
                f"oeio: failed to load plugin '{ep.name}': {exc}",
                RuntimeWarning,
                stacklevel=2,
            )
```

- [ ] **Step 3: Call `_load_plugins()` at module init**

In `python/oeio/__init__.py`, add `_load_plugins()` after the existing init calls and before the `from .oeio import (...)` block. The init section should read:

```python
_ensure_library_compat()
_preload_shared_libs()
_preload_bundled_libs()
_check_openeye_version()
_load_plugins()

from .oeio import (
```

- [ ] **Step 4: Verify oeio still imports cleanly**

```bash
cd /Users/johnss51/Development/cpp/oeio
python -c "import oeio; print(oeio.__version__); print([f.name for f in oeio.formats()])"
```

Expected: prints `0.1.0` and a list containing `"OEChem"`. No warnings (no plugins installed yet).

- [ ] **Step 5: Commit**

```bash
cd /Users/johnss51/Development/cpp/oeio
git add python/oeio/__init__.py
git commit -m "feat: add entry-point plugin discovery for oeio.plugins group"
```

---

### Task 2: Add plugin discovery tests

**Files:**
- Create: `tests/python/test_plugin_discovery.py`

- [ ] **Step 1: Write plugin discovery tests**

Create `tests/python/test_plugin_discovery.py`:

```python
"""Tests for oeio entry-point plugin discovery."""

import warnings
from unittest.mock import patch, MagicMock

import pytest


class TestLoadPlugins:
    """Test _load_plugins() entry-point discovery."""

    def test_calls_entry_points_with_correct_group(self):
        """_load_plugins queries the 'oeio.plugins' group."""
        from oeio import _load_plugins

        with patch("oeio.entry_points", create=True) as mock_ep:
            mock_ep.return_value = []
            with patch("importlib.metadata.entry_points", mock_ep):
                _load_plugins()
            mock_ep.assert_called_once_with(group="oeio.plugins")

    def test_broken_plugin_warns_but_does_not_raise(self):
        """A plugin that raises on import emits a warning, not an exception."""
        from oeio import _load_plugins

        bad_ep = MagicMock()
        bad_ep.name = "broken_plugin"
        bad_ep.load.side_effect = ImportError("no such module")

        with patch("importlib.metadata.entry_points", return_value=[bad_ep]):
            with warnings.catch_warnings(record=True) as w:
                warnings.simplefilter("always")
                _load_plugins()
            assert len(w) == 1
            assert "broken_plugin" in str(w[0].message)
            assert issubclass(w[0].category, RuntimeWarning)

    def test_successful_plugin_loaded(self):
        """A valid entry point's load() method is called."""
        from oeio import _load_plugins

        good_ep = MagicMock()
        good_ep.name = "good_plugin"
        good_ep.load.return_value = MagicMock()

        with patch("importlib.metadata.entry_points", return_value=[good_ep]):
            _load_plugins()
        good_ep.load.assert_called_once()

    def test_formats_includes_oechem(self):
        """Sanity check: built-in OEChem handler is always present."""
        import oeio

        names = [f.name for f in oeio.formats()]
        assert "OEChem" in names
```

- [ ] **Step 2: Run tests to verify they pass**

```bash
cd /Users/johnss51/Development/cpp/oeio
python -m pytest tests/python/test_plugin_discovery.py -v
```

Expected: all 4 tests pass.

- [ ] **Step 3: Commit**

```bash
cd /Users/johnss51/Development/cpp/oeio
git add tests/python/test_plugin_discovery.py
git commit -m "test: add plugin discovery tests for oeio.plugins entry points"
```

---

## Part 2: oemaestro oeio Format Handler

All tasks in Part 2 are performed in `/Users/johnss51/Development/cpp/oemaestro`.

### Task 3: Create branch and add oeio to CMake

**Files:**
- Modify: `CMakeLists.txt`

- [ ] **Step 1: Create the feature branch**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git checkout master
git pull origin master
git checkout -b feat/oeio-integration
```

- [ ] **Step 2: Add oeio option and FetchContent**

In `CMakeLists.txt`, add the following after the existing `option()` declarations (after the `OEMAESTRO_USE_STABLE_ABI` option, around line 16):

```cmake
option(OEMAESTRO_BUILD_OEIO "Build oeio format handler plugin" ON)
```

Add the oeio FetchContent block after the maeparser FetchContent block and Boost `find_package` (after `target_include_directories(maeparser PUBLIC ${Boost_INCLUDE_DIRS})`). Disable oeio's own tests and Python bindings when fetched as a subdirectory:

```cmake
if(OEMAESTRO_BUILD_OEIO)
    set(OEIO_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    set(OEIO_BUILD_PYTHON OFF CACHE BOOL "" FORCE)
    set(OEIO_BUILD_BENCHMARKS OFF CACHE BOOL "" FORCE)

    FetchContent_Declare(
        oeio
        GIT_REPOSITORY https://github.com/scott-arne/oeio.git
        GIT_TAG origin/feat/entry-point-plugins
        GIT_SHALLOW TRUE
    )
    FetchContent_MakeAvailable(oeio)
endif()
```

- [ ] **Step 3: Conditionally add `oeio_handler.cpp` and link oeio**

In `CMakeLists.txt`, after the `set(OEMAESTRO_SOURCES ...)` block and `add_library(oemaestro ...)` line, add:

```cmake
if(OEMAESTRO_BUILD_OEIO AND TARGET oeio)
    target_sources(oemaestro PRIVATE src/oeio_handler.cpp)
    target_link_libraries(oemaestro PUBLIC oeio)
    target_compile_definitions(oemaestro PUBLIC OEMAESTRO_HAS_OEIO)
endif()
```

- [ ] **Step 4: Commit**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git add CMakeLists.txt
git commit -m "build: add oeio as optional FetchContent dependency"
```

---

### Task 4: Write failing C++ handler tests

**Files:**
- Create: `tests/cpp/test_oeio_handler.cpp`
- Modify: `tests/cpp/CMakeLists.txt`

- [ ] **Step 1: Write the test file**

Create `tests/cpp/test_oeio_handler.cpp`:

```cpp
#include <gtest/gtest.h>

#ifdef OEMAESTRO_HAS_OEIO
#include <oeio/oeio.h>
#include <oemaestro/Enums.h>
#include <oechem.h>

#include <any>
#include <filesystem>
#include <string>
#include <vector>

static const std::string DATA_DIR = TEST_DATA_DIR;

namespace {

class OeioHandlerTest : public ::testing::Test {
protected:
    void SetUp() override {
        tmp_dir_ = std::filesystem::temp_directory_path() / "oemaestro_oeio_test";
        std::filesystem::create_directories(tmp_dir_);
    }
    void TearDown() override {
        std::filesystem::remove_all(tmp_dir_);
    }
    std::filesystem::path tmp_dir_;
};

TEST_F(OeioHandlerTest, HandlerRegistered) {
    auto* handler = oeio::FormatRegistry::instance().lookup("test.mae");
    ASSERT_NE(handler, nullptr);
    auto info = handler->info();
    EXPECT_EQ(info.name, "Maestro");
}

TEST_F(OeioHandlerTest, InfoExtensions) {
    auto* handler = oeio::FormatRegistry::instance().lookup("test.mae");
    ASSERT_NE(handler, nullptr);
    auto info = handler->info();
    auto& exts = info.extensions;
    EXPECT_NE(std::find(exts.begin(), exts.end(), ".mae"), exts.end());
    EXPECT_NE(std::find(exts.begin(), exts.end(), ".mae.gz"), exts.end());
    EXPECT_NE(std::find(exts.begin(), exts.end(), ".maegz"), exts.end());
}

TEST_F(OeioHandlerTest, InfoCapabilities) {
    auto* handler = oeio::FormatRegistry::instance().lookup("test.mae");
    ASSERT_NE(handler, nullptr);
    auto info = handler->info();
    EXPECT_TRUE(info.supports_read);
    EXPECT_TRUE(info.supports_write);
    EXPECT_FALSE(info.supports_threaded_read);
    EXPECT_FALSE(info.supports_threaded_write);
}

TEST_F(OeioHandlerTest, ReadMae) {
    auto range = oeio::read(DATA_DIR + "/simple.mae");
    int count = 0;
    for (auto& mol : range) {
        EXPECT_GT(mol.NumAtoms(), 0u);
        count++;
    }
    EXPECT_EQ(count, 1);
}

TEST_F(OeioHandlerTest, ReadMaeGz) {
    auto range = oeio::read(DATA_DIR + "/simple.mae.gz");
    int count = 0;
    for (auto& mol : range) {
        EXPECT_GT(mol.NumAtoms(), 0u);
        count++;
    }
    EXPECT_EQ(count, 1);
}

TEST_F(OeioHandlerTest, ReadMulti) {
    auto range = oeio::read(DATA_DIR + "/multi.mae");
    int count = 0;
    for (auto& mol : range) {
        count++;
    }
    EXPECT_EQ(count, 2);
}

TEST_F(OeioHandlerTest, ReadMaeGzLookup) {
    auto* handler = oeio::FormatRegistry::instance().lookup("input.mae.gz");
    ASSERT_NE(handler, nullptr);
    EXPECT_EQ(handler->info().name, "Maestro");
}

TEST_F(OeioHandlerTest, ReadMaegzLookup) {
    auto* handler = oeio::FormatRegistry::instance().lookup("input.maegz");
    ASSERT_NE(handler, nullptr);
    EXPECT_EQ(handler->info().name, "Maestro");
}

TEST_F(OeioHandlerTest, WriteAndReadBack) {
    auto out_path = (tmp_dir_ / "roundtrip.mae").string();

    {
        auto writer = oeio::write(out_path);
        OEChem::OEGraphMol mol;
        auto* c = mol.NewAtom(6);
        auto* o = mol.NewAtom(8);
        mol.NewBond(c, o, 2);
        float coords[] = {0.0f, 0.0f, 0.0f, 1.2f, 0.0f, 0.0f};
        mol.SetCoords(coords);
        mol.SetTitle("C=O");
        writer.add(mol);
        writer.close();
    }

    auto range = oeio::read(out_path);
    int count = 0;
    for (auto& mol : range) {
        EXPECT_EQ(std::string(mol.GetTitle()), "C=O");
        EXPECT_EQ(mol.NumAtoms(), 2u);
        count++;
    }
    EXPECT_EQ(count, 1);
}

TEST_F(OeioHandlerTest, WriteGz) {
    auto out_path = (tmp_dir_ / "roundtrip.mae.gz").string();

    {
        auto writer = oeio::write(out_path);
        OEChem::OEGraphMol mol;
        mol.NewAtom(6);
        mol.SetTitle("gzip_test");
        writer.add(mol);
        writer.close();
    }

    auto range = oeio::read(out_path);
    int count = 0;
    for (auto& mol : range) {
        EXPECT_EQ(std::string(mol.GetTitle()), "gzip_test");
        count++;
    }
    EXPECT_EQ(count, 1);
}

TEST_F(OeioHandlerTest, CustomReaderConfig) {
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.SetTags(OEMaestro::TAG_NAME);
    cfg.SetPerception(OEMaestro::PERCEPTION_NONE);
    cfg.SetNumThreads(1);

    auto range = oeio::read(DATA_DIR + "/simple.mae", std::any(cfg));
    int count = 0;
    for (auto& mol : range) {
        EXPECT_GT(mol.NumAtoms(), 0u);
        count++;
    }
    EXPECT_EQ(count, 1);
}

TEST_F(OeioHandlerTest, BadConfigFallsBackToDefaults) {
    std::any bad_config = std::string("not a config struct");
    auto range = oeio::read(DATA_DIR + "/simple.mae", bad_config);
    int count = 0;
    for (auto& mol : range) {
        EXPECT_GT(mol.NumAtoms(), 0u);
        count++;
    }
    EXPECT_EQ(count, 1);
}

TEST_F(OeioHandlerTest, ReadIntoOEMolBase) {
    auto* handler = oeio::FormatRegistry::instance().lookup("test.mae");
    ASSERT_NE(handler, nullptr);
    auto source = handler->make_reader(DATA_DIR + "/simple.mae", std::any{});
    ASSERT_NE(source, nullptr);

    OEChem::OEGraphMol container;
    OEChem::OEMolBase& mol_base = container;
    int count = 0;
    while (source->next(mol_base)) {
        EXPECT_GT(mol_base.NumAtoms(), 0u);
        count++;
        container.Clear();
    }
    EXPECT_EQ(count, 1);
}

}  // namespace

#endif  // OEMAESTRO_HAS_OEIO
```

- [ ] **Step 2: Add the test to CMakeLists.txt**

In `tests/cpp/CMakeLists.txt`, add `test_oeio_handler.cpp` to the `add_executable` source list:

```cmake
add_executable(oemaestro_tests
    test_main.cpp
    test_maestro_mol.cpp
    test_maestro_reader.cpp
    test_mol_converter.cpp
    test_oemaestro_reader.cpp
    test_residue_classifier.cpp
    test_bounded_queue.cpp
    test_design_unit_reader.cpp
    test_threaded_reader.cpp
    test_maestro_tag_converter.cpp
    test_maestro_writer.cpp
    test_oemaestro_writer.cpp
    test_oe_write_maestro.cpp
    test_oeio_handler.cpp
)
```

Also add oeio to the link libraries conditionally. Replace the `target_link_libraries` block:

```cmake
target_link_libraries(oemaestro_tests
    PRIVATE
        oemaestro
        GTest::gtest
        maeparser
)

if(OEMAESTRO_BUILD_OEIO AND TARGET oeio)
    target_link_libraries(oemaestro_tests PRIVATE oeio)
endif()
```

- [ ] **Step 3: Run cmake configure to verify the test file is picked up (expect compile error since handler doesn't exist yet)**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --preset default 2>&1 | tail -5
cmake --build build/ --target oemaestro_tests 2>&1 | tail -20
```

Expected: compile error — `src/oeio_handler.cpp` not found. This confirms the build system is correctly trying to include it.

- [ ] **Step 4: Commit the failing test**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git add tests/cpp/test_oeio_handler.cpp tests/cpp/CMakeLists.txt
git commit -m "test: add failing C++ tests for oeio Maestro handler"
```

---

### Task 5: Implement the oeio handler

**Files:**
- Create: `src/oeio_handler.cpp`

- [ ] **Step 1: Write the handler implementation**

Create `src/oeio_handler.cpp`. Uses `std::optional` for the reader/writer members since `OEMaestroReader` and `OEMaestroWriter` have no default constructor (they require a path):

```cpp
/// \file oeio_handler.cpp
/// \brief oeio format handler plugin for Schrodinger Maestro files.

#include <oeio/format_handler.h>
#include <oeio/format_registry.h>

#include "oemaestro/OEMaestroReader.h"
#include "oemaestro/OEMaestroWriter.h"
#include "oemaestro/Enums.h"

#include <oechem.h>
#include <oesystem.h>

#include <optional>

namespace {

class MaestroMolSource : public oeio::MolSource {
public:
    MaestroMolSource(const std::string& path, const std::any& config) {
        OEMaestro::OEMaestroReaderConfig cfg;
        if (config.has_value()) {
            try {
                cfg = std::any_cast<OEMaestro::OEMaestroReaderConfig>(config);
            } catch (const std::bad_any_cast&) {
                OESystem::OEThrow.Warning(
                    "oeio: Maestro reader received unexpected config type; "
                    "using defaults");
            }
        }
        reader_.emplace(path, cfg);
    }

    bool next(OEChem::OEGraphMol& mol) override {
        mol.Clear();
        return reader_->Read(mol);
    }

    bool next(OEChem::OEMolBase& mol) override {
        mol.Clear();
        return reader_->Read(mol);
    }

private:
    std::optional<OEMaestro::OEMaestroReader> reader_;
};

class MaestroMolSink : public oeio::MolSink {
public:
    MaestroMolSink(const std::string& path, const std::any& config) {
        OEMaestro::OEMaestroWriterConfig cfg;
        if (config.has_value()) {
            try {
                cfg = std::any_cast<OEMaestro::OEMaestroWriterConfig>(config);
            } catch (const std::bad_any_cast&) {
                OESystem::OEThrow.Warning(
                    "oeio: Maestro writer received unexpected config type; "
                    "using defaults");
            }
        }
        writer_.emplace(path, cfg);
    }

    bool write(const OEChem::OEMolBase& mol) override {
        return writer_->Write(mol);
    }

    void close() override {
        writer_->Close();
    }

private:
    std::optional<OEMaestro::OEMaestroWriter> writer_;
};

class MaestroFormatHandler : public oeio::FormatHandler {
public:
    oeio::FormatInfo info() const override {
        return {
            "Maestro",
            {".mae.gz", ".maegz", ".mae"},
            "Schrodinger Maestro format",
            true,   // supports_read
            true,   // supports_write
            false,  // supports_threaded_read
            false   // supports_threaded_write
        };
    }

    std::unique_ptr<oeio::MolSource> make_reader(
        const std::string& path, const std::any& config) const override
    {
        return std::make_unique<MaestroMolSource>(path, config);
    }

    std::unique_ptr<oeio::MolSink> make_writer(
        const std::string& path, const std::any& config) const override
    {
        return std::make_unique<MaestroMolSink>(path, config);
    }
};

}  // namespace

OEIO_REGISTER_FORMAT(MaestroFormatHandler)
```

- [ ] **Step 2: Build**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --preset default
cmake --build build/
```

Expected: build succeeds.

- [ ] **Step 3: Run the oeio handler tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
ctest --test-dir build/ -R OeioHandler -V
```

Expected: all `OeioHandlerTest.*` tests pass.

- [ ] **Step 4: Run the full test suite to check for regressions**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
ctest --test-dir build/ -V
```

Expected: all existing tests still pass alongside the new ones.

- [ ] **Step 5: Commit**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git add src/oeio_handler.cpp
git commit -m "feat: add oeio format handler for Maestro files"
```

---

### Task 6: Add Python entry point and oeio dependency

**Files:**
- Modify: `pyproject.toml`

- [ ] **Step 1: Add oeio to Python dependencies**

In `pyproject.toml`, update the `dependencies` list to include oeio:

```toml
dependencies = ["openeye-toolkits>=2025.2", "rich-click>=1.7", "oeio>=0.1.0"]
```

- [ ] **Step 2: Add the entry-point declaration**

In `pyproject.toml`, add after the `[project.scripts]` section:

```toml
[project.entry-points."oeio.plugins"]
oemaestro = "oemaestro"
```

- [ ] **Step 3: Commit**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git add pyproject.toml
git commit -m "build: add oeio entry point and dependency"
```

---

### Task 7: Write Python integration tests

**Files:**
- Create: `tests/python/test_oeio_integration.py`

- [ ] **Step 1: Write the integration test file**

Create `tests/python/test_oeio_integration.py`:

```python
"""Tests for oemaestro oeio plugin integration."""

import pytest

oeio = pytest.importorskip("oeio", reason="oeio not installed")
oechem = pytest.importorskip("openeye.oechem", reason="OpenEye Toolkits not installed")


DATA_DIR = str(
    __import__("pathlib").Path(__file__).resolve().parent.parent / "data"
)


class TestPluginDiscovery:
    """Verify the oemaestro plugin is discovered by oeio."""

    def test_maestro_in_formats(self):
        """oeio.formats() includes 'Maestro' after oemaestro is loaded."""
        import oemaestro  # noqa: F401 - trigger handler registration

        names = [f.name for f in oeio.formats()]
        assert "Maestro" in names

    def test_maestro_format_info(self):
        """Maestro FormatInfo has correct extensions."""
        import oemaestro  # noqa: F401

        for fmt in oeio.formats():
            if fmt.name == "Maestro":
                assert ".mae" in fmt.extensions
                assert ".mae.gz" in fmt.extensions
                assert ".maegz" in fmt.extensions
                assert fmt.supports_read is True
                assert fmt.supports_write is True
                return
        pytest.fail("Maestro format not found in oeio.formats()")


class TestReadViaMaestro:
    """Test reading Maestro files through oeio."""

    def test_read_mae(self):
        """oeio.read() handles .mae files."""
        import oemaestro  # noqa: F401

        mols = list(oeio.read(f"{DATA_DIR}/simple.mae"))
        assert len(mols) == 1
        assert mols[0].NumAtoms() == 9

    def test_read_mae_gz(self):
        """oeio.read() handles .mae.gz files."""
        import oemaestro  # noqa: F401

        mols = list(oeio.read(f"{DATA_DIR}/simple.mae.gz"))
        assert len(mols) == 1
        assert mols[0].NumAtoms() == 9

    def test_read_multi(self):
        """oeio.read() reads multiple molecules from .mae."""
        import oemaestro  # noqa: F401

        mols = list(oeio.read(f"{DATA_DIR}/multi.mae"))
        assert len(mols) == 2

    def test_read_returns_oegraphmol(self):
        """Molecules returned by oeio.read are OEGraphMol instances."""
        import oemaestro  # noqa: F401

        for mol in oeio.read(f"{DATA_DIR}/simple.mae"):
            assert isinstance(mol, oechem.OEGraphMol)


class TestWriteViaMaestro:
    """Test writing Maestro files through oeio."""

    def test_write_roundtrip(self, tmp_path):
        """Write .mae via oeio, read back, verify."""
        import oemaestro  # noqa: F401

        out_path = str(tmp_path / "output.mae")
        with oeio.write(out_path) as writer:
            for mol in oeio.read(f"{DATA_DIR}/simple.mae"):
                writer.add(mol)

        mols = list(oeio.read(out_path))
        assert len(mols) == 1
        assert mols[0].NumAtoms() == 9

    def test_write_gz_roundtrip(self, tmp_path):
        """Write .mae.gz via oeio, read back, verify."""
        import oemaestro  # noqa: F401

        out_path = str(tmp_path / "output.mae.gz")
        with oeio.write(out_path) as writer:
            for mol in oeio.read(f"{DATA_DIR}/simple.mae"):
                writer.add(mol)

        mols = list(oeio.read(out_path))
        assert len(mols) == 1
```

- [ ] **Step 2: Run the integration tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
python -m pytest tests/python/test_oeio_integration.py -v
```

Expected: all tests pass (assuming both oemaestro and oeio are installed in the environment in development mode).

- [ ] **Step 3: Commit**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git add tests/python/test_oeio_integration.py
git commit -m "test: add Python integration tests for oeio Maestro plugin"
```

---

### Task 8: Final verification

- [ ] **Step 1: Run the full C++ test suite**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --build build/
ctest --test-dir build/ -V
```

Expected: all tests pass, including the new `OeioHandlerTest.*` tests.

- [ ] **Step 2: Run the full Python test suite**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
python -m pytest tests/python/ -v
```

Expected: all tests pass, including `test_oeio_integration.py`.

- [ ] **Step 3: Run oeio's test suite to confirm no regressions**

```bash
cd /Users/johnss51/Development/cpp/oeio
python -m pytest tests/python/ -v
```

Expected: all oeio tests pass, including `test_plugin_discovery.py`.

- [ ] **Step 4: Verify end-to-end in a Python REPL**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
python -c "
import oeio
names = [f.name for f in oeio.formats()]
print('Registered formats:', names)
assert 'Maestro' in names, 'Maestro not registered!'
mols = list(oeio.read('tests/data/simple.mae'))
print(f'Read {len(mols)} molecule(s), {mols[0].NumAtoms()} atoms')
print('All checks passed.')
"
```

Expected: prints registered formats including `Maestro`, reads 1 molecule with 9 atoms.
