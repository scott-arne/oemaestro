# OEReadMaestroDesignUnit Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `OEMaestroDesignUnitReader` and `OEReadMaestroDesignUnit` to read Maestro files directly into `OEBio::OEDesignUnit` objects by splitting molecules into protein/ligand/solvent/cofactor components.

**Architecture:** Convert-then-split approach. Each CT block is read via the existing `MaestroReader` → `MolConverter` pipeline into an `OEGraphMol`, then split into four component molecules using `OESubsetMol` with atom predicates. The four components are assembled into an `OEDesignUnit` via its constructor. Ligand detection uses `i_psp_ligand_atom` Maestro annotation (treated as a structural property). Solvent/cofactor classification uses embedded PDB residue code sets.

**Tech Stack:** C++17, OpenEye OEChem/OEBio, GoogleTest, SWIG 4.x, Python 3.x

**Spec:** `docs/superpowers/specs/2026-03-25-design-unit-reader-design.md`

---

## File Structure

### New files

| File | Responsibility |
|------|---------------|
| `include/oemaestro/ResidueClassifier.h` | Public header: `GetSolventCodes()`, `GetCofactorCodes()`, `IsSolventResidue()`, `IsCofactorResidue()` |
| `src/ResidueClassifier.cpp` | Embedded `std::unordered_set<std::string>` constants for solvent/cofactor PDB codes |
| `include/oemaestro/OEMaestroDesignUnitReader.h` | Public header: `OEMaestroDesignUnitReader` class (pimpl, move-only) |
| `src/OEMaestroDesignUnitReader.cpp` | Reader implementation: predicate-based splitting, DU assembly |
| `include/oemaestro/OEReadMaestroDesignUnit.h` | Public header: free function overloads |
| `src/OEReadMaestroDesignUnit.cpp` | Free function implementation |
| `tests/cpp/test_residue_classifier.cpp` | Unit tests for residue classification |
| `tests/cpp/test_design_unit_reader.cpp` | Unit tests for DU reader and free functions |

### Modified files

| File | Change |
|------|--------|
| `include/oemaestro/MaestroMol.h` | Add `bool is_ligand_atom = false` to `MaestroAtom` |
| `src/MaestroReader.cpp` | Add `i_psp_ligand_atom` to `STRUCTURAL_ATOM_PROPS`, parse into `is_ligand_atom` |
| `src/MolConverter.cpp` | Set `atom->SetBoolData("is_ligand_atom", true)` when `is_ligand_atom` is set |
| `include/oemaestro/oemaestro.h` | Include new headers |
| `CMakeLists.txt` | Add new sources, link `OpenEye::OEBio` |
| `build/_deps/cmake_openeye-src/FindOpenEye.cmake` | Add `OpenEye::OEBio` target |
| `tests/CMakeLists.txt` | Add new test files |
| `swig/oemaestro.i` | Add `OEDesignUnit&` typemap, include new headers |
| `python/oemaestro/__init__.py` | Add `OEMaestroDesignUnitReader` class and `OEReadMaestroDesignUnit` function |

---

### Task 1: Add OpenEye::OEBio to FindOpenEye.cmake

**Files:**
- Modify: `build/_deps/cmake_openeye-src/FindOpenEye.cmake`

- [ ] **Step 1: Add OEBio library discovery and target**

After `find_openeye_library(OEFIZZCHEM_LIBRARY oefizzchem)` (line 118), add:

```cmake
find_openeye_library(OEBIO_LIBRARY oebio)
```

After the `OpenEye::OEGrid` block (after line 285), add:

```cmake
    # Optional: OEBio depends on OEChem
    if(OEBIO_LIBRARY)
        add_library(OpenEye::OEBio UNKNOWN IMPORTED)
        set_target_properties(OpenEye::OEBio PROPERTIES
            IMPORTED_LOCATION "${OEBIO_LIBRARY}"
            INTERFACE_INCLUDE_DIRECTORIES "${OPENEYE_INCLUDE_DIR}"
            INTERFACE_LINK_LIBRARIES "OpenEye::OEChem"
        )
        set(OpenEye_Bio_FOUND TRUE)
    endif()
```

Add `OEBIO_LIBRARY` to the `mark_as_advanced()` call.

- [ ] **Step 2: Verify cmake configure finds OEBio**

Run: `cd build && cmake .. --preset default 2>&1 | grep -i bio`
Expected: `OpenEye: Found versioned oebio: ...` or similar find message

- [ ] **Step 3: Commit**

```bash
git add build/_deps/cmake_openeye-src/FindOpenEye.cmake
git commit -m "build: add OpenEye::OEBio target to FindOpenEye.cmake"
```

---

### Task 2: Add `is_ligand_atom` to MaestroAtom IR

**Files:**
- Modify: `include/oemaestro/MaestroMol.h:25`
- Modify: `src/MaestroReader.cpp:14,117-148`
- Modify: `src/MolConverter.cpp:33-57`
- Modify: `swig/oemaestro.i:224` (MaestroAtom SWIG declaration)

- [ ] **Step 1: Add `is_ligand_atom` field to MaestroAtom**

In `include/oemaestro/MaestroMol.h`, after line 25 (`int secondary_structure = -1;`), add:

```cpp
    bool is_ligand_atom = false;  ///< True if Maestro i_psp_ligand_atom == 1
```

- [ ] **Step 2: Add `i_psp_ligand_atom` to STRUCTURAL_ATOM_PROPS and parse it**

In `src/MaestroReader.cpp`, add `"i_psp_ligand_atom"` to the `STRUCTURAL_ATOM_PROPS` set (line 14-19).

In the atom parsing section (after `ss_prop` on line 118), add:

```cpp
            auto ligand_prop =
                atom_block->getIntProperty("i_psp_ligand_atom");
```

In the per-atom loop (after the `secondary_structure` assignment around line 147), add:

```cpp
                if (ligand_prop && ligand_prop->isDefined(i))
                    atom.is_ligand_atom = ((*ligand_prop)[i] == 1);
```

- [ ] **Step 3: Set BoolData in MolConverter**

In `src/MolConverter.cpp`, inside the atom loop (after `OEAtomSetResidue` call on line 55), add:

```cpp
        if (atom.is_ligand_atom) {
            oeatom->SetBoolData("is_ligand_atom", true);
        }
```

- [ ] **Step 4: Update SWIG MaestroAtom declaration**

In `swig/oemaestro.i`, in the `MaestroAtom` struct (around line 213-226), add `bool is_ligand_atom` after `double occupancy` (the SWIG declaration omits `secondary_structure`):

```cpp
    double occupancy;
    bool is_ligand_atom;
    std::map<std::string, std::string> properties;
```

Note: SWIG declarations don't include default values.

- [ ] **Step 5: Build and run existing tests to verify no regressions**

Run: `cd build && cmake --build . && ctest --output-on-failure`
Expected: All existing tests pass. The new field has no effect on existing functionality (files without `i_psp_ligand_atom` leave it false by default).

- [ ] **Step 6: Commit**

```bash
git add include/oemaestro/MaestroMol.h src/MaestroReader.cpp src/MolConverter.cpp swig/oemaestro.i
git commit -m "feat: parse i_psp_ligand_atom Maestro annotation into is_ligand_atom"
```

---

### Task 3: Implement ResidueClassifier

**Files:**
- Create: `include/oemaestro/ResidueClassifier.h`
- Create: `src/ResidueClassifier.cpp`
- Create: `tests/cpp/test_residue_classifier.cpp`
- Modify: `CMakeLists.txt:60-67` (add source)
- Modify: `tests/CMakeLists.txt:11-16` (add test)

- [ ] **Step 1: Write the test file**

Create `tests/cpp/test_residue_classifier.cpp`:

```cpp
#include <gtest/gtest.h>
#include "oemaestro/ResidueClassifier.h"

TEST(ResidueClassifierTest, WaterIsSolvent) {
    EXPECT_TRUE(OEMaestro::IsSolventResidue("HOH"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue("DOD"));
}

TEST(ResidueClassifierTest, OrganicSolventsAreSolvent) {
    EXPECT_TRUE(OEMaestro::IsSolventResidue("GOL"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue("DMS"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue("EDO"));
}

TEST(ResidueClassifierTest, BuffersAreSolvent) {
    EXPECT_TRUE(OEMaestro::IsSolventResidue("TRS"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue("MES"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue("EPE"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue("CIT"));
}

TEST(ResidueClassifierTest, DetergentsAreSolvent) {
    EXPECT_TRUE(OEMaestro::IsSolventResidue("BME"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue("DTT"));
}

TEST(ResidueClassifierTest, MetalCationsAreNotSolvent) {
    EXPECT_FALSE(OEMaestro::IsSolventResidue("ZN"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("MG"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("CA"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("FE"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("NA"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("K"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("MN"));
}

TEST(ResidueClassifierTest, AnionsAreNotSolvent) {
    EXPECT_FALSE(OEMaestro::IsSolventResidue("CL"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("SO4"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("PO4"));
}

TEST(ResidueClassifierTest, NucleotideCofactors) {
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("NAD"));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("FAD"));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("ATP"));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("ADP"));
}

TEST(ResidueClassifierTest, HemeCofactors) {
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("HEM"));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("HEC"));
}

TEST(ResidueClassifierTest, CoenzymeCofactors) {
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("COA"));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("SAM"));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("PLP"));
}

TEST(ResidueClassifierTest, StandardAminoAcidsNotClassified) {
    EXPECT_FALSE(OEMaestro::IsSolventResidue("ALA"));
    EXPECT_FALSE(OEMaestro::IsCofactorResidue("ALA"));
    EXPECT_FALSE(OEMaestro::IsSolventResidue("GLY"));
    EXPECT_FALSE(OEMaestro::IsCofactorResidue("GLY"));
}

TEST(ResidueClassifierTest, WhitespaceStripping) {
    // PDB residue names are often space-padded
    EXPECT_TRUE(OEMaestro::IsSolventResidue("HOH "));
    EXPECT_TRUE(OEMaestro::IsSolventResidue(" HOH"));
    EXPECT_TRUE(OEMaestro::IsSolventResidue(" HOH "));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("HEM "));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue(" HEM"));
}

TEST(ResidueClassifierTest, CITInBothSets) {
    // CIT appears in both data files. Both lookup functions return true.
    // Priority enforcement (solvent wins) is handled in the IsCofactorAtom predicate,
    // not in the ResidueClassifier functions themselves.
    EXPECT_TRUE(OEMaestro::IsSolventResidue("CIT"));
    EXPECT_TRUE(OEMaestro::IsCofactorResidue("CIT"));
}

TEST(ResidueClassifierTest, GetSolventCodesNonEmpty) {
    const auto& codes = OEMaestro::GetSolventCodes();
    EXPECT_GT(codes.size(), 40u);  // Plenty of solvents
    EXPECT_TRUE(codes.count("HOH"));
    EXPECT_FALSE(codes.count("ZN"));
}

TEST(ResidueClassifierTest, GetCofactorCodesNonEmpty) {
    const auto& codes = OEMaestro::GetCofactorCodes();
    EXPECT_GT(codes.size(), 50u);  // Plenty of cofactors
    EXPECT_TRUE(codes.count("HEM"));
}
```

- [ ] **Step 2: Create the header**

Create `include/oemaestro/ResidueClassifier.h`:

```cpp
#ifndef OEMAESTRO_RESIDUECLASSIFIER_H
#define OEMAESTRO_RESIDUECLASSIFIER_H

#include <string>
#include <unordered_set>

namespace OEMaestro {

/// Returns the set of PDB solvent residue codes.
///
/// Excludes metal cations and simple anions (these stay in the protein component).
/// Includes: water, organic solvents, cryoprotectants, buffers, detergents.
///
/// :returns: Const reference to the solvent code set.
const std::unordered_set<std::string>& GetSolventCodes();

/// Returns the set of PDB cofactor residue codes.
///
/// Includes: nucleotide cofactors, coenzymes, hemes, iron-sulfur clusters,
/// sugar cofactors, lipid cofactors, and other common cofactors.
///
/// :returns: Const reference to the cofactor code set.
const std::unordered_set<std::string>& GetCofactorCodes();

/// Returns true if the residue name (after whitespace stripping) is a known solvent.
///
/// :param resname: PDB residue name (leading/trailing whitespace is stripped).
/// :returns: True if the residue is a known solvent.
bool IsSolventResidue(const std::string& resname);

/// Returns true if the residue name (after whitespace stripping) is a known cofactor.
///
/// :param resname: PDB residue name (leading/trailing whitespace is stripped).
/// :returns: True if the residue is a known cofactor.
bool IsCofactorResidue(const std::string& resname);

}  // namespace OEMaestro

#endif  // OEMAESTRO_RESIDUECLASSIFIER_H
```

- [ ] **Step 3: Implement ResidueClassifier.cpp**

Create `src/ResidueClassifier.cpp`:

```cpp
#include "oemaestro/ResidueClassifier.h"

#include <algorithm>

namespace OEMaestro {

static std::string StripWhitespace(const std::string& s) {
    auto start = s.find_first_not_of(" \t\n\r");
    if (start == std::string::npos) return "";
    auto end = s.find_last_not_of(" \t\n\r");
    return s.substr(start, end - start + 1);
}

const std::unordered_set<std::string>& GetSolventCodes() {
    // From data/pdb_solvent_codes.txt
    // Includes: WATER, ORGANIC SOLVENTS, CRYOPROTECTANTS & POLYOLS,
    //           BUFFER MOLECULES, DETERGENTS & ADDITIVES
    // Excludes: COMMON ANIONS, COMMON CATIONS (metals/ions stay in protein)
    static const std::unordered_set<std::string> codes = {
        // WATER
        "HOH", "DOD",
        // ORGANIC SOLVENTS
        "MOH", "EOH", "IPA", "1BO", "TBU", "SBT", "ACE", "ACN", "CCN",
        "DMS", "DMF", "THF", "DOX", "DIO", "BEN", "TOL", "CXE", "12P",
        "TCE", "MRD",
        // CRYOPROTECTANTS & POLYOLS
        "GOL", "EDO", "MPD", "PGE", "PEG", "PG4", "PGO", "P6G", "1PE",
        "2PE", "P33", "PG0", "15P", "XPE", "PDO", "PIG", "BU1", "BU2",
        "BU3",
        // BUFFER MOLECULES
        "TRS", "MES", "EPE", "CIT", "TAR", "IMD", "CAC", "POP", "MPO",
        "ADA", "BIC", "NHE", "BTB", "B3P",
        // DETERGENTS & ADDITIVES
        "BME", "DTT", "SDS", "LDA", "BOG", "OLC", "PLM", "MYR", "LMT",
        "C8E", "UNX", "UNL",
    };
    return codes;
}

const std::unordered_set<std::string>& GetCofactorCodes() {
    // From data/pdb_cofactor_codes.txt
    static const std::unordered_set<std::string> codes = {
        // NUCLEOTIDE COFACTORS
        "NAD", "NAI", "NAP", "NDP", "FAD", "FMN", "ATP", "ADP", "AMP",
        "GTP", "GDP", "GMP", "CTP", "CDP", "CMP", "UTP", "UDP", "UMP",
        "TTP", "ANP", "ACP", "AGS", "GNP", "GSP", "ADN",
        // COENZYMES & VITAMIN-DERIVED COFACTORS
        "COA", "ACO", "SAM", "SAH", "PLP", "PMP", "TPP", "THM", "BTN",
        "H4B", "THG", "FOL", "MTX", "ASC", "RBF", "NCN", "NCA", "UQ",
        "MQ7", "PHQ", "RET", "REA",
        // HEME & PORPHYRINS
        "HEM", "HEC", "HEA", "HEB", "BCL", "CLA", "CLB", "BPH", "PHO",
        "SRM",
        // IRON-SULFUR CLUSTER LIGANDS
        "SF4", "FES", "F3S",
        // SUGAR NUCLEOTIDES & SUGAR COFACTORS
        // (UDP already listed above)
        "A2G", "NAG", "BMA", "MAN", "GAL", "GLC", "FUC", "SIA", "BGC",
        // LIPID COFACTORS
        "LPX", "CDL", "PLC", "PE", "PS",
        // OTHER COMMON COFACTORS & SUBSTRATES
        "GSH", "GDS", "HEZ", "CRO", "AKG", "OAA", "PYR", "MAL", "FUM",
        "CIT", "IPE", "FPP", "GPP",
    };
    return codes;
}

bool IsSolventResidue(const std::string& resname) {
    return GetSolventCodes().count(StripWhitespace(resname)) > 0;
}

bool IsCofactorResidue(const std::string& resname) {
    return GetCofactorCodes().count(StripWhitespace(resname)) > 0;
}

}  // namespace OEMaestro
```

- [ ] **Step 4: Add source to CMakeLists.txt**

In `CMakeLists.txt`, add `src/ResidueClassifier.cpp` to `OEMAESTRO_SOURCES` (after line 66):

```cmake
set(OEMAESTRO_SOURCES
    src/MaestroMol.cpp
    src/MaestroReader.cpp
    src/MolConverter.cpp
    src/StreamAdapter.cpp
    src/OEMaestroReader.cpp
    src/OEReadMaestro.cpp
    src/ResidueClassifier.cpp
)
```

- [ ] **Step 5: Add test to tests/CMakeLists.txt**

Add `cpp/test_residue_classifier.cpp` to the `oemaestro_tests` sources (after line 15):

```cmake
add_executable(oemaestro_tests
    cpp/test_main.cpp
    cpp/test_maestro_mol.cpp
    cpp/test_maestro_reader.cpp
    cpp/test_mol_converter.cpp
    cpp/test_oemaestro_reader.cpp
    cpp/test_residue_classifier.cpp
)
```

- [ ] **Step 6: Build and run tests**

Run: `cd build && cmake .. --preset default && cmake --build . && ctest --output-on-failure`
Expected: All tests pass, including the new ResidueClassifier tests.

- [ ] **Step 7: Commit**

```bash
git add include/oemaestro/ResidueClassifier.h src/ResidueClassifier.cpp tests/cpp/test_residue_classifier.cpp CMakeLists.txt tests/CMakeLists.txt
git commit -m "feat: add ResidueClassifier with embedded solvent/cofactor PDB code sets"
```

---

### Task 4: Implement OEMaestroDesignUnitReader

**Files:**
- Create: `include/oemaestro/OEMaestroDesignUnitReader.h`
- Create: `src/OEMaestroDesignUnitReader.cpp`
- Modify: `CMakeLists.txt:60-68` (add source, link OEBio)

- [ ] **Step 1: Create the header**

Create `include/oemaestro/OEMaestroDesignUnitReader.h`:

```cpp
#ifndef OEMAESTRO_OEMAESTRODESIGNUNITREADER_H
#define OEMAESTRO_OEMAESTRODESIGNUNITREADER_H

#include <memory>
#include <string>

#include <oechem.h>
#include <oebio.h>

#include "oemaestro/Enums.h"

namespace OEMaestro {

/// High-level reader that produces OpenEye OEDesignUnit objects from Maestro files.
///
/// Each CT block is read as a full molecule, then split into protein, ligand,
/// solvent, and cofactor components using atom predicates. Default classification:
///
/// - **Ligand**: atoms with ``is_ligand_atom`` BoolData (from ``i_psp_ligand_atom``)
/// - **Solvent**: residue name in PDB solvent code set (excludes metals/ions)
/// - **Cofactor**: residue name in PDB cofactor code set
/// - **Protein**: everything else
///
/// Custom predicates can override any component classification.
///
/// Example::
///
///     OEMaestroDesignUnitReader reader("prepared.mae");
///     OEBio::OEDesignUnit du;
///     while (reader.Read(du)) {
///         // process du
///     }
class OEMaestroDesignUnitReader {
public:
    /// Constructs a reader from a filename.
    ///
    /// :param filename: Path to a Maestro file (.mae, .mae.gz, .maegz).
    /// :param config: Reader configuration for tag format and perception.
    /// :raises MaestroParseError: If the file cannot be opened.
    explicit OEMaestroDesignUnitReader(const std::string& filename,
                                       OEMaestroReaderConfig config = {});

    /// Constructs a reader from an OpenEye oeifstream.
    ///
    /// :param ifs: An open OpenEye input file stream.
    /// :param config: Reader configuration for tag format and perception.
    /// :raises MaestroParseError: If the stream is invalid.
    explicit OEMaestroDesignUnitReader(OEPlatform::oeifstream& ifs,
                                       OEMaestroReaderConfig config = {});

    /// Reads the next CT block as a design unit.
    ///
    /// :param du: OEDesignUnit to populate.
    /// :returns: True if a design unit was read, false at EOF.
    bool Read(OEBio::OEDesignUnit& du);

    /// Overrides the default ligand atom predicate.
    ///
    /// :param pred: Unary atom predicate that returns true for ligand atoms.
    void SetLigandPredicate(const OEChem::OEUnaryAtomPred& pred);

    /// Overrides the default solvent atom predicate.
    ///
    /// :param pred: Unary atom predicate that returns true for solvent atoms.
    void SetSolventPredicate(const OEChem::OEUnaryAtomPred& pred);

    /// Overrides the default cofactor atom predicate.
    ///
    /// :param pred: Unary atom predicate that returns true for cofactor atoms.
    void SetCofactorPredicate(const OEChem::OEUnaryAtomPred& pred);

    void SetPerception(OEMaestroPerception perception);
    void SetTagFormat(OEMaestroTag tags);
    OEMaestroPerception GetPerception() const;
    OEMaestroTag GetTagFormat() const;
    OEMaestroReaderConfig GetConfig() const;

    ~OEMaestroDesignUnitReader();
    OEMaestroDesignUnitReader(const OEMaestroDesignUnitReader&) = delete;
    OEMaestroDesignUnitReader& operator=(const OEMaestroDesignUnitReader&) = delete;
    OEMaestroDesignUnitReader(OEMaestroDesignUnitReader&&) noexcept;
    OEMaestroDesignUnitReader& operator=(OEMaestroDesignUnitReader&&) noexcept;

private:
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_OEMAESTRODESIGNUNITREADER_H
```

- [ ] **Step 2: Implement the reader**

Create `src/OEMaestroDesignUnitReader.cpp`:

```cpp
#include "oemaestro/OEMaestroDesignUnitReader.h"
#include "oemaestro/MaestroReader.h"
#include "oemaestro/MolConverter.h"
#include "oemaestro/ResidueClassifier.h"
#include "oemaestro/StreamAdapter.h"
#include "oemaestro/Error.h"

namespace OEMaestro {

// --- Default predicates ---

class IsLigandAtom : public OEChem::OEUnaryAtomPred {
public:
    bool operator()(const OEChem::OEAtomBase& atom) const override {
        return atom.GetBoolData("is_ligand_atom");
    }
    OEChem::OEUnaryAtomPred* CreateCopy() const override {
        return new IsLigandAtom(*this);
    }
};

class IsSolventAtom : public OEChem::OEUnaryAtomPred {
public:
    bool operator()(const OEChem::OEAtomBase& atom) const override {
        OEChem::OEResidue res = OEChem::OEAtomGetResidue(atom);
        return IsSolventResidue(res.GetName());
    }
    OEChem::OEUnaryAtomPred* CreateCopy() const override {
        return new IsSolventAtom(*this);
    }
};

class IsCofactorAtom : public OEChem::OEUnaryAtomPred {
public:
    bool operator()(const OEChem::OEAtomBase& atom) const override {
        OEChem::OEResidue res = OEChem::OEAtomGetResidue(atom);
        std::string name = res.GetName();
        // Cofactor only if NOT already classified as solvent (solvent has priority)
        return IsCofactorResidue(name) && !IsSolventResidue(name);
    }
    OEChem::OEUnaryAtomPred* CreateCopy() const override {
        return new IsCofactorAtom(*this);
    }
};

// --- Impl ---

struct OEMaestroDesignUnitReader::Impl {
    std::unique_ptr<MaestroReader> reader;
    MolConverter converter;
    MaestroMol maestro_buf;
    std::unique_ptr<StreamAdapter> stream_adapter;

    OEChem::OEUnaryAtomPred* ligand_pred;
    OEChem::OEUnaryAtomPred* solvent_pred;
    OEChem::OEUnaryAtomPred* cofactor_pred;

    Impl(const std::string& filename, OEMaestroReaderConfig config)
        : converter(config.tags, config.perception),
          ligand_pred(new IsLigandAtom()),
          solvent_pred(new IsSolventAtom()),
          cofactor_pred(new IsCofactorAtom()) {
        reader = std::make_unique<MaestroReader>(filename);
    }

    Impl(OEPlatform::oeifstream& ifs, OEMaestroReaderConfig config)
        : converter(config.tags, config.perception),
          ligand_pred(new IsLigandAtom()),
          solvent_pred(new IsSolventAtom()),
          cofactor_pred(new IsCofactorAtom()) {
        stream_adapter = std::make_unique<StreamAdapter>(ifs);
        auto stream_ptr = std::shared_ptr<std::istream>(
            stream_adapter.get(), [](std::istream*) {});
        reader = std::make_unique<MaestroReader>(stream_ptr);
    }

    ~Impl() {
        delete ligand_pred;
        delete solvent_pred;
        delete cofactor_pred;
    }

    bool Read(OEBio::OEDesignUnit& du) {
        if (!reader->Read(maestro_buf))
            return false;

        OEChem::OEGraphMol full_mol;
        converter.Convert(maestro_buf, full_mol);

        // Build the protein predicate: NOT(ligand OR solvent OR cofactor)
        OEChem::OEOrAtom non_protein(*ligand_pred, *solvent_pred);
        OEChem::OEOrAtom any_component(non_protein, *cofactor_pred);
        OEChem::OENotAtom protein_pred(any_component);

        // Split into components
        OEChem::OEGraphMol protein, ligand, solvent, cofactors;
        OEChem::OESubsetMol(protein, full_mol, protein_pred);
        OEChem::OESubsetMol(ligand, full_mol, *ligand_pred);
        OEChem::OESubsetMol(solvent, full_mol, *solvent_pred);
        OEChem::OESubsetMol(cofactors, full_mol, *cofactor_pred);

        // Preserve title on the protein component
        protein.SetTitle(full_mol.GetTitle());

        du = OEBio::OEDesignUnit(protein, ligand, solvent, cofactors,
                                  OEBio::OEDesignUnitComponents::Protein);
        return true;
    }
};

OEMaestroDesignUnitReader::OEMaestroDesignUnitReader(
    const std::string& filename, OEMaestroReaderConfig config)
    : pimpl_(std::make_unique<Impl>(filename, config)) {}

OEMaestroDesignUnitReader::OEMaestroDesignUnitReader(
    OEPlatform::oeifstream& ifs, OEMaestroReaderConfig config)
    : pimpl_(std::make_unique<Impl>(ifs, config)) {}

bool OEMaestroDesignUnitReader::Read(OEBio::OEDesignUnit& du) {
    return pimpl_->Read(du);
}

void OEMaestroDesignUnitReader::SetLigandPredicate(
    const OEChem::OEUnaryAtomPred& pred) {
    delete pimpl_->ligand_pred;
    pimpl_->ligand_pred = pred.CreateCopy();
}

void OEMaestroDesignUnitReader::SetSolventPredicate(
    const OEChem::OEUnaryAtomPred& pred) {
    delete pimpl_->solvent_pred;
    pimpl_->solvent_pred = pred.CreateCopy();
}

void OEMaestroDesignUnitReader::SetCofactorPredicate(
    const OEChem::OEUnaryAtomPred& pred) {
    delete pimpl_->cofactor_pred;
    pimpl_->cofactor_pred = pred.CreateCopy();
}

void OEMaestroDesignUnitReader::SetPerception(OEMaestroPerception perception) {
    pimpl_->converter.SetPerception(perception);
}

void OEMaestroDesignUnitReader::SetTagFormat(OEMaestroTag tags) {
    pimpl_->converter.SetTagFormat(tags);
}

OEMaestroPerception OEMaestroDesignUnitReader::GetPerception() const {
    return pimpl_->converter.GetPerception();
}

OEMaestroTag OEMaestroDesignUnitReader::GetTagFormat() const {
    return pimpl_->converter.GetTagFormat();
}

OEMaestroReaderConfig OEMaestroDesignUnitReader::GetConfig() const {
    return {pimpl_->converter.GetTagFormat(), pimpl_->converter.GetPerception()};
}

OEMaestroDesignUnitReader::~OEMaestroDesignUnitReader() = default;
OEMaestroDesignUnitReader::OEMaestroDesignUnitReader(
    OEMaestroDesignUnitReader&&) noexcept = default;
OEMaestroDesignUnitReader& OEMaestroDesignUnitReader::operator=(
    OEMaestroDesignUnitReader&&) noexcept = default;

}  // namespace OEMaestro
```

- [ ] **Step 3: Add source to CMakeLists.txt and link OEBio**

Add `src/OEMaestroDesignUnitReader.cpp` to `OEMAESTRO_SOURCES`.

Change `target_link_libraries` to add `OpenEye::OEBio` as PUBLIC:

```cmake
target_link_libraries(oemaestro
    PUBLIC
        OpenEye::OEChem
        OpenEye::OEBio
    PRIVATE
        maeparser
)
```

- [ ] **Step 4: Build to verify compilation**

Run: `cd build && cmake .. --preset default && cmake --build .`
Expected: Compiles without errors.

- [ ] **Step 5: Commit**

```bash
git add include/oemaestro/OEMaestroDesignUnitReader.h src/OEMaestroDesignUnitReader.cpp CMakeLists.txt
git commit -m "feat: add OEMaestroDesignUnitReader with predicate-based component splitting"
```

---

### Task 5: Implement OEReadMaestroDesignUnit free functions

**Files:**
- Create: `include/oemaestro/OEReadMaestroDesignUnit.h`
- Create: `src/OEReadMaestroDesignUnit.cpp`
- Modify: `CMakeLists.txt:60-69` (add source)

- [ ] **Step 1: Create the header**

Create `include/oemaestro/OEReadMaestroDesignUnit.h`:

```cpp
#ifndef OEMAESTRO_OEREADMAESTRODESIGNUNIT_H
#define OEMAESTRO_OEREADMAESTRODESIGNUNIT_H

#include <string>

#include <oechem.h>
#include <oebio.h>

#include "oemaestro/Enums.h"
#include "oemaestro/OEMaestroDesignUnitReader.h"

namespace OEMaestro {

/// Creates a design unit reader from a filename (C++ only, returns move-only object).
///
/// :param filename: Path to a Maestro file (.mae, .mae.gz, .maegz).
/// :param config: Reader configuration for tag format and perception.
/// :returns: OEMaestroDesignUnitReader object for iteration.
OEMaestroDesignUnitReader OEReadMaestroDesignUnit(
    const std::string& filename, OEMaestroReaderConfig config = {});

/// Creates a design unit reader from an oeifstream (C++ only, returns move-only object).
///
/// :param ifs: An open OpenEye input file stream.
/// :param config: Reader configuration for tag format and perception.
/// :returns: OEMaestroDesignUnitReader object for iteration.
OEMaestroDesignUnitReader OEReadMaestroDesignUnit(
    OEPlatform::oeifstream& ifs, OEMaestroReaderConfig config = {});

/// Reads a single design unit from a file.
///
/// :param filename: Path to a Maestro file (.mae, .mae.gz, .maegz).
/// :param du: OEDesignUnit to populate.
/// :param config: Reader configuration for tag format and perception.
/// :returns: True if a design unit was read, false at EOF or error.
bool OEReadMaestroDesignUnit(const std::string& filename,
                              OEBio::OEDesignUnit& du,
                              OEMaestroReaderConfig config = {});

/// Reads a single design unit from an oeifstream.
///
/// :param ifs: An open OpenEye input file stream.
/// :param du: OEDesignUnit to populate.
/// :param config: Reader configuration for tag format and perception.
/// :returns: True if a design unit was read, false at EOF or error.
bool OEReadMaestroDesignUnit(OEPlatform::oeifstream& ifs,
                              OEBio::OEDesignUnit& du,
                              OEMaestroReaderConfig config = {});

}  // namespace OEMaestro

#endif  // OEMAESTRO_OEREADMAESTRODESIGNUNIT_H
```

- [ ] **Step 2: Implement the free functions**

Create `src/OEReadMaestroDesignUnit.cpp`:

```cpp
#include "oemaestro/OEReadMaestroDesignUnit.h"

namespace OEMaestro {

OEMaestroDesignUnitReader OEReadMaestroDesignUnit(
    const std::string& filename, OEMaestroReaderConfig config) {
    return OEMaestroDesignUnitReader(filename, config);
}

OEMaestroDesignUnitReader OEReadMaestroDesignUnit(
    OEPlatform::oeifstream& ifs, OEMaestroReaderConfig config) {
    return OEMaestroDesignUnitReader(ifs, config);
}

bool OEReadMaestroDesignUnit(const std::string& filename,
                              OEBio::OEDesignUnit& du,
                              OEMaestroReaderConfig config) {
    OEMaestroDesignUnitReader reader(filename, config);
    return reader.Read(du);
}

bool OEReadMaestroDesignUnit(OEPlatform::oeifstream& ifs,
                              OEBio::OEDesignUnit& du,
                              OEMaestroReaderConfig config) {
    OEMaestroDesignUnitReader reader(ifs, config);
    return reader.Read(du);
}

}  // namespace OEMaestro
```

- [ ] **Step 3: Add source to CMakeLists.txt**

Add `src/OEReadMaestroDesignUnit.cpp` to `OEMAESTRO_SOURCES`.

- [ ] **Step 4: Build to verify compilation**

Run: `cd build && cmake .. --preset default && cmake --build .`
Expected: Compiles without errors.

- [ ] **Step 5: Commit**

```bash
git add include/oemaestro/OEReadMaestroDesignUnit.h src/OEReadMaestroDesignUnit.cpp CMakeLists.txt
git commit -m "feat: add OEReadMaestroDesignUnit free functions"
```

---

### Task 6: Add C++ tests for OEMaestroDesignUnitReader

**Files:**
- Create: `tests/cpp/test_design_unit_reader.cpp`
- Modify: `tests/CMakeLists.txt`

- [ ] **Step 1: Write the tests**

Create `tests/cpp/test_design_unit_reader.cpp`:

```cpp
#include <gtest/gtest.h>
#include "oemaestro/OEMaestroDesignUnitReader.h"
#include "oemaestro/OEReadMaestroDesignUnit.h"
#include "oemaestro/OEMaestroReader.h"
#include "oemaestro/Error.h"
#include <oechem.h>
#include <oebio.h>

static const std::string DATA_DIR = TEST_DATA_DIR;

// --- Tests using 8G66.maegz (known protein + ligand + solvent structure) ---

TEST(DesignUnitReaderTest, ReadSingleDU) {
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/8G66.maegz");
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader.Read(du));
    EXPECT_TRUE(du.HasProtein());
}

TEST(DesignUnitReaderTest, ProteinHasAtoms) {
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/8G66.maegz");
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader.Read(du));
    OEChem::OEGraphMol protein;
    du.GetProtein(protein);
    EXPECT_GT(protein.NumAtoms(), 0u);
}

TEST(DesignUnitReaderTest, SolventDetected) {
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/8G66.maegz");
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader.Read(du));
    // 8G66 contains HOH residues
    EXPECT_TRUE(du.HasSolvent());
    OEChem::OEGraphMol solvent;
    du.GetSolvent(solvent);
    EXPECT_GT(solvent.NumAtoms(), 0u);
}

TEST(DesignUnitReaderTest, AtomCountConservation) {
    // protein + ligand + solvent + cofactor == total
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/8G66.maegz");
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader.Read(du));

    OEChem::OEGraphMol protein, ligand, solvent, cofactors;
    du.GetProtein(protein);
    du.GetLigand(ligand);
    du.GetSolvent(solvent);
    du.GetCofactors(cofactors);

    unsigned total_from_du = protein.NumAtoms() + ligand.NumAtoms() +
                             solvent.NumAtoms() + cofactors.NumAtoms();

    // Read same structure as a plain mol to get total
    OEChem::OEGraphMol full_mol;
    OEMaestro::OEMaestroReader mol_reader(DATA_DIR + "/8G66.maegz");
    ASSERT_TRUE(mol_reader.Read(full_mol));

    EXPECT_EQ(total_from_du, full_mol.NumAtoms());
}

TEST(DesignUnitReaderTest, EOFReturnsFalse) {
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/simple.mae");
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader.Read(du));   // First CT
    EXPECT_FALSE(reader.Read(du));  // EOF
}

TEST(DesignUnitReaderTest, MultipleStructures) {
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/multi.mae");
    OEBio::OEDesignUnit du;
    int count = 0;
    while (reader.Read(du)) count++;
    EXPECT_EQ(count, 2);
}

TEST(DesignUnitReaderTest, MetalsStayInProtein) {
    // 8G66 contains ZN -- it should be in protein, not solvent
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/8G66.maegz");
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader.Read(du));

    OEChem::OEGraphMol solvent;
    du.GetSolvent(solvent);

    // Check no zinc in solvent
    for (OESystem::OEIter<OEChem::OEAtomBase> ai = solvent.GetAtoms(); ai; ++ai) {
        EXPECT_NE(ai->GetAtomicNum(), 30u) << "Zinc found in solvent component";
    }
}

TEST(DesignUnitReaderTest, MoveConstruct) {
    OEMaestro::OEMaestroDesignUnitReader reader1(DATA_DIR + "/8G66.maegz");
    OEMaestro::OEMaestroDesignUnitReader reader2(std::move(reader1));
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader2.Read(du));
    EXPECT_TRUE(du.HasProtein());
}

// --- OEReadMaestroDesignUnit free function tests ---

TEST(OEReadMaestroDesignUnitTest, SingleDUOverload) {
    OEBio::OEDesignUnit du;
    bool ok = OEMaestro::OEReadMaestroDesignUnit(DATA_DIR + "/8G66.maegz", du);
    ASSERT_TRUE(ok);
    EXPECT_TRUE(du.HasProtein());
}

TEST(OEReadMaestroDesignUnitTest, IteratorOverload) {
    auto reader = OEMaestro::OEReadMaestroDesignUnit(DATA_DIR + "/multi.mae");
    int count = 0;
    OEBio::OEDesignUnit du;
    while (reader.Read(du)) count++;
    EXPECT_EQ(count, 2);
}

TEST(OEReadMaestroDesignUnitTest, NonexistentFile) {
    OEBio::OEDesignUnit du;
    bool ok = false;
    try {
        ok = OEMaestro::OEReadMaestroDesignUnit("/nonexistent.mae", du);
    } catch (...) {
        ok = false;
    }
    EXPECT_FALSE(ok);
}

// --- Custom predicate test ---

TEST(DesignUnitReaderTest, CustomLigandPredicate) {
    // Use a predicate that classifies all hydrogen atoms as ligand
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/simple.mae");
    reader.SetLigandPredicate(OEChem::OEIsHydrogen());
    OEBio::OEDesignUnit du;
    ASSERT_TRUE(reader.Read(du));

    OEChem::OEGraphMol ligand;
    du.GetLigand(ligand);
    // All atoms in ligand should be hydrogen
    for (OESystem::OEIter<OEChem::OEAtomBase> ai = ligand.GetAtoms(); ai; ++ai) {
        EXPECT_EQ(ai->GetAtomicNum(), 1u);
    }
    EXPECT_TRUE(du.HasLigand());
}

// --- Config passthrough tests ---

TEST(DesignUnitReaderTest, PerceptionConfig) {
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/simple.mae");
    reader.SetPerception(OEMaestro::PERCEPTION_NONE);
    EXPECT_EQ(reader.GetPerception(), OEMaestro::PERCEPTION_NONE);
}

TEST(DesignUnitReaderTest, TagFormatConfig) {
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/simple.mae");
    reader.SetTagFormat(OEMaestro::TAG_NAME);
    EXPECT_EQ(reader.GetTagFormat(), OEMaestro::TAG_NAME);
}

TEST(DesignUnitReaderTest, GetConfig) {
    OEMaestro::OEMaestroReaderConfig cfg;
    cfg.tags = OEMaestro::TAG_NAME;
    cfg.perception = OEMaestro::PERCEPTION_NONE;
    OEMaestro::OEMaestroDesignUnitReader reader(DATA_DIR + "/simple.mae", cfg);
    auto config = reader.GetConfig();
    EXPECT_EQ(config.tags, OEMaestro::TAG_NAME);
    EXPECT_EQ(config.perception, OEMaestro::PERCEPTION_NONE);
}
```

- [ ] **Step 2: Add test file to tests/CMakeLists.txt**

Add `cpp/test_design_unit_reader.cpp` to `oemaestro_tests` sources.

- [ ] **Step 2.5: Verify test data files exist**

Run: `ls tests/data/8G66.maegz`
If 8G66.maegz is missing, copy it: `cp /path/to/8G66.maegz tests/data/`
The 8G66 structure is a protein with ZN ions, HOH waters, and ligand — ideal for testing all component classification paths. If unavailable, adapt the tests to use existing test data (e.g., `simple.mae`, `multi.mae`) but some DU-specific assertions (solvent, metals) won't be testable.

- [ ] **Step 3: Build and run all tests**

Run: `cd build && cmake .. --preset default && cmake --build . && ctest --output-on-failure`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add tests/cpp/test_design_unit_reader.cpp tests/CMakeLists.txt
git commit -m "test: add C++ tests for OEMaestroDesignUnitReader"
```

---

### Task 7: Update umbrella header and SWIG bindings

**Files:**
- Modify: `include/oemaestro/oemaestro.h`
- Modify: `swig/oemaestro.i`

- [ ] **Step 1: Update umbrella header**

In `include/oemaestro/oemaestro.h`, add before the closing `#endif`:

```cpp
#include "oemaestro/ResidueClassifier.h"
#include "oemaestro/OEMaestroDesignUnitReader.h"
#include "oemaestro/OEReadMaestroDesignUnit.h"
```

- [ ] **Step 2: Add OEDesignUnit& typemap to SWIG**

In `swig/oemaestro.i`, add `OEBio::OEDesignUnit` forward declaration after the `OEChem` declarations (around line 24):

```cpp
namespace OEBio {
    class OEDesignUnit;
}
```

Add a new `#include` in the `%{ %}` block:

```cpp
#include "oemaestro/ResidueClassifier.h"
#include "oemaestro/OEMaestroDesignUnitReader.h"
#include "oemaestro/OEReadMaestroDesignUnit.h"

#include <oebio.h>
```

Add the type check function after `_oemaestro_extract_swig_ptr` (around line 68):

```cpp
static PyObject* _oemaestro_oe_designunit_type = NULL;

static bool _oemaestro_is_oedesignunit(PyObject* obj) {
    if (!_oemaestro_oe_designunit_type) {
        PyObject* mod = PyImport_ImportModule("openeye.oechem");
        if (mod) {
            _oemaestro_oe_designunit_type = PyObject_GetAttrString(mod, "OEDesignUnit");
            Py_DECREF(mod);
        }
        if (!_oemaestro_oe_designunit_type) return false;
    }
    return PyObject_IsInstance(obj, _oemaestro_oe_designunit_type) == 1;
}
```

Add typemaps for `OEBio::OEDesignUnit&` (after the `const OEChem::OEMolBase&` typemap block, around line 122):

```cpp
// ============================================================================
// Typemap for OEBio::OEDesignUnit& (non-const)
// ============================================================================
%typemap(in) OEBio::OEDesignUnit& (void *argp = 0, int res = 0) {
    res = SWIG_ConvertPtr($input, &argp, $descriptor, 0);
    if (!SWIG_IsOK(res)) {
        if (_oemaestro_is_oedesignunit($input)) {
            argp = _oemaestro_extract_swig_ptr($input);
            if (argp) res = SWIG_OK;
        }
    }
    if (!SWIG_IsOK(res)) {
        SWIG_exception_fail(SWIG_ArgError(res), "Expected OEDesignUnit object.");
    }
    if (!argp) {
        SWIG_exception_fail(SWIG_NullReferenceError, "Null OEDesignUnit reference.");
    }
    $1 = reinterpret_cast< $1_ltype >(argp);
}

%typemap(typecheck, precedence=10) OEBio::OEDesignUnit& {
    void *vptr = 0;
    int res = SWIG_ConvertPtr($input, &vptr, $descriptor, SWIG_POINTER_NO_NULL);
    $1 = SWIG_IsOK(res) ? 1 : _oemaestro_is_oedesignunit($input) ? 1 : 0;
}
```

Add the `OEUnaryAtomPred` forward declaration and typemap. After the OEBio forward declaration:

```cpp
namespace OEChem {
    class OEUnaryAtomPred;
}
```

Add typemap for `const OEChem::OEUnaryAtomPred&`:

```cpp
// ============================================================================
// Typemap for const OEChem::OEUnaryAtomPred& (predicate objects)
// ============================================================================
%{
static PyObject* _oemaestro_oe_unaryatompred_type = NULL;

static bool _oemaestro_is_oeunaryatompred(PyObject* obj) {
    if (!_oemaestro_oe_unaryatompred_type) {
        PyObject* mod = PyImport_ImportModule("openeye.oechem");
        if (mod) {
            _oemaestro_oe_unaryatompred_type = PyObject_GetAttrString(mod, "OEUnaryAtomPred");
            Py_DECREF(mod);
        }
        if (!_oemaestro_oe_unaryatompred_type) return false;
    }
    return PyObject_IsInstance(obj, _oemaestro_oe_unaryatompred_type) == 1;
}
%}

%typemap(in) const OEChem::OEUnaryAtomPred& (void *argp = 0, int res = 0) {
    res = SWIG_ConvertPtr($input, &argp, $descriptor, 0);
    if (!SWIG_IsOK(res)) {
        if (_oemaestro_is_oeunaryatompred($input)) {
            argp = _oemaestro_extract_swig_ptr($input);
            if (argp) res = SWIG_OK;
        }
    }
    if (!SWIG_IsOK(res)) {
        SWIG_exception_fail(SWIG_ArgError(res), "Expected OEUnaryAtomPred object.");
    }
    if (!argp) {
        SWIG_exception_fail(SWIG_NullReferenceError, "Null OEUnaryAtomPred reference.");
    }
    $1 = reinterpret_cast< $1_ltype >(argp);
}

%typemap(typecheck, precedence=10) const OEChem::OEUnaryAtomPred& {
    void *vptr = 0;
    int res = SWIG_ConvertPtr($input, &vptr, $descriptor, SWIG_POINTER_NO_NULL);
    $1 = SWIG_IsOK(res) ? 1 : _oemaestro_is_oeunaryatompred($input) ? 1 : 0;
}
```

Add the DU reader class and free function declarations at the end of the `namespace OEMaestro` block (before `} // namespace OEMaestro`):

```cpp
// ============================================================================
// OEMaestroDesignUnitReader
// ============================================================================

%ignore OEMaestroDesignUnitReader(const OEMaestroDesignUnitReader&);
%ignore OEMaestroDesignUnitReader::operator=(const OEMaestroDesignUnitReader&);
%ignore OEMaestroDesignUnitReader::operator=(OEMaestroDesignUnitReader&&);

class OEMaestroDesignUnitReader {
public:
    explicit OEMaestroDesignUnitReader(const std::string& filename,
                                       OEMaestroReaderConfig config = OEMaestroReaderConfig());

    bool Read(OEBio::OEDesignUnit& du);

    void SetLigandPredicate(const OEChem::OEUnaryAtomPred& pred);
    void SetSolventPredicate(const OEChem::OEUnaryAtomPred& pred);
    void SetCofactorPredicate(const OEChem::OEUnaryAtomPred& pred);

    void SetPerception(OEMaestroPerception perception);
    void SetTagFormat(OEMaestroTag tags);
    OEMaestroPerception GetPerception() const;
    OEMaestroTag GetTagFormat() const;
    OEMaestroReaderConfig GetConfig() const;

    ~OEMaestroDesignUnitReader();
    OEMaestroDesignUnitReader(OEMaestroDesignUnitReader&&) noexcept;
};

// ============================================================================
// Single-DU OEReadMaestroDesignUnit (SWIG-exposed overloads)
// ============================================================================
bool OEReadMaestroDesignUnit(const std::string& filename,
                              OEBio::OEDesignUnit& du,
                              OEMaestroReaderConfig config = OEMaestroReaderConfig());
```

Add Python `__repr__` extension:

```cpp
%extend OEMaestro::OEMaestroDesignUnitReader {
%pythoncode %{
def __repr__(self):
    config = self.GetConfig()
    return f"OEMaestroDesignUnitReader(tags={config.tags}, perception={config.perception})"
%}
}
```

- [ ] **Step 3: Build to verify SWIG generation**

Run: `cd build && cmake .. --preset default && cmake --build .`
Expected: Compiles without errors.

- [ ] **Step 4: Commit**

```bash
git add include/oemaestro/oemaestro.h swig/oemaestro.i
git commit -m "feat: add SWIG bindings for OEMaestroDesignUnitReader and OEDesignUnit typemap"
```

---

### Task 8: Add Python wrapper

**Files:**
- Modify: `python/oemaestro/__init__.py`

- [ ] **Step 1: Add imports and wrapper class**

In `python/oemaestro/__init__.py`, add to the SWIG imports (around line 158):

```python
from .oemaestro import (
    # ... existing imports ...
    # DU reader
    OEMaestroDesignUnitReader as _CppOEMaestroDesignUnitReader,
    OEReadMaestroDesignUnit as _CppOEReadMaestroDesignUnit,
)
```

Add the Python wrapper class and function after the existing `OEReadMaestro` function:

```python
class OEMaestroDesignUnitReader:
    """High-level Python reader for Maestro files as design units.

    Wraps the C++ OEMaestroDesignUnitReader and provides Pythonic iteration.
    Each iteration yields an ``oechem.OEDesignUnit`` populated from one CT block.

    :param source: Path to a Maestro file (.mae, .mae.gz, .maegz).
    :param config: Optional OEMaestroReaderConfig for tag format and perception.

    Example::

        from oemaestro import OEMaestroDesignUnitReader
        for du in OEMaestroDesignUnitReader("prepared.mae"):
            protein = oechem.OEGraphMol()
            du.GetProtein(protein)
            print(protein.NumAtoms())
    """

    def __init__(self, source, config=None):
        if config is not None:
            self._reader = _CppOEMaestroDesignUnitReader(source, config)
        else:
            self._reader = _CppOEMaestroDesignUnitReader(source)

    def __iter__(self):
        return self

    def __next__(self):
        from openeye import oechem
        du = oechem.OEDesignUnit()
        if self._reader.Read(du):
            return du
        raise StopIteration

    def read(self, du):
        """Read the next design unit into the provided OEDesignUnit.

        :param du: An OpenEye OEDesignUnit object to populate.
        :returns: True if a design unit was read, False at EOF.
        """
        return self._reader.Read(du)

    def set_ligand_predicate(self, pred):
        """Override the default ligand atom predicate.

        :param pred: An OpenEye OEUnaryAtomPred object.
        """
        self._reader.SetLigandPredicate(pred)

    def set_solvent_predicate(self, pred):
        """Override the default solvent atom predicate.

        :param pred: An OpenEye OEUnaryAtomPred object.
        """
        self._reader.SetSolventPredicate(pred)

    def set_cofactor_predicate(self, pred):
        """Override the default cofactor atom predicate.

        :param pred: An OpenEye OEUnaryAtomPred object.
        """
        self._reader.SetCofactorPredicate(pred)

    def set_perception(self, perception):
        """Set the perception bitmask.

        :param perception: OEMaestroPerception bitmask value.
        """
        self._reader.SetPerception(perception)

    def set_tag_format(self, tags):
        """Set the tag format bitmask.

        :param tags: OEMaestroTag bitmask value.
        """
        self._reader.SetTagFormat(tags)

    def get_perception(self):
        """Get the current perception bitmask."""
        return self._reader.GetPerception()

    def get_tag_format(self):
        """Get the current tag format bitmask."""
        return self._reader.GetTagFormat()

    def get_config(self):
        """Get the current reader configuration."""
        return self._reader.GetConfig()

    def __repr__(self):
        config = self._reader.GetConfig()
        return f"OEMaestroDesignUnitReader(tags={config.tags}, perception={config.perception})"


def OEReadMaestroDesignUnit(source, du=None, config=None):
    """Read design units from a Maestro file.

    When called with a design unit argument, reads a single DU into it
    and returns True/False. When called without, returns an
    OEMaestroDesignUnitReader for iteration.

    :param source: Path to a Maestro file (.mae, .mae.gz, .maegz).
    :param du: Optional OEDesignUnit to populate (single-read mode).
    :param config: Optional OEMaestroReaderConfig.
    :returns: bool (single-read mode) or OEMaestroDesignUnitReader (iterator mode).

    Example::

        from openeye import oechem
        from oemaestro import OEReadMaestroDesignUnit

        # Single design unit
        du = oechem.OEDesignUnit()
        ok = OEReadMaestroDesignUnit("prepared.mae", du)

        # Iterator
        for du in OEReadMaestroDesignUnit("multi.mae"):
            print(du.HasLigand())
    """
    if du is not None:
        if config is not None:
            return _CppOEReadMaestroDesignUnit(source, du, config)
        return _CppOEReadMaestroDesignUnit(source, du)
    return OEMaestroDesignUnitReader(source, config=config)
```

Add the new names to `__all__`:

```python
__all__ = [
    # ... existing entries ...
    "OEMaestroDesignUnitReader",
    "OEReadMaestroDesignUnit",
]
```

- [ ] **Step 2: Build the Python package**

Run: `cd /Users/johnss51/Development/cpp/oemaestro && pip install --config-settings editable_mode=compat -e python/`
Expected: Builds and installs successfully.

- [ ] **Step 3: Quick smoke test**

Run:
```bash
python -c "
from openeye import oechem
from oemaestro import OEMaestroDesignUnitReader, OEReadMaestroDesignUnit
du = oechem.OEDesignUnit()
ok = OEReadMaestroDesignUnit('tests/data/8G66.maegz', du)
print(f'Read: {ok}, HasProtein: {du.HasProtein()}, HasSolvent: {du.HasSolvent()}')
protein = oechem.OEGraphMol()
du.GetProtein(protein)
print(f'Protein atoms: {protein.NumAtoms()}')
"
```
Expected: Prints read status and atom counts without errors.

- [ ] **Step 4: Commit**

```bash
git add python/oemaestro/__init__.py
git commit -m "feat: add Python OEMaestroDesignUnitReader and OEReadMaestroDesignUnit"
```

---

### Task 9: Version bump and final verification

**Files:**
- Modify: Version files via `scripts/version.py`

- [ ] **Step 1: Bump version**

Run: `python scripts/version.py bump minor`
This bumps 0.1.1 → 0.2.0 across all files.

- [ ] **Step 2: Full build and test**

Run: `cd build && cmake .. --preset default && cmake --build . && ctest --output-on-failure`
Expected: All tests pass (existing + new).

- [ ] **Step 3: Python integration test with real data**

Run:
```bash
python -c "
from openeye import oechem
from oemaestro import OEMaestroDesignUnitReader

# Test with multi-structure file
count = 0
for du in OEMaestroDesignUnitReader('/Users/johnss51/Downloads/test.maegz'):
    protein = oechem.OEGraphMol()
    du.GetProtein(protein)
    ligand = oechem.OEGraphMol()
    du.GetLigand(ligand)
    solvent = oechem.OEGraphMol()
    du.GetSolvent(solvent)
    print(f'DU {count}: protein={protein.NumAtoms()}, ligand={ligand.NumAtoms()}, '
          f'solvent={solvent.NumAtoms()}, has_ligand={du.HasLigand()}')
    count += 1
print(f'Total design units: {count}')
"
```
Expected: Prints component atom counts for each structure.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "feat: bump version to 0.2.0 for OEReadMaestroDesignUnit release"
```
