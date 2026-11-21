# oemaestro Design Specification

**Date:** 2026-03-23
**Status:** Draft
**Version:** 0.1.0

## Overview

oemaestro is a C++17/SWIG library for parsing Schrödinger Maestro format files
(`.mae`, `.mae.gz`, `.maegz`) into native OpenEye molecules. It uses a three-layer
architecture with an intermediate representation to cleanly separate parsing from
molecule construction, enabling future extensibility (e.g., Maestro writing).

The parsing engine is Schrödinger's own
[maeparser](https://github.com/schrodinger/maeparser) library. oemaestro
translates maeparser's output into fully-perceived OpenEye `OEMol` objects with
proper residue information, data tags, and configurable perception.

## Project Structure

The project mirrors the layout and infrastructure of
[oeselect](https://github.com/scott-arne/oeselect).

```
oemaestro/
├── CMakeLists.txt
├── CMakePresets.json
├── pyproject.toml
├── LICENSE
├── .gitignore
├── include/
│   └── oemaestro/
│       ├── oemaestro.h              # Umbrella header
│       ├── Enums.h                  # OEMaestroTag, OEMaestroPerception
│       ├── MaestroMol.h             # Intermediate representation
│       ├── MaestroReader.h          # maeparser → MaestroMol (Layer 1)
│       ├── MolConverter.h           # MaestroMol → OEMolBase (Layer 2)
│       ├── OEMaestroReader.h        # High-level iterator (Layer 3)
│       ├── OEReadMaestro.h          # Free function overloads (Layer 3)
│       ├── StreamAdapter.h          # oeifstream → std::istream bridge
│       └── Error.h                  # Exception types
├── src/
│   ├── MaestroMol.cpp
│   ├── MaestroReader.cpp
│   ├── MolConverter.cpp
│   ├── OEMaestroReader.cpp
│   ├── OEReadMaestro.cpp
│   └── StreamAdapter.cpp
├── swig/
│   ├── CMakeLists.txt
│   └── oemaestro.i
├── python/
│   └── oemaestro/
│       └── __init__.py
├── scripts/
│   └── build_python.py
└── tests/
    ├── CMakeLists.txt
    ├── data/
    │   ├── simple.mae
    │   ├── multi.mae
    │   ├── conformers.mae
    │   ├── protein.mae
    │   └── simple.mae.gz
    ├── cpp/
    │   ├── test_main.cpp
    │   ├── test_maestro_reader.cpp
    │   ├── test_mol_converter.cpp
    │   └── test_oemaestro_reader.cpp
    └── python/
        └── test_oemaestro.py
```

## Architecture

### Three-Layer Design

```
┌─────────────────────────────────────────────────────────┐
│  Layer 3: Public API                                    │
│  OEMaestroReader / OEReadMaestro                        │
│  - Conformer grouping (conf tests)                      │
│  - Iterator support (C++ range-for, Python __iter__)    │
│  - oeifstream support via StreamAdapter                 │
│  - Configuration (tags, perception, conf test)          │
├─────────────────────────────────────────────────────────┤
│  Layer 2: MolConverter                                  │
│  MaestroMol → OEMolBase                                 │
│  - Atom/bond construction                               │
│  - OEResidue population                                 │
│  - Data tag formatting (OEMaestroTag bitmask)           │
│  - Perception pipeline (OEMaestroPerception bitmask)    │
├─────────────────────────────────────────────────────────┤
│  Layer 1: MaestroReader                                 │
│  maeparser → MaestroMol                                 │
│  - CT block parsing (f_m_ct only)                       │
│  - Structural property classification                   │
│  - Property key preservation                            │
├─────────────────────────────────────────────────────────┤
│  maeparser (Schrödinger)                                │
│  - Maestro format parsing                               │
│  - Gzip decompression (Boost.Iostreams)                 │
└─────────────────────────────────────────────────────────┘
```

The high-level API (`OEMaestroReader`, `OEReadMaestro`) does not expose
`MaestroMol` to users. The low-level API (`MaestroMol`, `MaestroReader`,
`MolConverter`) is available in public headers for power users and debugging.

## Enums and Configuration

### OEMaestroTag

Bitmask controlling which parts of the Maestro property key (`t_o_d` format)
appear in data tag names stored on the molecule.

```cpp
namespace OEMaestro {

enum OEMaestroTag : unsigned int {
    TAG_NONE  = 0x0,   ///< Skip data tags entirely
    TAG_TYPE  = 0x1,   ///< Type prefix (r, i, s, b)
    TAG_OWNER = 0x2,   ///< Owner (m, user, glide, etc.)
    TAG_NAME  = 0x4,   ///< Data name
    TAG_ALL   = TAG_TYPE | TAG_OWNER | TAG_NAME  ///< Default: full key
};

} // namespace OEMaestro
```

**Examples** for the Maestro key `r_m_pdb_tfactor`:

| Bitmask                       | Result            |
|-------------------------------|-------------------|
| `TAG_ALL`                     | `r_m_pdb_tfactor` |
| `TAG_OWNER \| TAG_NAME`      | `m_pdb_tfactor`   |
| `TAG_NAME`                    | `pdb_tfactor`     |
| `TAG_TYPE \| TAG_NAME`       | `r_pdb_tfactor`   |
| `TAG_NONE`                    | *(no tag stored)* |

Components are joined with `_` separators.

### OEMaestroPerception

Bitmask controlling post-parse molecule perception. Steps always execute in the
order listed, regardless of which bits are set. Steps not in the mask are skipped.

```cpp
namespace OEMaestro {

enum OEMaestroPerception : unsigned int {
    PERCEPTION_NONE               = 0x0,
    PERCEPTION_CONNECTIVITY       = 0x1,   ///< OEDetermineConnectivity
    PERCEPTION_RINGS              = 0x2,   ///< OEFindRingAtomsAndBonds
    PERCEPTION_BOND_ORDERS        = 0x4,   ///< OEPerceiveBondOrders
    PERCEPTION_IMPLICIT_HYDROGENS = 0x8,   ///< OEAssignImplicitHydrogens
    PERCEPTION_FORMAL_CHARGES     = 0x10,  ///< OEAssignFormalCharges
    PERCEPTION_ALL                = PERCEPTION_CONNECTIVITY
                                  | PERCEPTION_RINGS
                                  | PERCEPTION_BOND_ORDERS
                                  | PERCEPTION_IMPLICIT_HYDROGENS
                                  | PERCEPTION_FORMAL_CHARGES  ///< Default
};

} // namespace OEMaestro
```

**Perception order** (fixed):

1. `OEDetermineConnectivity(mol)`
2. `OEFindRingAtomsAndBonds(mol)`
3. `OEPerceiveBondOrders(mol)`
4. `OEAssignImplicitHydrogens(mol)`
5. `OEAssignFormalCharges(mol)`

Both enums support bitwise operators (`|`, `&`, `^`, `~`).

### OEMaestroReaderConfig

```cpp
namespace OEMaestro {

struct OEMaestroReaderConfig {
    OEMaestroTag tags = TAG_ALL;
    OEMaestroPerception perception = PERCEPTION_ALL;
};

} // namespace OEMaestro
```

## Error Handling

### Exception Types

```cpp
namespace OEMaestro {

/// Base exception for oemaestro errors.
class OEMaestroError : public std::runtime_error {
public:
    explicit OEMaestroError(const std::string& message);
};

/// Thrown when a Maestro file cannot be opened or is malformed.
class MaestroParseError : public OEMaestroError {
public:
    explicit MaestroParseError(const std::string& message);
};

/// Thrown when molecule conversion fails (e.g., invalid bond indices).
class MaestroConvertError : public OEMaestroError {
public:
    explicit MaestroConvertError(const std::string& message);
};

} // namespace OEMaestro
```

### Error Propagation Strategy

- **File not found / cannot open:** `OEMaestroReader` and `MaestroReader`
  constructors throw `MaestroParseError`.
- **Malformed `.mae` data:** `MaestroReader::Read()` throws
  `MaestroParseError` (propagated from maeparser exceptions).
- **End of stream:** `MaestroReader::Read()` and `OEMaestroReader::Read()`
  return `false` (not an error).
- **Invalid conversion** (e.g., bond references non-existent atom index):
  `MolConverter::Convert()` throws `MaestroConvertError`.
- **I/O errors in StreamAdapter:** Propagated as `MaestroParseError`.

## Intermediate Representation

### MaestroMol

```cpp
namespace OEMaestro {

struct MaestroAtom {
    int atomic_number = 0;
    double x = 0.0, y = 0.0, z = 0.0;
    int formal_charge = 0;
    std::string atom_name;           // default: ""
    std::string residue_name;        // default: ""
    int residue_number = 0;
    std::string chain_id;            // default: ""
    std::string insert_code;         // default: ""
    double bfactor = 0.0;
    double occupancy = 1.0;
    std::map<std::string, std::string> properties;  ///< Non-structural (full mae key → value)
};

struct MaestroBond {
    int atom1_index;   ///< 0-based index into MaestroMol::atoms
    int atom2_index;   ///< 0-based index into MaestroMol::atoms
    int order;
};

struct MaestroMol {
    std::string title;
    std::vector<MaestroAtom> atoms;
    std::vector<MaestroBond> bonds;
    std::map<std::string, std::string> ct_properties;  ///< CT-level data tags

    size_t NumAtoms() const;
    size_t NumBonds() const;
    std::string ToString() const;  ///< Human-readable dump for debugging
};

} // namespace OEMaestro
```

**Structural property classification:** The following Maestro keys are mapped to
explicit `MaestroAtom` fields and excluded from the `properties` map:

| Maestro Key                | MaestroAtom Field |
|----------------------------|-------------------|
| `r_m_x_coord`             | `x`               |
| `r_m_y_coord`             | `y`               |
| `r_m_z_coord`             | `z`               |
| `i_m_atomic_number`       | `atomic_number`   |
| `i_m_formal_charge`       | `formal_charge`   |
| `s_m_pdb_atom_name`       | `atom_name`       |
| `s_m_pdb_residue_name`    | `residue_name`    |
| `i_m_residue_number`      | `residue_number`  |
| `s_m_chain_name`          | `chain_id`        |
| `s_m_pdb_insertion_code`  | `insert_code`     |
| `r_m_pdb_tfactor`         | `bfactor`         |
| `r_m_pdb_occupancy`       | `occupancy`       |

The classification uses a static lookup table.

## Layer 1: MaestroReader

```cpp
namespace OEMaestro {

class MaestroReader {
public:
    explicit MaestroReader(const std::string& filename);
    explicit MaestroReader(std::shared_ptr<std::istream> stream);

    bool Read(MaestroMol& mol);

    ~MaestroReader();

private:
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};

} // namespace OEMaestro
```

`Impl` wraps maeparser's `mae::Reader`. On each `Read()`:

1. Get next `mae::Block` (CT block) from maeparser
2. Only process `f_m_ct` blocks; skip all other block types
3. Extract atom block (`m_atom`): iterate indexed properties, classify each as
   structural (→ `MaestroAtom` field) or non-structural (→ `properties` map)
4. Extract bond block (`m_bond`): populate `MaestroBond` from `i_m_from`,
   `i_m_to`, `i_m_order`. **Convert Maestro 1-based indices to 0-based** by
   subtracting 1 from `i_m_from` and `i_m_to`.
5. CT-level properties → `MaestroMol::ct_properties`
6. Title from `s_m_title`, falling back to `s_m_entry_name`

maeparser handles `.mae.gz`/`.maegz` decompression natively via Boost.Iostreams
when constructed from a filename.

## Layer 2: MolConverter

```cpp
namespace OEMaestro {

class MolConverter {
public:
    explicit MolConverter(OEMaestroTag tags = TAG_ALL,
                          OEMaestroPerception perception = PERCEPTION_ALL);

    bool Convert(const MaestroMol& maestro_mol, OEChem::OEMolBase& mol) const;

    void SetTagFormat(OEMaestroTag tags);
    void SetPerception(OEMaestroPerception perception);
    OEMaestroTag GetTagFormat() const;
    OEMaestroPerception GetPerception() const;

private:
    OEMaestroTag tags_;
    OEMaestroPerception perception_;

    void ConvertAtom(const MaestroAtom& src, OEChem::OEAtomBase& dst) const;
    void ConvertBond(const MaestroBond& src, OEChem::OEMolBase& mol) const;
    void ApplyDataTags(const MaestroMol& src, OEChem::OEMolBase& mol) const;
    std::string FormatTagName(const std::string& maestro_key) const;
    void RunPerception(OEChem::OEMolBase& mol) const;
};

} // namespace OEMaestro
```

### Convert() Flow

1. `mol.Clear()`
2. `mol.SetTitle(maestro_mol.title)`
3. For each `MaestroAtom`: `mol.NewAtom()` → `ConvertAtom()`:
   - `SetAtomicNum(atomic_number)`
   - `SetCoords(x, y, z)`
   - `SetFormalCharge(formal_charge)`
   - `SetName(atom_name)`
   - Populate `OEResidue` with residue_name, residue_number, chain_id,
     insert_code, bfactor, occupancy → `OEAtomSetResidue`
4. For each `MaestroBond`: `ConvertBond()` → `mol.NewBond()` with order
5. `ApplyDataTags()` (if `tags_ != TAG_NONE`):
   - CT-level `ct_properties` → `OESetSDData` on molecule
   - Per-atom `properties` → generic data on atoms
   - Keys formatted via `FormatTagName()` based on bitmask
6. `RunPerception()` — execute in fixed order, skip steps not in mask:
   - `PERCEPTION_CONNECTIVITY` → `OEDetermineConnectivity(mol)`
   - `PERCEPTION_RINGS` → `OEFindRingAtomsAndBonds(mol)`
   - `PERCEPTION_BOND_ORDERS` → `OEPerceiveBondOrders(mol)`
   - `PERCEPTION_IMPLICIT_HYDROGENS` → `OEAssignImplicitHydrogens(mol)`
   - `PERCEPTION_FORMAL_CHARGES` → `OEAssignFormalCharges(mol)`

### FormatTagName()

Parses the Maestro `t_o_d` key format (e.g., `r_m_pdb_tfactor` where `r` is
type, `m` is owner, `pdb_tfactor` is data name) and reconstructs from only the
components enabled in the bitmask, joined with `_`.

## Layer 3: Public API

### OEMaestroReader

```cpp
namespace OEMaestro {

class OEMaestroReader {
public:
    explicit OEMaestroReader(const std::string& filename,
                             OEMaestroReaderConfig config = {});
    explicit OEMaestroReader(oechem::oeifstream& ifs,
                             OEMaestroReaderConfig config = {});

    /// Takes ownership. Passing nullptr resets to OEDefaultConfTest.
    void SetConfTest(OEChem::OEConfTestBase* conf_test);
    void SetPerception(OEMaestroPerception perception);
    void SetTagFormat(OEMaestroTag tags);
    OEMaestroPerception GetPerception() const;
    OEMaestroTag GetTagFormat() const;
    OEMaestroReaderConfig GetConfig() const;

    bool Read(OEChem::OEMol& mol);

    class iterator;
    iterator begin();
    iterator end();

    ~OEMaestroReader();

private:
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};

} // namespace OEMaestro
```

### Impl Internals

```cpp
struct OEMaestroReader::Impl {
    MaestroReader reader_;
    MolConverter converter_;
    OEChem::OEConfTestBase* conf_test_;  // Owned, default OEDefaultConfTest
    OEChem::OEMol pending_mol_;          // Reused lookahead buffer
    bool has_pending_;
    MaestroMol maestro_buf_;             // Reused parse buffer
};
```

### Read(OEMol& mol) Logic

**Default conf test (OEDefaultConfTest — no grouping):**

1. Read next `MaestroMol` into `maestro_buf_` from `reader_`
2. `converter_.Convert(maestro_buf_, mol)` — writes directly into user's mol
3. Return success/failure

**Non-default conf test (conformer grouping):**

1. If `has_pending_`: assign `pending_mol_` into `mol`; else read + convert
   first CT into `mol`
2. Lookahead loop:
   a. Read next `MaestroMol` into `maestro_buf_`
   b. Convert into `pending_mol_` (cleared and reused, not allocated per-call)
   c. If `conf_test_->operator()` passes: `mol.NewConf(pending_mol_)`
   d. If fails: set `has_pending_ = true`, break
3. Return the grouped molecule

### oeifstream Support

`StreamAdapter` wraps `oechem::oeifstream` as a `std::streambuf`/`std::istream`:

- `underflow()` reads chunks from `oeifstream::read()` into an internal buffer
- Passed to `MaestroReader(std::istream&)` constructor
- oeifstream handles decompression transparently; maeparser receives plain-text
  Maestro data

**Decompression chain note:** When a user opens a `.mae.gz` file via
`oeifstream`, the OpenEye stream decompresses it before `StreamAdapter` reads it.
maeparser's `std::istream` constructor detects gzip magic bytes at the start of
the stream; since the data is already decompressed (plain text), no gzip magic
bytes are present and maeparser reads it as plain Maestro. This is safe for both
`.mae` and `.mae.gz` inputs via oeifstream. For filename-based construction,
maeparser handles decompression natively via Boost.Iostreams.

### Free Functions

```cpp
namespace OEMaestro {

// Iterator overloads — return OEMaestroReader (C++ only, NOT SWIG-exposed)
// OEMaestroReader is move-only (unique_ptr pimpl) which SWIG cannot return by
// value. Python users construct OEMaestroReader directly or use OEReadMaestro().
OEMaestroReader OEReadMaestro(const std::string& filename,
                               OEMaestroReaderConfig config = {});
OEMaestroReader OEReadMaestro(oechem::oeifstream& ifs,
                               OEMaestroReaderConfig config = {});

// Single-molecule overloads — read directly into user's mol, no temporaries
bool OEReadMaestro(const std::string& filename, OEChem::OEMolBase& mol,
                    OEMaestroReaderConfig config = {});
bool OEReadMaestro(oechem::oeifstream& ifs, OEChem::OEMolBase& mol,
                    OEMaestroReaderConfig config = {});

} // namespace OEMaestro
```

Single-molecule overloads construct `MaestroReader` + `MolConverter` internally
and convert directly into the user's mol reference — no temporary molecule
allocations.

The iterator-returning `OEReadMaestro` overloads are **not exposed through
SWIG** because `OEMaestroReader` is move-only (contains `unique_ptr`). In
Python, the equivalent functionality is provided by `OEReadMaestro()` in
`__init__.py` which constructs and returns a Python `OEMaestroReader` wrapper.

## Conformer Tests

`OEMaestroReader::SetConfTest()` accepts any OpenEye `OEConfTestBase`
subclass. The reader takes ownership of the pointer.

| Conf Test                  | Behavior                                                    |
|----------------------------|-------------------------------------------------------------|
| `OEDefaultConfTest`        | No grouping. Each CT → separate `OEMol`. (Default)         |
| `OEIsomericConfTest`       | Group if same graph, atom/bond properties, stereochemistry. Optional title match. |
| `OEOmegaConfTest`          | Like isomeric but ignores invertible nitrogen stereo.       |
| `OEAbsoluteConfTest`       | Group if same atoms/bonds/properties in order. Sets isomeric values to UNDEFINED. Optional title match. |
| `OEAbsCanonicalConfTest`   | Group if same absolute graph. Canonicalizes atom order. Sets isomeric values to UNDEFINED. |

## SWIG Bindings

### swig/CMakeLists.txt

Uses the `openeye_add_swig_module` function from cmake-openeye (same as
oeselect):

```cmake
include(OpenEyeSWIG)

openeye_add_swig_module(
    NAME oemaestro
    SWIG_FILE oemaestro.i
    LINK_LIBS oemaestro
    PYTHON_OUTPUT_DIR ${CMAKE_SOURCE_DIR}/python/oemaestro
    STABLE_ABI ${OEMAESTRO_USE_STABLE_ABI}
    SWIG_FLAGS "-doxygen"
    EXPECTED_LIB_VARS
        OECHEM_LIBRARY OESYSTEM_LIBRARY OEPLATFORM_LIBRARY
        OEMATH_LIBRARY OEZSTD_LIBRARY
    INIT_PY ${CMAKE_SOURCE_DIR}/python/oemaestro/__init__.py
)
```

### Typemaps

The SWIG interface uses the same cross-runtime pointer extraction pattern as
oeselect to avoid serialization/deserialization between Python and C++:

- `_SwigPyObjectCompat` struct for stable access to SWIG object pointers
- `isinstance` checks against `openeye.oechem.OEMolBase`, `OEMol`, `oeifstream`
- Direct `void*` extraction from `.this` attribute
- Typemaps for `OEChem::OEMolBase&`, `OEChem::OEMol&`,
  `oechem::oeifstream&`

**OEConfTestBase\* handling:** Rather than creating a complex SWIG typemap for
`OEConfTestBase*` with cross-runtime ownership transfer, `SetConfTest` is **not
directly SWIG-exposed**. Instead, the Python `OEMaestroReader` wrapper in
`__init__.py` provides `set_conf_test()` which accepts an OpenEye conf test
object. The wrapper extracts the pointer using the same `_SwigPyObjectCompat`
pattern, calls the C++ `SetConfTest` via a thin SWIG-exposed helper that takes
a `void*`, and manages Python reference counting to prevent double-free.
Alternatively, a convenience enum-based `SetConfTest(OEMaestroConfTest)` with
values like `DEFAULT`, `ISOMERIC`, `OMEGA`, `ABSOLUTE`, `ABS_CANONICAL` can be
exposed through SWIG directly, with the Python layer constructing the
appropriate OpenEye conf test object internally.

### Exception Handling

```swig
%exception {
    try {
        $action
    } catch (const OEMaestro::MaestroParseError& e) {
        SWIG_exception(SWIG_IOError, e.what());
    } catch (const OEMaestro::MaestroConvertError& e) {
        SWIG_exception(SWIG_ValueError, e.what());
    } catch (const OEMaestro::OEMaestroError& e) {
        SWIG_exception(SWIG_RuntimeError, e.what());
    } catch (const std::exception& e) {
        SWIG_exception(SWIG_RuntimeError, e.what());
    } catch (...) {
        SWIG_exception(SWIG_RuntimeError, "Unknown C++ exception");
    }
}
```

### Python API

```python
# python/oemaestro/__init__.py

class OEMaestroReader:
    """Iterator-based Maestro file reader producing OpenEye molecules."""

    def __init__(self, source, config=None, conf_test=None):
        ...

    def __iter__(self):
        return self

    def __next__(self):
        mol = oechem.OEMol()
        if not self._reader.Read(mol):
            raise StopIteration
        return mol

    # Setters/getters delegated to C++ reader
    def set_conf_test(self, conf_test): ...
    def set_perception(self, perception): ...
    def set_tag_format(self, tags): ...
    def get_perception(self): ...
    def get_tag_format(self): ...

def OEReadMaestro(source, mol=None, **kwargs):
    """Read Maestro file.

    If mol is provided, reads first/next molecule into it (returns bool).
    If mol is None, returns an OEMaestroReader iterator.
    """
    ...

# Low-level API exposed for debugging
from .oemaestro import MaestroMol, MaestroAtom, MaestroBond
```

**Note:** The full `__init__.py` will replicate oeselect's library compatibility
infrastructure (`_ensure_library_compat`, `_check_openeye_version`) for handling
shared OpenEye library version mismatches at runtime. The above shows only the
API-relevant portion; the compatibility boilerplate is identical to oeselect and
not repeated here.

## Build System

### CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.16)

if(POLICY CMP0144)
    cmake_policy(SET CMP0144 NEW)
endif()

project(oemaestro VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(OEMAESTRO_BUILD_TESTS "Build tests" ON)
option(OEMAESTRO_BUILD_PYTHON "Build Python bindings" ON)
option(OEMAESTRO_UNIVERSAL2 "Build universal2 binary for macOS" OFF)

if(APPLE AND OEMAESTRO_UNIVERSAL2)
    set(CMAKE_OSX_ARCHITECTURES "x86_64;arm64" CACHE STRING "Build architectures" FORCE)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum macOS version" FORCE)
endif()

include(FetchContent)

FetchContent_Declare(
    cmake_openeye
    GIT_REPOSITORY https://github.com/scott-arne/cmake-openeye.git
    GIT_TAG v1.0.0
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(cmake_openeye)
list(APPEND CMAKE_MODULE_PATH "${cmake_openeye_SOURCE_DIR}")

FetchContent_Declare(
    maeparser
    GIT_REPOSITORY https://github.com/schrodinger/maeparser.git
    GIT_TAG v1.3.2
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(maeparser)

if(OEMAESTRO_BUILD_PYTHON)
    find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
    find_package(SWIG 4.0)
endif()

if(OPENEYE_USE_SHARED)
    find_package(OpenEyePython REQUIRED)
endif()

find_package(OpenEye REQUIRED)

set(OEMAESTRO_SOURCES
    src/MaestroMol.cpp
    src/MaestroReader.cpp
    src/MolConverter.cpp
    src/OEMaestroReader.cpp
    src/OEReadMaestro.cpp
    src/StreamAdapter.cpp
)

add_library(oemaestro ${OEMAESTRO_SOURCES})
set_target_properties(oemaestro PROPERTIES POSITION_INDEPENDENT_CODE ON)

target_include_directories(oemaestro
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_link_libraries(oemaestro
    PUBLIC
        OpenEye::OEChem
    PRIVATE
        maeparser
)

if(OEMAESTRO_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

if(OEMAESTRO_BUILD_PYTHON AND SWIG_FOUND)
    add_subdirectory(swig)
endif()

install(TARGETS oemaestro
    EXPORT oemaestro-targets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
)
install(DIRECTORY include/oemaestro DESTINATION include)
install(EXPORT oemaestro-targets
    FILE OEMaestroTargets.cmake
    NAMESPACE OEMaestro::
    DESTINATION lib/cmake/oemaestro
)
```

### pyproject.toml

```toml
[build-system]
requires = ["scikit-build-core>=0.8", "swig>=4.0"]
build-backend = "scikit_build_core.build"

[project]
name = "oemaestro"
version = "0.1.0"
description = "Native Maestro format parser for OpenEye Toolkits"
license = "MIT"
license-files = ["LICENSE"]
authors = [
    {name = "Your Name", email = "your.email@example.com"}
]
keywords = ["chemistry", "maestro", "schrodinger", "openeye", "cheminformatics"]
classifiers = [
    "Development Status :: 3 - Alpha",
    "Intended Audience :: Science/Research",
    "Topic :: Scientific/Engineering :: Chemistry",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Programming Language :: Python :: 3.13",
]
requires-python = ">=3.10"
dependencies = ["openeye-toolkits>=2025.2"]

[project.optional-dependencies]
dev = ["pytest>=7.0"]

[tool.scikit-build]
cmake.version = ">=3.21"
cmake.build-type = "Release"
build.targets = ["oemaestro_python"]
build-dir = "build/{wheel_tag}"
wheel.install-dir = "."
wheel.py-api = "cp310"
wheel.exclude = ["**.pyc", "**/__pycache__", "*.a", "CMakeFiles/**"]
logging.level = "INFO"
strict-config = false

[tool.scikit-build.cmake.define]
OEMAESTRO_BUILD_TESTS = "OFF"
OEMAESTRO_BUILD_PYTHON = "ON"
OPENEYE_USE_SHARED = "ON"
OEMAESTRO_USE_STABLE_ABI = "ON"
OEMAESTRO_UNIVERSAL2 = "ON"

[tool.pytest.ini_options]
testpaths = ["tests/python"]
python_files = ["test_*.py"]
addopts = "-v"
```

## Testing

### C++ Tests (GoogleTest)

- **test_maestro_reader.cpp** — Layer 1: Parse sample `.mae` content into
  `MaestroMol`, verify atom counts, bond counts, property extraction, structural
  field classification, title extraction
- **test_mol_converter.cpp** — Layer 2: Construct `MaestroMol`
  programmatically, convert to `OEMolBase`, verify coords, atomic numbers,
  residue info, data tags, tag formatting with all `OEMaestroTag` combinations,
  perception bitmask application
- **test_oemaestro_reader.cpp** — Layer 3: End-to-end read from `.mae` files,
  conformer grouping with different conf tests, iterator behavior, oeifstream
  path

### Python Tests (pytest)

- **test_oemaestro.py** — End-to-end:
  - `OEMaestroReader` iteration
  - `OEReadMaestro` single-molecule read
  - Molecule properties (title, atom count, coords, residue info)
  - Data tag presence and formatting with different `OEMaestroTag` values
  - Perception bitmask verification
  - Conformer grouping with `OEIsomericConfTest`
  - Compressed `.mae.gz` reading
  - SWIG typemap verification (no serialization between Python/C++)

### Test Data

Small `.mae` files in `tests/data/`:

| File             | Purpose                                    |
|------------------|--------------------------------------------|
| `simple.mae`     | Single small molecule                      |
| `multi.mae`      | Multiple CT blocks                         |
| `conformers.mae` | Related CTs for conformer grouping tests   |
| `protein.mae`    | Structure with residue info, chains, etc.  |
| `simple.mae.gz`  | Compressed version for gzip tests          |

## Key Design Decisions

1. **Layered architecture** — Intermediate representation enables future write
   support and clean separation of concerns
2. **MaestroMol not exposed in high-level API** — Available in low-level headers
   for debugging/power users
3. **No temporary molecule allocations** — Public API writes directly into
   user-provided molecule references
4. **Structural properties excluded from data tags** — Avoids redundancy;
   accessible via native OE API
5. **PDB residue info always mapped** — `OEResidue` populated whenever standard
   Maestro residue properties are present
6. **Only f_m_ct blocks parsed** — Covers standard molecular data; workspace
   metadata and partial CTs are out of scope
7. **maeparser is a PRIVATE dependency** — Not exposed in public headers
8. **Conformer grouping via OpenEye conf tests** — Mirrors `oemolistream`
   behavior; default is no grouping
9. **Bitmask configuration** — `OEMaestroTag` and `OEMaestroPerception` provide
   fine-grained control without proliferating boolean parameters
10. **oeifstream via adapter** — `std::streambuf` bridge lets OpenEye handle
    decompression while maeparser gets a standard `std::istream`
