# oeio Integration Design

**Date:** 2026-04-23
**Scope:** Two branches across two repositories

## Overview

Integrate oemaestro with oeio so that Maestro files (`.mae`, `.mae.gz`, `.maegz`) are
readable and writable through oeio's unified `read()` / `write()` API. This involves:

1. Adding entry-point plugin discovery to oeio (`feat/entry-point-plugins` branch)
2. Implementing a Maestro format handler in oemaestro (`feat/oeio-integration` branch)

## Architecture

### Dependency Direction

```
oemaestro ──depends-on──> oeio
oeio ──knows-nothing-about──> oemaestro
```

oemaestro is an oeio plugin. oeio discovers it at Python import time via
`importlib.metadata` entry points. At C++ level, the handler self-registers via
`OEIO_REGISTER_FORMAT` when the shared library loads.

### Integration Pattern

oemaestro provides a single source file (`src/oeio_handler.cpp`) containing:

- `MaestroMolSource` -- wraps `OEMaestroReader`, implements `oeio::MolSource`
- `MaestroMolSink` -- wraps `OEMaestroWriter`, implements `oeio::MolSink`
- `MaestroFormatHandler` -- factory implementing `oeio::FormatHandler`
- `OEIO_REGISTER_FORMAT(MaestroFormatHandler)` -- static registration

All adapter classes live in an anonymous namespace. No new public headers.

## Part 1: oeio Entry-Point Plugin Discovery

**Repository:** `/Users/johnss51/Development/cpp/oeio`
**Branch:** `feat/entry-point-plugins`

### Changes to `python/oeio/__init__.py`

Add a `_load_plugins()` function called at module init time (after oeio's own
initialization is complete):

1. Call `importlib.metadata.entry_points(group="oeio.plugins")`
2. Iterate each entry point and call `entry_point.load()` to import the plugin module
3. Catch and warn (via `warnings.warn`) on `ImportError` or `Exception` per plugin --
   a broken plugin must not take down oeio
4. Runs eagerly at import time

No C++ changes required. The existing `FormatRegistry` singleton is thread-safe and
supports dynamic handler registration at any time.

### Testing

`tests/python/test_plugin_discovery.py`:

- Verify `_load_plugins()` calls `importlib.metadata.entry_points` with group `"oeio.plugins"`
- Verify a broken plugin emits a warning but does not raise
- Verify `oeio.formats()` returns at least the built-in OEChem formats (sanity check)

## Part 2: oemaestro oeio Handler

**Repository:** `/Users/johnss51/Development/cpp/oemaestro`
**Branch:** `feat/oeio-integration`

### New File: `src/oeio_handler.cpp`

#### MaestroMolSource (implements `oeio::MolSource`)

- Constructor takes `const std::string& path` and `const std::any& config`
- Creates an `OEMaestroReader` internally
- If `config.has_value()`, attempts `std::any_cast<OEMaestroReaderConfig>`;
  on `std::bad_any_cast`, logs a warning and falls back to defaults
- `next(OEGraphMol&)` and `next(OEMolBase&)` delegate to `OEMaestroReader::Read(OEMolBase&)`

#### MaestroMolSink (implements `oeio::MolSink`)

- Constructor takes `const std::string& path` and `const std::any& config`
- Creates an `OEMaestroWriter` internally
- If `config.has_value()`, attempts `std::any_cast<OEMaestroWriterConfig>`;
  on `std::bad_any_cast`, logs a warning and falls back to defaults
- `write(const OEMolBase&)` delegates to `OEMaestroWriter::Write()`
- `close()` delegates to `OEMaestroWriter::Close()`

#### MaestroFormatHandler (implements `oeio::FormatHandler`)

`info()` returns:

| Field | Value |
|-------|-------|
| name | `"Maestro"` |
| extensions | `{".mae.gz", ".maegz", ".mae"}` |
| description | `"Schrodinger Maestro format"` |
| supports_read | `true` |
| supports_write | `true` |
| supports_threaded_read | `false` |
| supports_threaded_write | `false` |

Compound extensions listed first for longest-match semantics in the registry.

`make_reader()` returns `std::make_unique<MaestroMolSource>(path, config)`.
`make_writer()` returns `std::make_unique<MaestroMolSink>(path, config)`.

#### Registration

```cpp
OEIO_REGISTER_FORMAT(MaestroFormatHandler)
```

### Configuration Pass-Through

The handler reuses oemaestro's existing config structs (`OEMaestroReaderConfig`,
`OEMaestroWriterConfig`) via `std::any`. oeio never sees these types at compile time.
Users who want custom config include oemaestro headers directly:

```cpp
OEMaestroReaderConfig cfg;
cfg.num_threads = 4;
cfg.tags = TAG_NAME;
auto range = oeio::read("input.mae", cfg);
```

### CMake Changes

In `CMakeLists.txt`:

- Add `option(OEMAESTRO_BUILD_OEIO "Build oeio format handler plugin" ON)`
- Add FetchContent block for oeio, gated behind `OEMAESTRO_BUILD_OEIO`:
  - Set `OEIO_BUILD_TESTS OFF` and `OEIO_BUILD_PYTHON OFF` before `FetchContent_MakeAvailable`
  - oeio shares the existing OpenEye toolkits found via cmake-openeye
- Conditionally add `src/oeio_handler.cpp` to the oemaestro library sources
- Link `oeio` as a PUBLIC dependency of the oemaestro target
- Define `OEMAESTRO_HAS_OEIO` compile definition

### Python Entry Point

In `pyproject.toml`:

```toml
[project.entry-points."oeio.plugins"]
oemaestro = "oemaestro"
```

Add `oeio>=0.1.0` to the Python dependencies list.

When `import oeio` runs, it discovers the `oemaestro` entry point, imports the
`oemaestro` package, which loads the SWIG module, which fires `OEIO_REGISTER_FORMAT`.

### Testing

#### C++ Tests: `tests/cpp/test_oeio_handler.cpp`

- Handler `info()` returns correct name, extensions, capabilities
- `make_reader()` with `.mae` file -- read molecules, verify atom/bond counts match
  direct `OEMaestroReader` results
- `make_reader()` with `.mae.gz` file -- verify compressed reading
- `make_writer()` -- write molecules, read back, verify round-trip fidelity
- `make_reader()` with custom `OEMaestroReaderConfig` via `std::any` -- verify config
  is respected (e.g., tag formatting)
- `make_reader()` with bad `std::any` type -- verify graceful fallback to defaults

#### Python Tests: `tests/python/test_oeio_integration.py`

- `import oeio` with oemaestro installed includes `"Maestro"` in `oeio.formats()`
- `oeio.read("file.mae")` returns molecules
- `oeio.read("file.mae.gz")` works
- `oeio.write("output.mae")` round-trip
- Importing oeio alone (without explicit `import oemaestro`) discovers the plugin
  via entry point

## File Summary

### oeio (`feat/entry-point-plugins`)

| File | Change |
|------|--------|
| `python/oeio/__init__.py` | Add `_load_plugins()` with entry-point discovery |
| `tests/python/test_plugin_discovery.py` | New: plugin discovery tests |

### oemaestro (`feat/oeio-integration`)

| File | Change |
|------|--------|
| `src/oeio_handler.cpp` | New: MolSource, MolSink, FormatHandler, registration |
| `CMakeLists.txt` | Add oeio option, FetchContent, conditional compilation |
| `pyproject.toml` | Add entry point, add oeio dependency |
| `tests/cpp/test_oeio_handler.cpp` | New: C++ handler tests |
| `tests/python/test_oeio_integration.py` | New: Python integration tests |
