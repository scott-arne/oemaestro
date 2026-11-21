# OEReadMaestroDesignUnit Design Spec

## Overview

Add `OEMaestroDesignUnitReader` and `OEReadMaestroDesignUnit` to read Maestro files
directly into `OEBio::OEDesignUnit` objects. Each CT block produces one design unit
by splitting the molecule into protein, ligand, solvent, and cofactor components.

The API mirrors the existing `OEMaestroReader` / `OEReadMaestro` pattern. Default
component classification uses Maestro's `i_psp_ligand_atom` annotation for ligands
and PDB residue code sets for solvent/cofactor. Users can override any predicate
with custom `OEUnaryAtomPred` objects.

## Architecture

### Approach: Convert then split (Approach B)

1. Use existing `MaestroReader` → `MaestroMol` → `MolConverter` → `OEGraphMol` pipeline
2. Split the full molecule into four components using `OESubsetMol` with atom predicates
3. Construct `OEDesignUnit(protein, ligand, solvent, cofactors, OEDesignUnitComponents::Protein)`

The `OEBio::OEDesignUnit` constructor (verified in `oebio/api/oebio/designunit.h`):

```cpp
OEDesignUnit(const OEChem::OEMolBase& target,
             const OEChem::OEMolBase& ligand,
             const OEChem::OEMolBase& solvent = OEChem::OEGraphMol(),
             const OEChem::OEMolBase& cofactors = OEChem::OEGraphMol(),
             const unsigned targetID = OEDesignUnitComponents::Protein);
```

This reuses the entire existing pipeline. The splitting happens on `OEAtomBase` objects
where residue info and custom data are already set.

### Conformer grouping

Conformer grouping (`SetConfTest`) is intentionally not supported for design unit reading.
Design units are inherently single-structure entities — each CT block maps to one design
unit. This mirrors the `Read(OEMolBase&)` path of `OEMaestroReader`.

### Component classification (default, priority order)

1. **Ligand**: `atom->GetBoolData("is_ligand_atom") == true`
2. **Solvent**: Residue name (stripped) ∈ solvent codes set (excludes metals/ions — see below)
3. **Cofactor**: Residue name (stripped) ∈ cofactor codes set
4. **Protein**: Everything else (including metals like ZN, standard amino acids, etc.)

Residue name stripping: both leading and trailing whitespace are removed before lookup
(PDB residue names are often space-padded, e.g., `"ZN "` or `" ZN"`).

### Metal ion handling

Metal ions and common cations (NA, K, CA, MG, ZN, FE, etc.) are present in
`data/pdb_solvent_codes.txt` under the "COMMON CATIONS" section. However, the design
intent is that **metals stay in the protein component**. Therefore:

- The compiled solvent code set **excludes** the COMMON CATIONS section (lines 85-106)
- The compiled solvent code set also **excludes** the COMMON ANIONS section (lines 63-83)
  since simple ions (Cl-, SO4, PO4, etc.) are better classified with the protein
- The `data/pdb_solvent_codes.txt` file remains unchanged for reference; the exclusion
  is applied during code set compilation

Specifically, the following categories from `pdb_solvent_codes.txt` are included in the
solvent set: WATER, ORGANIC SOLVENTS, CRYOPROTECTANTS & POLYOLS, BUFFER MOLECULES,
DETERGENTS & ADDITIVES.

### Duplicate residue codes

`CIT` (citrate) appears in both `pdb_solvent_codes.txt` (buffer) and
`pdb_cofactor_codes.txt` (TCA cycle intermediate). Since solvent has higher priority
than cofactor, CIT will be classified as solvent. This is intentional — in crystallographic
structures, citrate is more commonly a buffer component than a true cofactor.

### Ligand atom detection

The `i_psp_ligand_atom` Maestro property is treated as a **structural property** (same
pattern as `i_m_secondary_structure`):

- Added to `STRUCTURAL_ATOM_PROPS` in `MaestroReader.cpp` (excluded from generic data tags)
- Parsed into `MaestroAtom.is_ligand_atom` boolean field
- `MolConverter` sets `atom->SetBoolData("is_ligand_atom", true)` for flagged atoms

This makes the ligand annotation immune to tag format settings (`TAG_NAME`, `TAG_ALL`, etc.).

When a Maestro file lacks `i_psp_ligand_atom` (common for non-Schrödinger sources), the
ligand component will simply be empty and all non-solvent/non-cofactor atoms flow to the
protein component. `OEDesignUnit::HasLigand()` will return false. No warning is emitted —
this is normal operation.

### Empty component handling

When `OESubsetMol` produces an empty molecule for a component (e.g., no solvent atoms),
the empty `OEGraphMol` is still passed to the `OEDesignUnit` constructor. The constructor
handles this correctly — `HasLigand()`, `HasSolvent()`, etc. return false for empty
components.

`GetBoolData("is_ligand_atom")` returns false when the key is not set on an atom. This
is safe and requires no explicit has-data check.

### Residue code sets

The solvent and cofactor PDB residue codes from `data/pdb_solvent_codes.txt` and
`data/pdb_cofactor_codes.txt` are embedded as compiled `std::unordered_set<std::string>`
constants in `ResidueClassifier.cpp`. No runtime file loading.

The text files use `CODE - Description` format. Only the code before ` - ` is extracted
(trimmed of whitespace). Lines starting with `##` are comments. The text files serve as
the source of truth; the compiled sets must be kept in sync manually when files are updated.

## API

### OEMaestroDesignUnitReader (mirrors OEMaestroReader)

```cpp
namespace OEMaestro {

class OEMaestroDesignUnitReader {
public:
    /// Construct from filename.
    explicit OEMaestroDesignUnitReader(const std::string& filename,
                                       OEMaestroReaderConfig config = {});

    /// Construct from oeifstream.
    explicit OEMaestroDesignUnitReader(OEPlatform::oeifstream& ifs,
                                       OEMaestroReaderConfig config = {});

    /// Read the next CT block as a design unit.
    /// Returns false at EOF.
    bool Read(OEBio::OEDesignUnit& du);

    /// Override the default ligand atom predicate.
    void SetLigandPredicate(const OEChem::OEUnaryAtomPred& pred);

    /// Override the default solvent atom predicate.
    void SetSolventPredicate(const OEChem::OEUnaryAtomPred& pred);

    /// Override the default cofactor atom predicate.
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
```

### OEReadMaestroDesignUnit (mirrors OEReadMaestro)

```cpp
namespace OEMaestro {

/// Creates a reader (C++ only, returns move-only object).
OEMaestroDesignUnitReader OEReadMaestroDesignUnit(
    const std::string& filename, OEMaestroReaderConfig config = {});

OEMaestroDesignUnitReader OEReadMaestroDesignUnit(
    OEPlatform::oeifstream& ifs, OEMaestroReaderConfig config = {});

/// Reads a single design unit from a file.
bool OEReadMaestroDesignUnit(const std::string& filename,
                              OEBio::OEDesignUnit& du,
                              OEMaestroReaderConfig config = {});

bool OEReadMaestroDesignUnit(OEPlatform::oeifstream& ifs,
                              OEBio::OEDesignUnit& du,
                              OEMaestroReaderConfig config = {});

}  // namespace OEMaestro
```

The factory-function overloads returning `OEMaestroDesignUnitReader` are C++ only
(not exposed via SWIG, consistent with `OEReadMaestro`).

### ResidueClassifier

```cpp
namespace OEMaestro {

/// Returns the set of PDB solvent residue codes.
const std::unordered_set<std::string>& GetSolventCodes();

/// Returns the set of PDB cofactor residue codes.
const std::unordered_set<std::string>& GetCofactorCodes();

/// Returns true if the residue name is a known solvent.
bool IsSolventResidue(const std::string& resname);

/// Returns true if the residue name is a known cofactor.
bool IsCofactorResidue(const std::string& resname);

}  // namespace OEMaestro
```

`ResidueClassifier` functions are not exposed via SWIG — they are internal utilities
for the design unit reader. Users who need to inspect classification should use the
predicate override mechanism.

### Default predicates (internal)

Three internal `OEUnaryAtomPred` subclasses:

- **`IsLigandAtom`**: Returns `atom->GetBoolData("is_ligand_atom")`
- **`IsSolventAtom`**: Gets `OEAtomGetResidue(atom).GetName()`, strips leading+trailing
  whitespace, checks `IsSolventResidue()`
- **`IsCofactorAtom`**: Same pattern with `IsCofactorResidue()`

The protein predicate is computed as `NOT(ligand OR solvent OR cofactor)` — it is not
a separate settable predicate.

## Build changes

### cmake-openeye

Add `OpenEye::OEBio` target to `FindOpenEye.cmake` (same pattern as other optional libs):

```cmake
find_openeye_library(OEBIO_LIBRARY oebio)
# ... create imported target OpenEye::OEBio with dependency on OpenEye::OEChem
```

OEBio is available as:
- `liboebio.a` in the static C++ SDK
- `liboebio-4.x.x.x.dylib` / `.so` in the openeye-toolkits Python package

### CMakeLists.txt

```cmake
target_link_libraries(oemaestro
    PUBLIC
        OpenEye::OEChem
        OpenEye::OEBio
    PRIVATE
        maeparser
)
```

OEBio is PUBLIC because `OEDesignUnit` appears in the public headers.

Add new source files to `OEMAESTRO_SOURCES`:
- `src/OEMaestroDesignUnitReader.cpp`
- `src/OEReadMaestroDesignUnit.cpp`
- `src/ResidueClassifier.cpp`

### SWIG

Add `%include` directives for the new headers.

The `OEBio::OEDesignUnit&` parameter in `Read()` requires a new SWIG typemap using the
same cross-runtime `_SwigPyObjectCompat` pattern as `OEMolBase&`. The typemap must:
- Accept a Python `oechem.OEDesignUnit` object (the Python class is in `oechem`, not `oebio`)
- Extract the underlying C++ `OEBio::OEDesignUnit*` via SWIG pointer
- Add a type-checking function `_oemaestro_is_oedesignunit` analogous to
  `_oemaestro_is_oemolbase`

Custom predicate setters (`SetLigandPredicate`, etc.) accept `OEUnaryAtomPred` references.
In Python, users pass OpenEye's built-in predicate objects (e.g., `oechem.OEIsHydrogen()`,
`oechem.OEHasResidueNumber(999)`). Python callables are not supported as predicates —
only C++ `OEUnaryAtomPred` subclasses accessible through the OpenEye Python bindings.

### Python wrapper

`python/oemaestro/__init__.py` exposes:
- `OEMaestroDesignUnitReader` class with `read()`, `__iter__`, `__next__`,
  `set_ligand_predicate()`, `set_solvent_predicate()`, `set_cofactor_predicate()`
- `OEReadMaestroDesignUnit(filename_or_stream, du, config=None)` convenience function
  (wraps the `bool Read(OEDesignUnit&)` path)

## Modified existing files

| File | Change |
|------|--------|
| `include/oemaestro/MaestroMol.h` | Add `bool is_ligand_atom = false` to `MaestroAtom` |
| `src/MaestroReader.cpp` | Add `i_psp_ligand_atom` to `STRUCTURAL_ATOM_PROPS`, parse into `is_ligand_atom` |
| `src/MolConverter.cpp` | Set `atom->SetBoolData("is_ligand_atom", true)` when `is_ligand_atom` is set |
| `include/oemaestro/oemaestro.h` | Include new headers |

## New files

| File | Purpose |
|------|---------|
| `include/oemaestro/OEMaestroDesignUnitReader.h` | Reader class header |
| `include/oemaestro/OEReadMaestroDesignUnit.h` | Free function header |
| `include/oemaestro/ResidueClassifier.h` | Solvent/cofactor lookup header |
| `src/OEMaestroDesignUnitReader.cpp` | Reader implementation |
| `src/OEReadMaestroDesignUnit.cpp` | Free function implementation |
| `src/ResidueClassifier.cpp` | Embedded residue code sets |

## Testing

- Test with `tests/data/8G66.maegz` and `/Users/johnss51/Downloads/test.maegz`
- Verify ligand atoms are correctly identified via `i_psp_ligand_atom`
- Verify solvent residues (HOH, etc.) go to solvent component
- Verify cofactor residues go to cofactor component
- Verify metals (ZN) remain in protein component
- Verify ions (NA, CL, etc.) remain in protein component
- Verify custom predicates override defaults
- Verify design unit `HasProtein()`, `HasLigand()`, `HasSolvent()` return correctly
- Verify atom counts: protein + ligand + solvent + cofactor == total
- Verify files without `i_psp_ligand_atom` produce DU with empty ligand
- Verify empty components produce valid DU (e.g., `HasSolvent()` returns false)
- Python tests via SWIG wrapper
