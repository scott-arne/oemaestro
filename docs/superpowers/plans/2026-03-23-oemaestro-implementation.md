# oemaestro Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a C++17/SWIG library that parses Maestro format files into native OpenEye molecules using a three-layer architecture with maeparser.

**Architecture:** Three layers: (1) MaestroReader wraps maeparser to produce MaestroMol intermediate representation, (2) MolConverter translates MaestroMol to OEMolBase with configurable tag formatting and perception, (3) OEMaestroReader/OEReadMaestro provide the public API with conformer grouping and iterator support. SWIG bindings use cross-runtime pointer extraction typemaps (same pattern as oeselect) to avoid serialization between Python and C++.

**Tech Stack:** C++17, maeparser (Schrodinger), OpenEye Toolkits (OEChem), SWIG 4.x, scikit-build-core, GoogleTest, pytest

**Spec:** `docs/superpowers/specs/2026-03-23-oemaestro-design.md`

**Reference project:** `../oeselect` (identical infrastructure patterns)

---

## File Map

| File | Responsibility |
|------|----------------|
| `CMakeLists.txt` | Root build: FetchContent (cmake-openeye, maeparser), library target, options |
| `CMakePresets.json` | Local build presets (OpenEye root, Python path) |
| `pyproject.toml` | scikit-build-core packaging config |
| `.gitignore` | Copied from oeselect with oemaestro-specific additions |
| `LICENSE` | MIT license |
| `include/oemaestro/Error.h` | `OEMaestroError`, `MaestroParseError`, `MaestroConvertError` |
| `include/oemaestro/Enums.h` | `OEMaestroTag`, `OEMaestroPerception`, bitwise operators, `OEMaestroReaderConfig` |
| `include/oemaestro/MaestroMol.h` | `MaestroAtom`, `MaestroBond`, `MaestroMol` structs |
| `include/oemaestro/MaestroReader.h` | `MaestroReader` class (Layer 1 public header) |
| `include/oemaestro/MolConverter.h` | `MolConverter` class (Layer 2 public header) |
| `include/oemaestro/StreamAdapter.h` | `StreamAdapter` (oeifstream to std::istream bridge) |
| `include/oemaestro/OEMaestroReader.h` | `OEMaestroReader` class (Layer 3 public header) |
| `include/oemaestro/OEReadMaestro.h` | Free function overloads |
| `include/oemaestro/oemaestro.h` | Umbrella include |
| `src/MaestroMol.cpp` | `MaestroMol::NumAtoms()`, `NumBonds()`, `ToString()` |
| `src/MaestroReader.cpp` | maeparser wrapping, structural property classification |
| `src/MolConverter.cpp` | OEMol construction, tag formatting, perception pipeline |
| `src/StreamAdapter.cpp` | std::streambuf adapter for oeifstream |
| `src/OEMaestroReader.cpp` | Conformer grouping logic, iterator |
| `src/OEReadMaestro.cpp` | Free function implementations |
| `swig/CMakeLists.txt` | SWIG module build via openeye_add_swig_module |
| `swig/oemaestro.i` | SWIG interface: typemaps, exception handling, Python extensions |
| `python/oemaestro/__init__.py` | Python wrapper classes, OEReadMaestro convenience function |
| `scripts/build_python.py` | Wheel build script (adapted from oeselect) |
| `tests/CMakeLists.txt` | GoogleTest setup |
| `tests/cpp/test_main.cpp` | GTest main |
| `tests/cpp/test_maestro_reader.cpp` | Layer 1 tests |
| `tests/cpp/test_mol_converter.cpp` | Layer 2 tests |
| `tests/cpp/test_oemaestro_reader.cpp` | Layer 3 / end-to-end tests |
| `tests/python/test_oemaestro.py` | Python binding tests |
| `tests/data/*.mae` | Test Maestro files |

---

## Task 1: Project Scaffolding and Build System

**Files:**
- Create: `CMakeLists.txt`
- Create: `CMakePresets.json`
- Create: `pyproject.toml`
- Create: `.gitignore`
- Create: `LICENSE`
- Create: `include/oemaestro/oemaestro.h` (placeholder)
- Create: `src/placeholder.cpp` (temporary, allows build to succeed)

- [ ] **Step 1: Initialize git repository**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
git init
```

- [ ] **Step 2: Create CMakeLists.txt**

Copy the CMakeLists.txt from the spec (lines 636-732). The key structure:
- `cmake_minimum_required(VERSION 3.16)` with CMP0144 policy
- `project(oemaestro VERSION 0.1.0 LANGUAGES CXX)` with C++17
- Options: `OEMAESTRO_BUILD_TESTS`, `OEMAESTRO_BUILD_PYTHON`, `OEMAESTRO_UNIVERSAL2`, `OEMAESTRO_USE_STABLE_ABI`
- Universal2 block for macOS
- FetchContent: cmake_openeye (v1.0.0), maeparser (v1.3.2)
- Python3/SWIG find_package
- OpenEye find_package
- Library target linking OpenEye::OEChem (PUBLIC) and maeparser (PRIVATE)
- Tests/SWIG subdirectories
- Install targets

Use a temporary `src/placeholder.cpp` with an empty function so the library target has a source file. We will replace this with real sources in later tasks.

```cpp
// src/placeholder.cpp — temporary, remove when real sources exist
namespace OEMaestro { void placeholder() {} }
```

Update OEMAESTRO_SOURCES to only list `src/placeholder.cpp` initially. Real source files will be added as each task creates them.

- [ ] **Step 3: Create CMakePresets.json**

Adapt from `../oeselect/CMakePresets.json`:

```json
{
    "version": 6,
    "cmakeMinimumRequired": { "major": 3, "minor": 21, "patch": 0 },
    "configurePresets": [
        {
            "name": "default",
            "displayName": "Default Config",
            "binaryDir": "${sourceDir}/build",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Release",
                "OPENEYE_ROOT": "/Users/johnss51/Support/openeye/lib/openeye/toolkits/2025.2.1/macOS-14.8-clang++16-universal",
                "Python3_EXECUTABLE": "/Users/johnss51/Applications/miniforge3/envs/main/bin/python"
            }
        },
        {
            "name": "debug",
            "displayName": "Debug",
            "binaryDir": "${sourceDir}/build-debug",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Debug",
                "OPENEYE_ROOT": "/Users/johnss51/Support/openeye/lib/openeye/toolkits/2025.2.1/macOS-14.8-clang++16-universal",
                "Python3_EXECUTABLE": "/Users/johnss51/Applications/miniforge3/envs/main/bin/python"
            }
        }
    ],
    "buildPresets": [
        { "name": "default", "configurePreset": "default" },
        { "name": "debug", "configurePreset": "debug" }
    ]
}
```

- [ ] **Step 4: Create pyproject.toml**

Copy from spec lines 737-789. Ensure all metadata fields are present (license-files, authors, keywords, classifiers, optional-dependencies).

- [ ] **Step 5: Create .gitignore**

Copy from `../oeselect/.gitignore`. It already covers C++, Python, CMake, JetBrains, and macOS patterns. Add `docs/plans/` and `.claude` to the custom section (matching oeselect).

- [ ] **Step 6: Create LICENSE**

Copy `../oeselect/LICENSE`, update project name to oemaestro.

- [ ] **Step 7: Create placeholder umbrella header**

```cpp
// include/oemaestro/oemaestro.h
#ifndef OEMAESTRO_OEMAESTRO_H
#define OEMAESTRO_OEMAESTRO_H

// Umbrella header — includes will be added as components are built

#endif // OEMAESTRO_OEMAESTRO_H
```

- [ ] **Step 8: Verify build configures and compiles**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --preset default -DOEMAESTRO_BUILD_TESTS=OFF -DOEMAESTRO_BUILD_PYTHON=OFF
cmake --build build --target oemaestro
```

Expected: Successful configuration (maeparser and cmake-openeye fetched), library compiles with placeholder source.

- [ ] **Step 9: Commit**

```bash
git add CMakeLists.txt CMakePresets.json pyproject.toml .gitignore LICENSE \
    include/oemaestro/oemaestro.h src/placeholder.cpp
git commit -m "feat: initial project scaffolding and build system"
```

---

## Task 2: Error Types and Enums

**Files:**
- Create: `include/oemaestro/Error.h`
- Create: `include/oemaestro/Enums.h`

- [ ] **Step 1: Create Error.h**

```cpp
// include/oemaestro/Error.h
#ifndef OEMAESTRO_ERROR_H
#define OEMAESTRO_ERROR_H

#include <stdexcept>
#include <string>

namespace OEMaestro {

/// Base exception for oemaestro errors.
class OEMaestroError : public std::runtime_error {
public:
    explicit OEMaestroError(const std::string& message)
        : std::runtime_error(message) {}
};

/// Thrown when a Maestro file cannot be opened or is malformed.
class MaestroParseError : public OEMaestroError {
public:
    explicit MaestroParseError(const std::string& message)
        : OEMaestroError(message) {}
};

/// Thrown when molecule conversion fails (e.g., invalid bond indices).
class MaestroConvertError : public OEMaestroError {
public:
    explicit MaestroConvertError(const std::string& message)
        : OEMaestroError(message) {}
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_ERROR_H
```

- [ ] **Step 2: Create Enums.h**

```cpp
// include/oemaestro/Enums.h
#ifndef OEMAESTRO_ENUMS_H
#define OEMAESTRO_ENUMS_H

namespace OEMaestro {

/// Bitmask controlling data tag name formatting from Maestro t_o_d keys.
enum OEMaestroTag : unsigned int {
    TAG_NONE  = 0x0,
    TAG_TYPE  = 0x1,
    TAG_OWNER = 0x2,
    TAG_NAME  = 0x4,
    TAG_ALL   = TAG_TYPE | TAG_OWNER | TAG_NAME
};

inline OEMaestroTag operator|(OEMaestroTag a, OEMaestroTag b) {
    return static_cast<OEMaestroTag>(static_cast<unsigned>(a) | static_cast<unsigned>(b));
}
inline OEMaestroTag operator&(OEMaestroTag a, OEMaestroTag b) {
    return static_cast<OEMaestroTag>(static_cast<unsigned>(a) & static_cast<unsigned>(b));
}
inline OEMaestroTag operator^(OEMaestroTag a, OEMaestroTag b) {
    return static_cast<OEMaestroTag>(static_cast<unsigned>(a) ^ static_cast<unsigned>(b));
}
inline OEMaestroTag operator~(OEMaestroTag a) {
    return static_cast<OEMaestroTag>(~static_cast<unsigned>(a));
}

/// Bitmask controlling post-parse perception steps.
/// Steps execute in the listed order; steps not in the mask are skipped.
enum OEMaestroPerception : unsigned int {
    PERCEPTION_NONE               = 0x0,
    PERCEPTION_CONNECTIVITY       = 0x1,
    PERCEPTION_RINGS              = 0x2,
    PERCEPTION_BOND_ORDERS        = 0x4,
    PERCEPTION_IMPLICIT_HYDROGENS = 0x8,
    PERCEPTION_FORMAL_CHARGES     = 0x10,
    PERCEPTION_ALL                = PERCEPTION_CONNECTIVITY | PERCEPTION_RINGS
                                  | PERCEPTION_BOND_ORDERS | PERCEPTION_IMPLICIT_HYDROGENS
                                  | PERCEPTION_FORMAL_CHARGES
};

inline OEMaestroPerception operator|(OEMaestroPerception a, OEMaestroPerception b) {
    return static_cast<OEMaestroPerception>(static_cast<unsigned>(a) | static_cast<unsigned>(b));
}
inline OEMaestroPerception operator&(OEMaestroPerception a, OEMaestroPerception b) {
    return static_cast<OEMaestroPerception>(static_cast<unsigned>(a) & static_cast<unsigned>(b));
}
inline OEMaestroPerception operator^(OEMaestroPerception a, OEMaestroPerception b) {
    return static_cast<OEMaestroPerception>(static_cast<unsigned>(a) ^ static_cast<unsigned>(b));
}
inline OEMaestroPerception operator~(OEMaestroPerception a) {
    return static_cast<OEMaestroPerception>(~static_cast<unsigned>(a));
}

/// Reader configuration combining tag format and perception.
struct OEMaestroReaderConfig {
    OEMaestroTag tags = TAG_ALL;
    OEMaestroPerception perception = PERCEPTION_ALL;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_ENUMS_H
```

- [ ] **Step 3: Update umbrella header**

Add to `include/oemaestro/oemaestro.h`:

```cpp
#include "oemaestro/Error.h"
#include "oemaestro/Enums.h"
```

- [ ] **Step 4: Verify compilation**

```bash
cmake --build build --target oemaestro
```

Expected: Compiles (header-only additions).

- [ ] **Step 5: Commit**

```bash
git add include/oemaestro/Error.h include/oemaestro/Enums.h include/oemaestro/oemaestro.h
git commit -m "feat: add error types and configuration enums"
```

---

## Task 3: Intermediate Representation (MaestroMol)

**Files:**
- Create: `include/oemaestro/MaestroMol.h`
- Create: `src/MaestroMol.cpp`
- Create: `tests/CMakeLists.txt`
- Create: `tests/cpp/test_main.cpp`

- [ ] **Step 1: Create MaestroMol.h**

```cpp
// include/oemaestro/MaestroMol.h
#ifndef OEMAESTRO_MAESTROMOL_H
#define OEMAESTRO_MAESTROMOL_H

#include <map>
#include <string>
#include <vector>

namespace OEMaestro {

struct MaestroAtom {
    int atomic_number = 0;
    double x = 0.0, y = 0.0, z = 0.0;
    int formal_charge = 0;
    std::string atom_name;
    std::string residue_name;
    int residue_number = 0;
    std::string chain_id;
    std::string insert_code;
    double bfactor = 0.0;
    double occupancy = 1.0;
    std::map<std::string, std::string> properties;
};

struct MaestroBond {
    int atom1_index;  ///< 0-based
    int atom2_index;  ///< 0-based
    int order;
};

struct MaestroMol {
    std::string title;
    std::vector<MaestroAtom> atoms;
    std::vector<MaestroBond> bonds;
    std::map<std::string, std::string> ct_properties;

    [[nodiscard]] size_t NumAtoms() const;
    [[nodiscard]] size_t NumBonds() const;
    [[nodiscard]] std::string ToString() const;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_MAESTROMOL_H
```

- [ ] **Step 2: Create MaestroMol.cpp**

```cpp
// src/MaestroMol.cpp
#include "oemaestro/MaestroMol.h"
#include <sstream>

namespace OEMaestro {

size_t MaestroMol::NumAtoms() const { return atoms.size(); }
size_t MaestroMol::NumBonds() const { return bonds.size(); }

std::string MaestroMol::ToString() const {
    std::ostringstream oss;
    oss << "MaestroMol(title=\"" << title
        << "\", atoms=" << atoms.size()
        << ", bonds=" << bonds.size()
        << ", ct_properties=" << ct_properties.size() << ")";
    for (size_t i = 0; i < atoms.size(); ++i) {
        const auto& a = atoms[i];
        oss << "\n  Atom " << i << ": Z=" << a.atomic_number
            << " (" << a.x << ", " << a.y << ", " << a.z << ")"
            << " name=\"" << a.atom_name << "\""
            << " res=" << a.residue_name << ":" << a.residue_number
            << ":" << a.chain_id;
        if (!a.properties.empty())
            oss << " [" << a.properties.size() << " props]";
    }
    for (size_t i = 0; i < bonds.size(); ++i) {
        const auto& b = bonds[i];
        oss << "\n  Bond " << i << ": " << b.atom1_index
            << "-" << b.atom2_index << " order=" << b.order;
    }
    return oss.str();
}

}  // namespace OEMaestro
```

- [ ] **Step 3: Create tests/CMakeLists.txt**

```cmake
# tests/CMakeLists.txt
include(FetchContent)

FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.14.0
)
FetchContent_MakeAvailable(googletest)

add_executable(oemaestro_tests
    cpp/test_main.cpp
)

target_link_libraries(oemaestro_tests
    PRIVATE
        oemaestro
        GTest::gtest
)

include(GoogleTest)
gtest_discover_tests(oemaestro_tests)
```

- [ ] **Step 4: Create tests/cpp/test_main.cpp**

```cpp
// tests/cpp/test_main.cpp
#include <gtest/gtest.h>

int main(int argc, char** argv) {
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

- [ ] **Step 5: Create tests/cpp/test_maestro_mol.cpp**

```cpp
// tests/cpp/test_maestro_mol.cpp
#include <gtest/gtest.h>
#include "oemaestro/MaestroMol.h"

TEST(MaestroMolTest, DefaultValues) {
    OEMaestro::MaestroAtom atom;
    EXPECT_EQ(atom.atomic_number, 0);
    EXPECT_DOUBLE_EQ(atom.x, 0.0);
    EXPECT_DOUBLE_EQ(atom.occupancy, 1.0);
    EXPECT_EQ(atom.formal_charge, 0);
    EXPECT_TRUE(atom.atom_name.empty());
}

TEST(MaestroMolTest, NumAtomsAndBonds) {
    OEMaestro::MaestroMol mol;
    EXPECT_EQ(mol.NumAtoms(), 0);
    EXPECT_EQ(mol.NumBonds(), 0);
    mol.atoms.push_back({6, 0.0, 0.0, 0.0, 0});
    mol.atoms.push_back({8, 1.0, 0.0, 0.0, 0});
    mol.bonds.push_back({0, 1, 1});
    EXPECT_EQ(mol.NumAtoms(), 2);
    EXPECT_EQ(mol.NumBonds(), 1);
}

TEST(MaestroMolTest, ToString) {
    OEMaestro::MaestroMol mol;
    mol.title = "test";
    mol.atoms.push_back({6, 1.0, 2.0, 3.0, 0});
    auto s = mol.ToString();
    EXPECT_NE(s.find("test"), std::string::npos);
    EXPECT_NE(s.find("atoms=1"), std::string::npos);
}
```

Add `cpp/test_maestro_mol.cpp` to `tests/CMakeLists.txt` test sources.

- [ ] **Step 6: Add MaestroMol.cpp to CMakeLists.txt sources**

In the root `CMakeLists.txt`, replace `src/placeholder.cpp` with `src/MaestroMol.cpp` in OEMAESTRO_SOURCES. Remove the placeholder file.

- [ ] **Step 7: Update umbrella header**

Add `#include "oemaestro/MaestroMol.h"` to `oemaestro.h`.

- [ ] **Step 8: Build and run tests**

```bash
cmake --preset default
cmake --build build
cd build && ctest --output-on-failure && cd ..
```

Expected: MaestroMol tests pass.

- [ ] **Step 9: Commit**

```bash
git add include/oemaestro/MaestroMol.h src/MaestroMol.cpp tests/ include/oemaestro/oemaestro.h CMakeLists.txt
git rm src/placeholder.cpp
git commit -m "feat: add MaestroMol intermediate representation and test scaffolding"
```

---

## Task 4: Test Data Files

**Files:**
- Create: `tests/data/simple.mae`
- Create: `tests/data/multi.mae`
- Create: `tests/data/protein.mae`
- Create: `tests/data/conformers.mae`

- [ ] **Step 1: Create tests/data/simple.mae**

A minimal valid Maestro file with one small molecule (ethanol: C2H6O, 3 heavy atoms + 1 OH hydrogen for simplicity, 2 bonds).

```
{
  s_m_m2io_version
  :::
  2.0.0
}

f_m_ct {
  s_m_title
  s_m_entry_name
  :::
  "Ethanol"
  "Ethanol"
  m_atom[9] {
    i_m_atomic_number
    r_m_x_coord
    r_m_y_coord
    r_m_z_coord
    i_m_formal_charge
    s_m_pdb_atom_name
    :::
    1 6 -0.748 -0.015 0.024 0 " C1 "
    2 6 0.558 0.420 -0.192 0 " C2 "
    3 8 1.711 -0.348 0.048 0 " O1 "
    4 1 -0.939 -0.458 1.001 0 " H1 "
    5 1 -0.825 -0.764 -0.765 0 " H2 "
    6 1 -1.507 0.747 -0.158 0 " H3 "
    7 1 0.571 0.816 -1.213 0 " H4 "
    8 1 0.673 1.261 0.500 0 " H5 "
    9 1 1.603 -1.133 -0.504 0 " H6 "
    :::
  }
  m_bond[8] {
    i_m_from
    i_m_to
    i_m_order
    :::
    1 1 2 1
    2 2 3 1
    3 1 4 1
    4 1 5 1
    5 1 6 1
    6 2 7 1
    7 2 8 1
    8 3 9 1
    :::
  }
}
```

Note: The exact Maestro format syntax must be valid for maeparser. Verify by consulting maeparser test files. The above is representative; adjust whitespace/formatting to match maeparser's expectations. The key structure is: version block, then `f_m_ct {}` with `m_atom[]` and `m_bond[]` indexed blocks.

- [ ] **Step 2: Create tests/data/multi.mae**

Two CT blocks (ethanol + methane) in one file. Same format as simple.mae but with two `f_m_ct {}` blocks.

- [ ] **Step 3: Create tests/data/protein.mae**

A small peptide (e.g., Ala-Gly dipeptide) with residue info fields: `s_m_pdb_residue_name`, `i_m_residue_number`, `s_m_chain_name`, `s_m_pdb_insertion_code`, `r_m_pdb_tfactor`, `r_m_pdb_occupancy`. Include CT-level properties like `s_m_entry_name`.

- [ ] **Step 4: Create tests/data/conformers.mae**

Two CT blocks for the same molecule (ethanol) with different coordinates but identical connectivity. These should pass `OEIsomericConfTest`.

- [ ] **Step 5: Verify test data parses with maeparser**

Add a validation test to `tests/cpp/test_maestro_mol.cpp` (or create a temporary test) that opens each `.mae` file with maeparser directly to confirm they are valid:

```cpp
#include <maeparser/Reader.hpp>
#include <fstream>

static const std::string DATA_DIR = TEST_DATA_DIR;

TEST(MaestroTestData, SimpleMaeParsesWithMaeparser) {
    auto stream = std::make_shared<std::ifstream>(DATA_DIR + "/simple.mae");
    ASSERT_TRUE(stream->is_open());
    schrodinger::mae::Reader reader(stream);
    auto block = reader.next("f_m_ct");
    ASSERT_NE(block, nullptr);
}

TEST(MaestroTestData, MultiMaeParsesWithMaeparser) {
    auto stream = std::make_shared<std::ifstream>(DATA_DIR + "/multi.mae");
    ASSERT_TRUE(stream->is_open());
    schrodinger::mae::Reader reader(stream);
    ASSERT_NE(reader.next("f_m_ct"), nullptr);
    ASSERT_NE(reader.next("f_m_ct"), nullptr);
}

TEST(MaestroTestData, ProteinMaeParsesWithMaeparser) {
    auto stream = std::make_shared<std::ifstream>(DATA_DIR + "/protein.mae");
    ASSERT_TRUE(stream->is_open());
    schrodinger::mae::Reader reader(stream);
    ASSERT_NE(reader.next("f_m_ct"), nullptr);
}
```

Reference maeparser's own test data at `https://github.com/schrodinger/maeparser/tree/master/test` for format validation if any test files fail to parse. Adjust formatting as needed.

```bash
cmake --build build
cd build && ctest --output-on-failure && cd ..
```

Expected: All MaestroTestData tests pass, confirming test data files are valid Maestro format.

- [ ] **Step 6: Create compressed test file**

```bash
gzip -k tests/data/simple.mae
# Creates tests/data/simple.mae.gz
```

- [ ] **Step 7: Commit**

```bash
git add tests/data/
git commit -m "feat: add Maestro test data files"
```

---

## Task 5: Layer 1 — MaestroReader

**Files:**
- Create: `include/oemaestro/MaestroReader.h`
- Create: `src/MaestroReader.cpp`
- Create: `tests/cpp/test_maestro_reader.cpp`

- [ ] **Step 1: Create MaestroReader.h**

```cpp
// include/oemaestro/MaestroReader.h
#ifndef OEMAESTRO_MAESTROREADER_H
#define OEMAESTRO_MAESTROREADER_H

#include <istream>
#include <memory>
#include <string>

#include "oemaestro/MaestroMol.h"

namespace OEMaestro {

class MaestroReader {
public:
    explicit MaestroReader(const std::string& filename);
    explicit MaestroReader(std::shared_ptr<std::istream> stream);

    bool Read(MaestroMol& mol);

    ~MaestroReader();

    MaestroReader(const MaestroReader&) = delete;
    MaestroReader& operator=(const MaestroReader&) = delete;
    MaestroReader(MaestroReader&&) noexcept;
    MaestroReader& operator=(MaestroReader&&) noexcept;

private:
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_MAESTROREADER_H
```

Note: maeparser's `Reader` takes `shared_ptr<istream>`, so our stream constructor uses `shared_ptr` rather than the bare reference shown in the spec. This is a deliberate deviation from the spec to match maeparser's actual API. The spec should be updated to reflect this.

- [ ] **Step 2: Create src/MaestroReader.cpp**

Implementation details:

- `Impl` holds a `std::unique_ptr<schrodinger::mae::Reader>`
- Constructor from filename: create `shared_ptr<ifstream>`, pass to mae::Reader. For `.mae.gz`/`.maegz` files, maeparser handles decompression automatically.
- Constructor from `shared_ptr<istream>`: pass directly to mae::Reader
- `Read()`: call `reader_->next("f_m_ct")`. If nullptr, return false.
- Extract atom block via `block->getIndexedBlock("m_atom")`
- Use a static `std::unordered_set<std::string>` for structural property keys
- For each atom property: check if structural → assign to MaestroAtom field; else add to properties map
- Extract bond block via `block->getIndexedBlock("m_bond")` (may not exist — wrap in try/catch for `std::out_of_range`)
- Convert bond indices from 1-based to 0-based
- Extract CT-level properties via `block->getProperties<string/int/real/bool>()`, skip structural ones, store in ct_properties
- Title: check `s_m_title` first, fall back to `s_m_entry_name`

Key maeparser API calls:
```cpp
#include <maeparser/Reader.hpp>
#include <maeparser/MaeConstants.hpp>

// Reading:
auto block = reader_->next(mae::CT_BLOCK);       // "f_m_ct"
auto atom_data = block->getIndexedBlock(mae::ATOM_BLOCK);  // "m_atom"
auto z_prop = atom_data->getIntProperty(mae::ATOM_ATOMIC_NUM);
auto x_prop = atom_data->getRealProperty(mae::ATOM_X_COORD);
int z = z_prop->at(i);                           // 0-based index into atom block
bool defined = z_prop->isDefined(i);
```

Structural property keys to intercept (use mae:: constants where available, string literals otherwise):
```
"i_m_atomic_number", "r_m_x_coord", "r_m_y_coord", "r_m_z_coord",
"i_m_formal_charge", "s_m_pdb_atom_name", "s_m_pdb_residue_name",
"i_m_residue_number", "s_m_chain_name", "s_m_pdb_insertion_code",
"r_m_pdb_tfactor", "r_m_pdb_occupancy"
```

- [ ] **Step 3: Write test_maestro_reader.cpp**

```cpp
// tests/cpp/test_maestro_reader.cpp
#include <gtest/gtest.h>
#include "oemaestro/MaestroReader.h"
#include "oemaestro/Error.h"

static const std::string DATA_DIR = TEST_DATA_DIR;  // Set via CMake

TEST(MaestroReaderTest, ReadSimpleMolecule) {
    OEMaestro::MaestroReader reader(DATA_DIR + "/simple.mae");
    OEMaestro::MaestroMol mol;
    ASSERT_TRUE(reader.Read(mol));
    EXPECT_EQ(mol.title, "Ethanol");
    EXPECT_EQ(mol.NumAtoms(), 9);  // 3 heavy + 6 H
    EXPECT_EQ(mol.NumBonds(), 8);
    // Verify first atom
    EXPECT_EQ(mol.atoms[0].atomic_number, 6);  // Carbon
    EXPECT_NEAR(mol.atoms[0].x, -0.748, 0.001);
    // Verify bond indices are 0-based
    EXPECT_EQ(mol.bonds[0].atom1_index, 0);
    EXPECT_EQ(mol.bonds[0].atom2_index, 1);
    EXPECT_EQ(mol.bonds[0].order, 1);
}

TEST(MaestroReaderTest, ReadMultipleCTs) {
    OEMaestro::MaestroReader reader(DATA_DIR + "/multi.mae");
    OEMaestro::MaestroMol mol;
    ASSERT_TRUE(reader.Read(mol));   // First molecule
    ASSERT_TRUE(reader.Read(mol));   // Second molecule
    ASSERT_FALSE(reader.Read(mol));  // End of file
}

TEST(MaestroReaderTest, ReadProteinWithResidueInfo) {
    OEMaestro::MaestroReader reader(DATA_DIR + "/protein.mae");
    OEMaestro::MaestroMol mol;
    ASSERT_TRUE(reader.Read(mol));
    // Verify residue info mapped to structural fields
    bool found_ala = false;
    for (const auto& atom : mol.atoms) {
        if (atom.residue_name == "ALA") {
            found_ala = true;
            EXPECT_EQ(atom.chain_id, "A");
            EXPECT_GT(atom.residue_number, 0);
        }
    }
    EXPECT_TRUE(found_ala);
    // Verify structural props NOT in properties map
    for (const auto& atom : mol.atoms) {
        EXPECT_EQ(atom.properties.count("i_m_atomic_number"), 0);
        EXPECT_EQ(atom.properties.count("r_m_x_coord"), 0);
    }
}

TEST(MaestroReaderTest, ReadGzippedFile) {
    OEMaestro::MaestroReader reader(DATA_DIR + "/simple.mae.gz");
    OEMaestro::MaestroMol mol;
    ASSERT_TRUE(reader.Read(mol));
    EXPECT_EQ(mol.title, "Ethanol");
    EXPECT_EQ(mol.NumAtoms(), 9);
}

TEST(MaestroReaderTest, NonExistentFileThrows) {
    EXPECT_THROW(
        OEMaestro::MaestroReader("/nonexistent/file.mae"),
        OEMaestro::MaestroParseError
    );
}

TEST(MaestroReaderTest, EndOfFileReturnsFalse) {
    OEMaestro::MaestroReader reader(DATA_DIR + "/simple.mae");
    OEMaestro::MaestroMol mol;
    ASSERT_TRUE(reader.Read(mol));
    ASSERT_FALSE(reader.Read(mol));  // Only one CT
}
```

- [ ] **Step 4: Update tests/CMakeLists.txt**

Add `cpp/test_maestro_reader.cpp` to the test executable sources. Add a `TEST_DATA_DIR` compile definition:

```cmake
target_compile_definitions(oemaestro_tests PRIVATE
    TEST_DATA_DIR="${CMAKE_CURRENT_SOURCE_DIR}/data"
)
```

- [ ] **Step 5: Add MaestroReader.cpp to root CMakeLists.txt OEMAESTRO_SOURCES**

- [ ] **Step 6: Update umbrella header**

Add `#include "oemaestro/MaestroReader.h"` to `oemaestro.h`.

- [ ] **Step 7: Build and run tests**

```bash
cmake --build build
cd build && ctest --output-on-failure && cd ..
```

Expected: All MaestroReader tests pass.

- [ ] **Step 8: Commit**

```bash
git add include/oemaestro/MaestroReader.h src/MaestroReader.cpp \
    tests/cpp/test_maestro_reader.cpp tests/CMakeLists.txt \
    include/oemaestro/oemaestro.h CMakeLists.txt
git commit -m "feat: implement Layer 1 MaestroReader (maeparser -> MaestroMol)"
```

---

## Task 6: Layer 2 — MolConverter

**Files:**
- Create: `include/oemaestro/MolConverter.h`
- Create: `src/MolConverter.cpp`
- Create: `tests/cpp/test_mol_converter.cpp`

- [ ] **Step 1: Create MolConverter.h**

As specified in the design spec. Class with `Convert()`, getters/setters for tag format and perception, private helpers `ConvertAtom`, `ConvertBond`, `ApplyDataTags`, `FormatTagName`, `RunPerception`.

- [ ] **Step 2: Create src/MolConverter.cpp**

Implementation details:

**Convert():**
1. `mol.Clear()` + `mol.SetTitle()`
2. For each atom: `mol.NewAtom(atomic_number)` → set coords, formal charge, name, then build `OEResidue` and call `OEAtomSetResidue`
3. For each bond: get atoms by index from an `std::vector<OEAtomBase*>` built during atom creation, call `mol.NewBond()`
4. `ApplyDataTags()` if tags != TAG_NONE
5. `RunPerception()`

**FormatTagName():**
Parse Maestro key `t_o_d` format. The type is always a single char (`r`, `i`, `s`, `b`). The owner is the second `_`-delimited token. The data name is everything after `type_owner_`. Reconstruct from enabled bitmask components joined with `_`.

Example: `r_m_pdb_tfactor` → type=`r`, owner=`m`, name=`pdb_tfactor`

```cpp
std::string MolConverter::FormatTagName(const std::string& key) const {
    // Parse: first char is type, then _, then owner up to next _, then rest is name
    if (key.size() < 4 || key[1] != '_') return key;
    char type_char = key[0];
    size_t second_underscore = key.find('_', 2);
    if (second_underscore == std::string::npos) return key;
    std::string owner = key.substr(2, second_underscore - 2);
    std::string name = key.substr(second_underscore + 1);

    std::string result;
    if (tags_ & TAG_TYPE) {
        result += type_char;
    }
    if (tags_ & TAG_OWNER) {
        if (!result.empty()) result += '_';
        result += owner;
    }
    if (tags_ & TAG_NAME) {
        if (!result.empty()) result += '_';
        result += name;
    }
    return result;
}
```

**RunPerception():**
```cpp
void MolConverter::RunPerception(OEChem::OEMolBase& mol) const {
    if (perception_ & PERCEPTION_CONNECTIVITY)
        OEChem::OEDetermineConnectivity(mol);
    if (perception_ & PERCEPTION_RINGS)
        OEChem::OEFindRingAtomsAndBonds(mol);
    if (perception_ & PERCEPTION_BOND_ORDERS)
        OEChem::OEPerceiveBondOrders(mol);
    if (perception_ & PERCEPTION_IMPLICIT_HYDROGENS)
        OEChem::OEAssignImplicitHydrogens(mol);
    if (perception_ & PERCEPTION_FORMAL_CHARGES)
        OEChem::OEAssignFormalCharges(mol);
}
```

- [ ] **Step 3: Write test_mol_converter.cpp**

Test with programmatically constructed `MaestroMol` objects (no file I/O dependency):

```cpp
// Tests to include:
// - ConvertSimpleMolecule: 2 atoms, 1 bond → verify OEMol atom count, bond count, coords
// - ConvertResidueInfo: verify OEResidue fields (name, number, chain, bfactor)
// - TagFormatAll: full key preserved
// - TagFormatOwnerName: type stripped
// - TagFormatNameOnly: only data name
// - TagFormatNone: no data tags stored
// - PerceptionNone: no perception run (verify by checking ring perception not done)
// - PerceptionAll: full perception run
// - ConvertBondOrder: verify bond orders preserved
// - ConvertTitle: verify mol title set
// - InvalidBondIndexThrows: bond referencing non-existent atom → MaestroConvertError
```

- [ ] **Step 4: Update tests/CMakeLists.txt**

Add `cpp/test_mol_converter.cpp` to test sources.

- [ ] **Step 5: Add MolConverter.cpp to root CMakeLists.txt OEMAESTRO_SOURCES**

- [ ] **Step 6: Update umbrella header**

- [ ] **Step 7: Build and run tests**

```bash
cmake --build build
cd build && ctest --output-on-failure && cd ..
```

Expected: All MolConverter tests pass.

- [ ] **Step 8: Commit**

```bash
git add include/oemaestro/MolConverter.h src/MolConverter.cpp \
    tests/cpp/test_mol_converter.cpp tests/CMakeLists.txt \
    include/oemaestro/oemaestro.h CMakeLists.txt
git commit -m "feat: implement Layer 2 MolConverter (MaestroMol -> OEMolBase)"
```

---

## Task 7: StreamAdapter (oeifstream bridge)

**Files:**
- Create: `include/oemaestro/StreamAdapter.h`
- Create: `src/StreamAdapter.cpp`

- [ ] **Step 1: Create StreamAdapter.h**

```cpp
// include/oemaestro/StreamAdapter.h
#ifndef OEMAESTRO_STREAMADAPTER_H
#define OEMAESTRO_STREAMADAPTER_H

#include <istream>
#include <memory>
#include <vector>

#include <oechem.h>

namespace OEMaestro {

/// Adapts oechem::oeifstream to std::istream for use with maeparser.
class OEStreamBuf : public std::streambuf {
public:
    explicit OEStreamBuf(oechem::oeifstream& ifs, size_t buf_size = 4096);

protected:
    int_type underflow() override;

private:
    oechem::oeifstream& ifs_;
    std::vector<char> buffer_;
};

/// Convenience wrapper: owns the streambuf and provides std::istream interface.
class StreamAdapter : public std::istream {
public:
    explicit StreamAdapter(oechem::oeifstream& ifs);

private:
    OEStreamBuf buf_;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_STREAMADAPTER_H
```

- [ ] **Step 2: Create src/StreamAdapter.cpp**

```cpp
// src/StreamAdapter.cpp
#include "oemaestro/StreamAdapter.h"

namespace OEMaestro {

OEStreamBuf::OEStreamBuf(oechem::oeifstream& ifs, size_t buf_size)
    : ifs_(ifs), buffer_(buf_size) {
    // Set empty buffer initially — underflow will fill it
    setg(buffer_.data(), buffer_.data(), buffer_.data());
}

OEStreamBuf::int_type OEStreamBuf::underflow() {
    if (gptr() < egptr())
        return traits_type::to_int_type(*gptr());

    // Read from oeifstream into buffer
    // oeifstream::read returns the stream reference; use gcount() for bytes read
    ifs_.read(buffer_.data(), static_cast<std::streamsize>(buffer_.size()));
    auto bytes_read = ifs_.gcount();
    if (bytes_read <= 0)
        return traits_type::eof();

    setg(buffer_.data(), buffer_.data(), buffer_.data() + bytes_read);
    return traits_type::to_int_type(*gptr());
}

StreamAdapter::StreamAdapter(oechem::oeifstream& ifs)
    : std::istream(&buf_), buf_(ifs) {}

}  // namespace OEMaestro
```

- [ ] **Step 3: Add StreamAdapter.cpp to root CMakeLists.txt OEMAESTRO_SOURCES**

- [ ] **Step 4: Update umbrella header**

- [ ] **Step 5: Build to verify compilation**

```bash
cmake --build build
```

Expected: Compiles. StreamAdapter will be tested via Layer 3 integration tests.

- [ ] **Step 6: Commit**

```bash
git add include/oemaestro/StreamAdapter.h src/StreamAdapter.cpp \
    include/oemaestro/oemaestro.h CMakeLists.txt
git commit -m "feat: add StreamAdapter (oeifstream -> std::istream bridge)"
```

---

## Task 8: Layer 3 — OEMaestroReader

**Files:**
- Create: `include/oemaestro/OEMaestroReader.h`
- Create: `src/OEMaestroReader.cpp`
- Create: `tests/cpp/test_oemaestro_reader.cpp`

- [ ] **Step 1: Create OEMaestroReader.h**

As specified in the design. Key additions beyond the spec:
- `iterator` class (input iterator) with `operator++`, `operator*`, `operator!=`
- Move constructor/assignment (for pimpl)
- Delete copy constructor/assignment

- [ ] **Step 2: Create src/OEMaestroReader.cpp**

Implementation of `Impl`:
```cpp
struct OEMaestroReader::Impl {
    std::unique_ptr<MaestroReader> reader;
    MolConverter converter;
    OEChem::OEConfTestBase* conf_test;  // Owned
    OEChem::OEMol pending_mol;
    bool has_pending = false;
    MaestroMol maestro_buf;
    // For oeifstream path: keep the adapter alive
    std::shared_ptr<StreamAdapter> stream_adapter;
};
```

Filename constructor: create `MaestroReader(filename)`.
oeifstream constructor: create `StreamAdapter`, wrap in `shared_ptr<istream>`, pass to `MaestroReader`.

`Read()` logic as specified in the design — two paths for default/non-default conf test.

`SetConfTest(nullptr)` → delete current, create new `OEDefaultConfTest`.

Iterator: standard input iterator pattern holding a pointer back to the reader and a current `OEMol`.

- [ ] **Step 3: Write test_oemaestro_reader.cpp**

```cpp
// Tests:
// - ReadSingleMolecule: read from simple.mae, verify atom count
// - ReadMultipleMolecules: read from multi.mae, count molecules
// - IteratorBasic: use begin/end, collect molecules
// - DefaultConfTestNoGrouping: conformers.mae yields 2 separate molecules
// - IsomericConfTestGrouping: conformers.mae with OEIsomericConfTest yields 1 mol with NumConfs()==2
// - SetPerceptionAfterConstruction: change perception, verify effect
// - SetTagFormatAfterConstruction: change tags, verify effect
// - GetConfig: verify GetConfig returns current settings
// - GzipFile: read simple.mae.gz
```

- [ ] **Step 4: Update tests/CMakeLists.txt**

Add `cpp/test_oemaestro_reader.cpp` to test sources.

- [ ] **Step 5: Add OEMaestroReader.cpp to root CMakeLists.txt OEMAESTRO_SOURCES**

- [ ] **Step 6: Update umbrella header**

- [ ] **Step 7: Build and run tests**

```bash
cmake --build build
cd build && ctest --output-on-failure && cd ..
```

Expected: All OEMaestroReader tests pass.

- [ ] **Step 8: Commit**

```bash
git add include/oemaestro/OEMaestroReader.h src/OEMaestroReader.cpp \
    tests/cpp/test_oemaestro_reader.cpp tests/CMakeLists.txt \
    include/oemaestro/oemaestro.h CMakeLists.txt
git commit -m "feat: implement Layer 3 OEMaestroReader with conformer grouping"
```

---

## Task 9: Free Functions (OEReadMaestro)

**Files:**
- Create: `include/oemaestro/OEReadMaestro.h`
- Create: `src/OEReadMaestro.cpp`

- [ ] **Step 1: Create OEReadMaestro.h**

Four overloads as specified. Include appropriate headers.

- [ ] **Step 2: Create src/OEReadMaestro.cpp**

Iterator-returning overloads: simple construction + return (move).
Single-molecule overloads: construct `MaestroReader` + `MolConverter`, read one `MaestroMol`, convert directly into user's `mol`.

- [ ] **Step 3: Add a few tests to test_oemaestro_reader.cpp**

```cpp
TEST(OEReadMaestroTest, SingleMolOverload) {
    OEChem::OEGraphMol mol;
    bool ok = OEMaestro::OEReadMaestro(DATA_DIR + "/simple.mae", mol);
    ASSERT_TRUE(ok);
    EXPECT_GT(mol.NumAtoms(), 0);
}

TEST(OEReadMaestroTest, IteratorOverload) {
    auto reader = OEMaestro::OEReadMaestro(DATA_DIR + "/multi.mae");
    int count = 0;
    OEChem::OEMol mol;
    while (reader.Read(mol)) count++;
    EXPECT_EQ(count, 2);
}
```

- [ ] **Step 4: Add OEReadMaestro.cpp to root CMakeLists.txt OEMAESTRO_SOURCES**

- [ ] **Step 5: Update umbrella header**

- [ ] **Step 6: Build and run tests**

Expected: All tests pass.

- [ ] **Step 7: Commit**

```bash
git add include/oemaestro/OEReadMaestro.h src/OEReadMaestro.cpp \
    tests/cpp/test_oemaestro_reader.cpp \
    include/oemaestro/oemaestro.h CMakeLists.txt
git commit -m "feat: add OEReadMaestro free function overloads"
```

---

## Task 10: SWIG Interface

**Files:**
- Create: `swig/CMakeLists.txt`
- Create: `swig/oemaestro.i`

- [ ] **Step 1: Create swig/CMakeLists.txt**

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

- [ ] **Step 2: Create swig/oemaestro.i**

Structure (following oeselect/swig/oeselect.i exactly):

1. `%module _oemaestro`
2. `%{ ... %}` block with all includes
3. Forward declarations for OEChem types
4. `_SwigPyObjectCompat` struct and helper functions (`_oemaestro_is_oemolbase`, `_oemaestro_is_oemol`, `_oemaestro_extract_swig_ptr`) — adapted from oeselect
5. Add `_oemaestro_is_oeifstream` helper for oeifstream type checking
6. Typemaps for `OEChem::OEMolBase&`, `const OEChem::OEMolBase&`, `OEChem::OEMol&`, `oechem::oeifstream&`
7. STL includes: `std_string.i`, `std_vector.i`, `std_map.i`, `stdint.i`, `exception.i`
8. `%exception` block (from spec)
9. Enum definitions (copy from Enums.h)
10. `OEMaestroReaderConfig` struct
11. Error classes (for SWIG to see them)
12. `MaestroAtom`, `MaestroBond`, `MaestroMol` (low-level debug API)
13. `MaestroReader` class
14. `MolConverter` class
15. `OEMaestroReader` class — expose `Read()`, setters/getters, but **not** `SetConfTest` (handled in Python), **not** iterator (handled in Python), **not** move semantics
16. Single-molecule `OEReadMaestro` overloads (the `bool` return ones only)
17. **Do NOT expose** iterator-returning `OEReadMaestro` overloads (move-only return)
18. `%extend` blocks for `__repr__` on key types
19. Template instantiations as needed

Key: Use `%ignore` for methods that shouldn't be SWIG-wrapped (iterator methods, SetConfTest with raw pointer, move-only free functions).

- [ ] **Step 3: Build SWIG module**

```bash
cmake --preset default
cmake --build build
```

Expected: SWIG generates wrapper, compiles `_oemaestro.so` into `python/oemaestro/`.

- [ ] **Step 4: Smoke test the SWIG module**

Create a minimal `python/oemaestro/__init__.py` stub so the module is importable:

```python
# python/oemaestro/__init__.py (stub — will be replaced in Task 11)
from . import _oemaestro
```

Then verify import:

```bash
PYTHONPATH=python python -c "from oemaestro import _oemaestro; print('SWIG module loaded:', dir(_oemaestro))"
```

Expected: Module loads, prints list of wrapped symbols.

- [ ] **Step 5: Commit**

```bash
git add swig/ python/oemaestro/__init__.py
git commit -m "feat: add SWIG interface with cross-runtime typemaps"
```

---

## Task 11: Python Package (__init__.py)

**Files:**
- Create: `python/oemaestro/__init__.py`

- [ ] **Step 1: Create python/oemaestro/__init__.py**

Structure (following oeselect pattern):
1. Module docstring
2. `__version__` and `__version_info__`
3. `_ensure_library_compat()` — copied from oeselect, adapted for oemaestro paths
4. `_check_openeye_version()` — copied from oeselect
5. Import SWIG-generated bindings
6. `OEMaestroReader` Python wrapper class:
   - `__init__(self, source, config=None, conf_test=None)`: construct C++ reader, optionally set conf test
   - `__iter__` / `__next__`: iterate using `self._reader.Read(mol)`
   - `set_conf_test(conf_test)`: extract void* from OpenEye conf test object using `_SwigPyObjectCompat` pattern, call C++ helper
   - Delegated setters/getters
7. `OEReadMaestro(source, mol=None, **kwargs)`: convenience function
8. `__all__` list

- [ ] **Step 2: Build and verify import**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --build build
PYTHONPATH=python python -c "import oemaestro; print(oemaestro.__version__)"
```

Expected: Prints `0.1.0`.

- [ ] **Step 3: Commit**

```bash
git add python/
git commit -m "feat: add Python package with OEMaestroReader wrapper"
```

---

## Task 12: Python Tests

**Files:**
- Create: `tests/python/test_oemaestro.py`

- [ ] **Step 1: Create test_oemaestro.py**

```python
"""Unit tests for oemaestro Python bindings."""
import pytest

# Import guard — skip entire module if OpenEye not available
try:
    from openeye import oechem
except ImportError:
    pytest.skip("OpenEye Toolkits not available", allow_module_level=True)

@pytest.fixture
def data_dir():
    """Path to test data directory."""
    from pathlib import Path
    return str(Path(__file__).parent.parent / "data")

class TestOEMaestroReader:
    def test_iterate_simple(self, data_dir):
        from oemaestro import OEMaestroReader
        reader = OEMaestroReader(f"{data_dir}/simple.mae")
        mols = list(reader)
        assert len(mols) == 1
        assert mols[0].NumAtoms() == 9

    def test_iterate_multi(self, data_dir):
        from oemaestro import OEMaestroReader
        reader = OEMaestroReader(f"{data_dir}/multi.mae")
        mols = list(reader)
        assert len(mols) == 2

    def test_gzip(self, data_dir):
        from oemaestro import OEMaestroReader
        reader = OEMaestroReader(f"{data_dir}/simple.mae.gz")
        mols = list(reader)
        assert len(mols) == 1

    def test_residue_info(self, data_dir):
        from openeye import oechem
        from oemaestro import OEMaestroReader
        reader = OEMaestroReader(f"{data_dir}/protein.mae")
        mol = next(iter(reader))
        found_ala = False
        for atom in mol.GetAtoms():
            res = oechem.OEAtomGetResidue(atom)
            if res.GetName().strip() == "ALA":
                found_ala = True
                assert res.GetChainID() == "A"
        assert found_ala

class TestOEReadMaestro:
    def test_single_mol(self, data_dir):
        from openeye import oechem
        from oemaestro import OEReadMaestro
        mol = oechem.OEGraphMol()
        ok = OEReadMaestro(f"{data_dir}/simple.mae", mol)
        assert ok
        assert mol.NumAtoms() == 9

    def test_iterator_mode(self, data_dir):
        from oemaestro import OEReadMaestro
        reader = OEReadMaestro(f"{data_dir}/multi.mae")
        mols = list(reader)
        assert len(mols) == 2

class TestTagFormatting:
    def test_tag_all(self, data_dir):
        from openeye import oechem
        from oemaestro import OEMaestroReader, TAG_ALL
        reader = OEMaestroReader(f"{data_dir}/protein.mae")
        reader.set_tag_format(TAG_ALL)
        mol = next(iter(reader))
        # CT-level tags should have full Maestro key format
        tags = list(oechem.OEGetSDDataPairs(mol))
        if tags:
            # At least one tag should contain underscore-separated type_owner_name
            assert any('_' in t.GetTag() for t in tags)

    def test_tag_none(self, data_dir):
        from openeye import oechem
        from oemaestro import OEMaestroReader, TAG_NONE
        reader = OEMaestroReader(f"{data_dir}/protein.mae")
        reader.set_tag_format(TAG_NONE)
        mol = next(iter(reader))
        tags = list(oechem.OEGetSDDataPairs(mol))
        assert len(tags) == 0

class TestPerception:
    def test_perception_none(self, data_dir):
        from oemaestro import OEMaestroReader, PERCEPTION_NONE
        reader = OEMaestroReader(f"{data_dir}/simple.mae")
        reader.set_perception(PERCEPTION_NONE)
        mol = next(iter(reader))
        assert mol.NumAtoms() > 0

class TestSWIGTypemaps:
    def test_no_serialization(self, data_dir):
        """Verify OpenEye molecules pass through without serialization."""
        from openeye import oechem
        from oemaestro import OEReadMaestro
        mol = oechem.OEGraphMol()
        ok = OEReadMaestro(f"{data_dir}/simple.mae", mol)
        assert ok
        # Verify the molecule is a real OEGraphMol, not a proxy
        assert isinstance(mol, oechem.OEGraphMol)
        assert mol.NumAtoms() > 0

class TestEnums:
    def test_tag_bitmask(self):
        from oemaestro import TAG_TYPE, TAG_OWNER, TAG_NAME, TAG_ALL, TAG_NONE
        assert TAG_ALL == (TAG_TYPE | TAG_OWNER | TAG_NAME)
        assert TAG_NONE == 0

    def test_perception_bitmask(self):
        from oemaestro import (PERCEPTION_CONNECTIVITY, PERCEPTION_RINGS,
                                PERCEPTION_BOND_ORDERS, PERCEPTION_ALL, PERCEPTION_NONE)
        assert PERCEPTION_NONE == 0
        assert (PERCEPTION_ALL & PERCEPTION_CONNECTIVITY) != 0
```

- [ ] **Step 2: Run Python tests**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
PYTHONPATH=python pytest tests/python/ -v
```

Expected: All tests pass.

- [ ] **Step 3: Commit**

```bash
git add tests/python/
git commit -m "feat: add Python binding tests"
```

---

## Task 13: Build Script

**Files:**
- Create: `scripts/build_python.py`

- [ ] **Step 1: Copy and adapt from oeselect**

Copy `../oeselect/scripts/build_python.py`. Search-and-replace:
- `oeselect` → `oemaestro`
- `OESELECT` → `OEMAESTRO`
- Update version extraction to read from oemaestro's `pyproject.toml`
- Update wheel glob patterns

- [ ] **Step 2: Verify script runs**

```bash
python scripts/build_python.py --help
```

Expected: Help output with oemaestro-specific description.

- [ ] **Step 3: Commit**

```bash
git add scripts/
git commit -m "feat: add Python build script"
```

---

## Task 14: Final Integration Verification

- [ ] **Step 1: Clean build from scratch**

```bash
cd /Users/johnss51/Development/cpp/oemaestro
rm -rf build
cmake --preset default
cmake --build build
```

Expected: Full build succeeds (C++ lib, tests, SWIG module).

- [ ] **Step 2: Run all C++ tests**

```bash
cd build && ctest --output-on-failure && cd ..
```

Expected: All tests pass.

- [ ] **Step 3: Run all Python tests**

```bash
PYTHONPATH=python pytest tests/python/ -v
```

Expected: All tests pass.

- [ ] **Step 4: Verify pip install works**

```bash
pip install -e . --no-build-isolation \
    -C cmake.define.OPENEYE_ROOT=/Users/johnss51/Support/openeye/lib/openeye/toolkits/2025.2.1/macOS-14.8-clang++16-universal
python -c "from oemaestro import OEMaestroReader; print('OK')"
```

Expected: Installs and imports successfully.

- [ ] **Step 5: Commit any final fixes**

```bash
git status  # Review changes before staging
git add <specific-files-that-changed>
git commit -m "chore: final integration fixes"
```

Only commit if there are actual changes. Stage specific files, not `git add -A`.
