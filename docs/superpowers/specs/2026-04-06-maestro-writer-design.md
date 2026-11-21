# Maestro Writer Design Specification

**Date:** 2026-04-06
**Version:** 0.1.0
**Project:** oemaestro
**Depends on:** oemaestro v0.4.3 (reader), maeparser v1.3.2

## Overview

Add Maestro file writing (`.mae`, `.mae.gz`, `.maegz`) to oemaestro. Converts OpenEye molecules (`OEMolBase`) to Maestro format with maximum compatibility — OpenEye structural perception maps to the corresponding standard Maestro data tags. The writer mirrors the existing three-layer reader architecture using the `MaestroMol` IR as the bidirectional interchange format.

**Design principle:** Write only what's already on the molecule. No automatic perception or property computation during writing.

### IR Changes Required

The `MaestroAtom` struct must be extended with two new fields to support round-trip of isotope and partial charge data:

```cpp
struct MaestroAtom {
    // ... existing fields ...
    int isotope = 0;              ///< Isotope number (0 = natural abundance)
    double partial_charge = 0.0;  ///< Partial atomic charge
};
```

The reader (`MaestroReader`) must also be updated to populate these fields from `i_m_isotope` and `r_m_partial_charge` during parsing, and both keys must be added to the structural property exclusion set (so they are not duplicated in the `properties` map).

## Architecture

```
OEMolBase ──► MolConverter::Convert() ──► MaestroMol ──► MaestroWriter::Write() ──► .mae file
              (Layer 2)                    (IR)           (Layer 1)

OEMaestroWriter (Layer 3) orchestrates the above, iterating conformers.
OEWriteMaestro free functions provide one-shot convenience.
```

### Layer Summary

| Layer | Class | Responsibility |
|-------|-------|----------------|
| 1 | `MaestroWriter` | MaestroMol → maeparser Block → file via `schrodinger::mae::Writer` |
| 2 | `MolConverter` | OEMolBase → MaestroMol (new overloads, reverse of existing read path) |
| 3 | `OEMaestroWriter` | High-level API: conformer expansion, oeofstream support |
| Utility | `OEMaestroTagConverter` | Bidirectional data tag key conversion |
| Free functions | `OEWriteMaestro` | One-shot write convenience |

## 1. OEMaestroTagConverter

New utility class that encapsulates all data tag formatting logic. Replaces the current `FormatTagName` in `MolConverter`. Serves both reader and writer.

**Header:** `include/oemaestro/OEMaestroTagConverter.h`

```cpp
class OEMaestroTagConverter {
public:
    /// Construct with tag format bitmask and default owner for inference.
    explicit OEMaestroTagConverter(OEMaestroTag tags = TAG_ALL,
                                   const std::string& default_owner = "user");

    // --- Low-level key conversion ---

    /// Convert a full Maestro key (t_o_d) to a formatted key per the tag bitmask.
    std::string ToFormatted(const std::string& maestro_key) const;

    /// Convert a formatted key back to full Maestro t_o_d key.
    /// type_hint: OE data type char ('i','r','s','b') when type prefix is missing.
    std::string ToMaestroTag(const std::string& formatted_key,
                             char type_hint = '\0') const;

    /// Check if a key is in full t_o_d format.
    static bool IsFullMaestroKey(const std::string& key);

    // --- High-level bulk conversion ---

    /// Convert MaestroMol properties → OEMolBase generic data.
    /// Applies tag formatting per the bitmask. Sets typed OE data
    /// (SetIntData/SetDoubleData/SetStringData) based on the type prefix.
    void FromMaestro(const MaestroMol& src, OEMolBase& dst) const;

    /// Convert OEMolBase generic data → MaestroMol properties.
    /// Reconstructs full t_o_d keys via ToMaestroTag.
    /// For single-conformer usage (active conformer only).
    void ToMaestro(const OEMolBase& src, MaestroMol& dst) const;

    /// Convert OEMolBase generic data → vector of MaestroMol (one per conformer).
    /// Shared connectivity/topology, per-conformer coordinates and
    /// conformer-level generic data become separate MaestroMol instances.
    void ToMaestro(const OEMolBase& src, std::vector<MaestroMol>& dst) const;

    // --- Accessors ---
    OEMaestroTag GetTags() const;
    void SetTags(OEMaestroTag tags);
    const std::string& GetDefaultOwner() const;
    void SetDefaultOwner(const std::string& owner);

private:
    OEMaestroTag tags_;
    std::string default_owner_;
};
```

### Key Behaviors

- `IsFullMaestroKey("r_m_x_coord")` → `true`
- `IsFullMaestroKey("x_coord")` → `false`
- `ToMaestroTag("pdb_tfactor", 'r')` → `"r_user_pdb_tfactor"` (inferred type, default owner)
- `ToMaestroTag("r_m_pdb_tfactor")` → `"r_m_pdb_tfactor"` (already full, passthrough)
- `ToMaestroTag("m_pdb_tfactor", 'r')` → `"r_m_pdb_tfactor"` (owner present, type inferred)

### Reader Refactoring

`MolConverter` drops its `FormatTagName` method and internal `tags_` field. It holds an `OEMaestroTagConverter` and delegates data tag operations to it. The `FromMaestro` method replaces the scattered `set_typed_data` calls currently in `MolConverter::Convert`.

## 2. MolConverter — Write Direction

`MolConverter` gains overloaded `Convert` methods for the write direction. Argument order follows OpenEye convention: `(dst, src)`.

```cpp
class MolConverter {
public:
    MolConverter(OEMaestroTag tags = TAG_ALL,
                 OEMaestroPerception perception = PERCEPTION_ALL);

    // Read direction: MaestroMol → OEMolBase (existing, argument order updated)
    void Convert(OEMolBase& dst, const MaestroMol& src) const;

    // Write direction: OEMolBase → MaestroMol (single conformer / active conformer)
    void Convert(MaestroMol& dst, const OEMolBase& src) const;

    // Write direction: OEMolBase → vector<MaestroMol> (one per conformer)
    void Convert(std::vector<MaestroMol>& dst, const OEMolBase& src) const;

private:
    OEMaestroTagConverter tag_converter_;  // replaces tags_ field
    OEMaestroPerception perception_;
};
```

**Note:** The existing `Convert` call sites throughout the codebase will have their argument order updated to `(dst, src)`.

### Write-Direction Extraction (OEMolBase → MaestroMol)

The `Convert` methods clear the destination `MaestroMol` (via `Clear()`) before populating it.

**Atom structural fields → MaestroAtom fields (always written):**
- `OEAtomBase::GetAtomicNum()` → `MaestroAtom::atomic_number` → `i_m_atomic_number`
- Conformer coordinates → `MaestroAtom::x/y/z` → `r_m_x_coord/y_coord/z_coord`
- `OEAtomBase::GetFormalCharge()` → `MaestroAtom::formal_charge` → `i_m_formal_charge` (only if non-zero)
- `OEAtomBase::GetIsotope()` → `MaestroAtom::isotope` → `i_m_isotope` (only if non-zero)
- `OEAtomBase::GetPartialCharge()` → `MaestroAtom::partial_charge` → `r_m_partial_charge` (only if non-zero)

**Residue fields → MaestroAtom fields (written if OEResidue data present):**
- `OEResidue::GetName()` → `MaestroAtom::atom_name` → `s_m_pdb_atom_name`
- `OEResidue::GetResidueName()` → `MaestroAtom::residue_name` → `s_m_pdb_residue_name`
- `OEResidue::GetResidueNumber()` → `MaestroAtom::residue_number` → `i_m_residue_number`
- `OEResidue::GetChainID()` → `MaestroAtom::chain_id` → `s_m_chain_name`
- `OEResidue::GetInsertCode()` → `MaestroAtom::insert_code` → `s_m_insertion_code` (only if non-empty)
- `OEResidue::GetBFactor()` → `MaestroAtom::bfactor` → `r_m_pdb_tfactor` (only if non-zero)
- `OEResidue::GetOccupancy()` → `MaestroAtom::occupancy` → `r_m_pdb_occupancy` (only if non-zero)
- `OEResidue::GetSecondaryStructure()` → `MaestroAtom::secondary_structure` → `i_m_secondary_structure` (only if != -1)

**Ligand atom flag:** `MaestroAtom::is_ligand_atom` is written as `i_psp_ligand_atom` (value 1) if true. On read, it was populated from this same Maestro key. This provides round-trip fidelity for design unit workflows.

**Bond fields → MaestroBond fields (always written):**
- `OEBondBase::GetBgnIdx()` → `MaestroBond::atom1_index` (0-based, matching IR convention)
- `OEBondBase::GetEndIdx()` → `MaestroBond::atom2_index` (0-based, matching IR convention)
- `OEBondBase::GetOrder()` → `MaestroBond::order`

Note: The 0-based → 1-based index conversion for `i_m_from`/`i_m_to` Maestro tags happens in `MaestroWriter::BuildBondBlock`, not in `MolConverter`.

**CT-level properties:**
- `s_m_title` ← `OEMolBase::GetTitle()`
- Generic data pairs ← reconstructed via `OEMaestroTagConverter::ToMaestroTag`

**Multi-conformer overload:** Iterates `GetConfs()`. Each conformer produces one `MaestroMol` with its own coordinates. Molecule-level generic data is copied to every `MaestroMol::ct_properties`. Conformer-level generic data goes to that conformer's `MaestroMol::ct_properties` only. Atom structural fields (atomic number, formal charge, residue info) are shared across all output `MaestroMol` instances.

**What is NOT written:**
- No perception is run. If `GetFormalCharge()` returns 0 because perception was never run, 0 is omitted.
- No computation of derived tags (TPSA, logP, H-bond counts, mol weight, formula, ring counts, etc.) unless they're already present as generic data on the molecule.

## 3. MaestroWriter (Layer 1)

Converts `MaestroMol` into maeparser `Block` objects and writes them to file. Uses a pimpl pattern to keep maeparser (a private dependency) out of the public header.

**Header:** `include/oemaestro/MaestroWriter.h`

```cpp
/// Unscoped enum for consistency with OEMaestroTag and OEMaestroPerception.
enum OEMaestroWriteMode : unsigned int {
    WRITE_CREATE = 0,   // Overwrite/create new file (writes header block)
    WRITE_APPEND = 1    // Append CT blocks to existing file (no header)
};

class MaestroWriter {
public:
    /// Construct from filename. Compression inferred from extension.
    explicit MaestroWriter(const std::string& filename,
                           OEMaestroWriteMode mode = WRITE_CREATE);

    /// Construct from shared ostream (for oeofstream adapter).
    explicit MaestroWriter(std::shared_ptr<std::ostream> stream,
                           OEMaestroWriteMode mode = WRITE_CREATE);

    ~MaestroWriter();

    // Move-only (matches MaestroReader)
    MaestroWriter(MaestroWriter&&) noexcept;
    MaestroWriter& operator=(MaestroWriter&&) noexcept;
    MaestroWriter(const MaestroWriter&) = delete;
    MaestroWriter& operator=(const MaestroWriter&) = delete;

    /// Write a single MaestroMol as one CT block.
    bool Write(const MaestroMol& mol);

    /// Flush and close the underlying stream.
    void Close();

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};
```

### Implementation Strategy (maeparser Writer Constraints)

The maeparser `schrodinger::mae::Writer` has three constraints that affect our design:

1. **Always writes header:** The `Writer` constructor unconditionally calls `write_opening_block()`. There is no way to suppress it.
2. **No Close()/flush():** Flushing occurs on `Writer` destruction only.
3. **`write()` returns void:** No direct success/failure indication.

**CREATE mode:** Uses `schrodinger::mae::Writer` directly (filename or stream constructor). The header block is written automatically.

**APPEND mode:** Does NOT use `schrodinger::mae::Writer`. Instead, opens the file in append mode (`std::ios::app`), and calls `Block::write(ostream&)` directly on each CT block. This bypasses the header emission entirely. Falls back to CREATE behavior if the file doesn't exist or is empty.

**Close():** Destroys the internal `Writer` (CREATE mode) or flushes the raw ostream (APPEND mode). Sets a closed flag; subsequent `Write()` calls throw `OEMaestroError`.

**Write() return value:** After calling `Writer::write()` or `Block::write()`, checks `ostream::fail()` on the underlying stream (stored alongside the `Writer` in the pimpl). Returns false on stream failure, true on success.

### BuildBlock Logic

1. Create `Block("f_m_ct")`
2. Set CT-level properties from `MaestroMol::ct_properties` (type-aware: `i_` → `setIntProperty`, `r_` → `setRealProperty`, `s_` → `setStringProperty`, `b_` → `setBoolProperty`)
3. Set `s_m_title` from `MaestroMol::title`
4. Build and attach `m_atom` indexed block with structural columns (atomic number, coords, formal charge, partial charge, residue fields) plus per-atom `properties` map entries
5. Build and attach `m_bond` indexed block with `i_m_from`, `i_m_to`, `i_m_order` (0-based → 1-based conversion)

**IndexedBlock construction note:** maeparser's `IndexedProperty` constructor takes a `vector<T>&` and swaps out its contents (ownership transfer). The `BuildAtomBlock`/`BuildBondBlock` methods must pre-allocate column vectors of the correct size and surrender them to the `IndexedProperty` constructors.

### Compression

Filename constructor checks for `.gz`/`.maegz` extension. If compressed, wraps the output in a gzip-compressed stream (using the same approach maeparser uses internally for the Reader, or via `boost::iostreams` if needed).

**APPEND + gzip limitation:** APPEND mode with `.mae.gz` files is not supported in the initial implementation. Appending to a gzip file requires either decompression/recompression or concatenated gzip members (which maeparser's reader may not handle). `MaestroWriter` throws `OEMaestroError` if APPEND mode is requested with a compressed filename. This can be revisited if needed.

## 4. OEMaestroWriter (Layer 3)

High-level public API. Orchestrates `MolConverter` and `MaestroWriter`.

**Header:** `include/oemaestro/OEMaestroWriter.h`

```cpp
/// Writer configuration. Lives in Enums.h alongside OEMaestroReaderConfig.
/// Shown here for reference; actual home is include/oemaestro/Enums.h.
class OEMaestroWriterConfig {
public:
    OEMaestroWriterConfig() = default;

    OEMaestroWriterConfig(OEMaestroTag tags, OEMaestroWriteMode mode,
                          const std::string& default_owner = "user")
        : tags_(tags), mode_(mode), default_owner_(default_owner) {}

    void SetTags(OEMaestroTag tags) { tags_ = tags; }
    OEMaestroTag GetTags() const { return tags_; }

    void SetMode(OEMaestroWriteMode mode) { mode_ = mode; }
    OEMaestroWriteMode GetMode() const { return mode_; }

    void SetDefaultOwner(const std::string& owner) { default_owner_ = owner; }
    const std::string& GetDefaultOwner() const { return default_owner_; }

private:
    OEMaestroTag tags_ = TAG_ALL;
    OEMaestroWriteMode mode_ = WRITE_CREATE;
    std::string default_owner_ = "user";
};

class OEMaestroWriter {
public:
    /// Construct from filename.
    explicit OEMaestroWriter(const std::string& filename,
                             OEMaestroWriteMode mode = WRITE_CREATE);

    /// Construct from filename with config.
    OEMaestroWriter(const std::string& filename,
                    const OEMaestroWriterConfig& config);

    /// Construct from oeofstream.
    explicit OEMaestroWriter(OEPlatform::oeofstream& ofs,
                             OEMaestroWriteMode mode = WRITE_CREATE);

    /// Construct from oeofstream with config.
    OEMaestroWriter(OEPlatform::oeofstream& ofs,
                    const OEMaestroWriterConfig& config);

    ~OEMaestroWriter();

    // Move-only
    OEMaestroWriter(OEMaestroWriter&&) noexcept;
    OEMaestroWriter& operator=(OEMaestroWriter&&) noexcept;

    /// Write a molecule. Multi-conformer molecules emit one CT per conformer.
    bool Write(const OEMolBase& mol);

    /// Flush and close.
    void Close();

private:
    MolConverter converter_;
    MaestroWriter writer_;
};
```

### Write Logic

1. Call `converter_.Convert(dst_vec, mol)` → `vector<MaestroMol>` (one per conformer)
2. For each `MaestroMol`, call `writer_.Write(mol_ir)`
3. Return true on success

**Perception:** `OEMaestroWriter` constructs its internal `MolConverter` with `PERCEPTION_NONE`. The design principle is "write only what's on the molecule" — no perception is run during writing. The `OEMaestroWriterConfig` intentionally omits a perception setting (unlike `OEMaestroReaderConfig`) because the writer never runs perception.

### oeofstream Support

Requires an output `StreamAdapter` — a `std::streambuf` subclass wrapping `OEPlatform::oeofstream::write()`.

**Extension to `include/oemaestro/StreamAdapter.h`:**

```cpp
// New (output direction)
class OEOutputStreamBuf : public std::streambuf {
    // Wraps oeofstream::write() via overflow() and xsputn()
};

std::shared_ptr<std::ostream> make_maeparser_ostream(OEPlatform::oeofstream& ofs);
```

Note: `OEPlatform::oeofstream` has not been used in this project before (only `oeifstream`). Verify availability in the OpenEye headers during implementation. It should be in `<oeplatform.h>` or `<oechem.h>`, mirroring `oeifstream`.

## 5. OEWriteMaestro Free Functions

**Header:** `include/oemaestro/OEWriteMaestro.h`

```cpp
/// Write a single molecule to file (creates/overwrites).
bool OEWriteMaestro(const std::string& filename, const OEMolBase& mol);

/// Write a single molecule to file with config.
bool OEWriteMaestro(const std::string& filename, const OEMolBase& mol,
                    const OEMaestroWriterConfig& config);

/// Write a single molecule to oeofstream.
bool OEWriteMaestro(OEPlatform::oeofstream& ofs, const OEMolBase& mol);

/// Write a single molecule to oeofstream with config.
bool OEWriteMaestro(OEPlatform::oeofstream& ofs, const OEMolBase& mol,
                    const OEMaestroWriterConfig& config);
```

Each constructs an `OEMaestroWriter` internally, calls `Write`, then `Close`.

## 6. SWIG Bindings & Python Layer

### SWIG (`oemaestro.i`)

New exposures:
- `OEMaestroWriteMode` enum
- `OEMaestroWriterConfig` class (getter/setter pattern, SWIG-friendly)
- `OEMaestroTagConverter` class
- `OEMaestroWriter` class
- `OEWriteMaestro` free functions (single-mol overloads)
- `%threadallow` on `OEMaestroWriter::Write` and `OEMaestroWriter::Close`

No new typemaps needed — the writer reads from `const OEMolBase&`, which the existing typemap handles.

### Python Wrapper (`__init__.py`)

```python
class OEMaestroWriter:
    def __init__(self, source, config=None, mode=None):
        """Construct writer from filename (str/Path) or oeofstream."""
        # Delegates to C++ _CppOEMaestroWriter

    def write(self, mol):
        """Write a molecule. Multi-conformer mols emit one CT per conformer."""
        return self._writer.Write(mol)

    def close(self):
        self._writer.Close()

    def __enter__(self):
        return self

    def __exit__(self, *args):
        self.close()

    def __del__(self):
        self.close()


def OEWriteMaestro(source, mol, config=None):
    """Write a single molecule to a file or stream."""
    return _CppOEWriteMaestro(source, mol, config)
```

Context manager support via `__enter__`/`__exit__` for clean resource management.

## 7. Maestro Data Tag Mapping Reference

### Atom Block (`m_atom`) — Structural Properties

| Maestro Tag | Source | Condition |
|---|---|---|
| `i_m_atomic_number` | `OEAtomBase::GetAtomicNum()` | Always |
| `r_m_x_coord` | Conformer coordinates | Always |
| `r_m_y_coord` | Conformer coordinates | Always |
| `r_m_z_coord` | Conformer coordinates | Always |
| `i_m_formal_charge` | `OEAtomBase::GetFormalCharge()` | Non-zero only |
| `i_m_isotope` | `OEAtomBase::GetIsotope()` | Non-zero only |
| `r_m_partial_charge` | `OEAtomBase::GetPartialCharge()` | Non-zero only |
| `s_m_pdb_atom_name` | `OEResidue::GetName()` | Residue data present |
| `s_m_pdb_residue_name` | `OEResidue::GetResidueName()` | Residue data present |
| `i_m_residue_number` | `OEResidue::GetResidueNumber()` | Residue data present |
| `s_m_chain_name` | `OEResidue::GetChainID()` | Residue data present |
| `s_m_insertion_code` | `OEResidue::GetInsertCode()` | Non-empty only |
| `r_m_pdb_tfactor` | `OEResidue::GetBFactor()` | Non-zero only |
| `r_m_pdb_occupancy` | `OEResidue::GetOccupancy()` | Non-zero only |
| `i_m_secondary_structure` | `OEResidue::GetSecondaryStructure()` | Set (!= -1) |

### Bond Block (`m_bond`) — Structural Properties

| Maestro Tag | Source | Notes |
|---|---|---|
| `i_m_from` | `OEBondBase::GetBgnIdx() + 1` | 0-based → 1-based |
| `i_m_to` | `OEBondBase::GetEndIdx() + 1` | 0-based → 1-based |
| `i_m_order` | `OEBondBase::GetOrder()` | Always |

### CT-Level Properties

| Maestro Tag | Source | Notes |
|---|---|---|
| `s_m_title` | `OEMolBase::GetTitle()` | Always |
| Generic data | OEMolBase generic data pairs | Via `OEMaestroTagConverter` |

### Properties NOT Computed (passthrough only)

These are only written if already present as generic data on the molecule:
`r_m_charge1`, `r_m_mol_weight`, `s_m_formula`, `r_m_total_charge`, `i_m_total_formal_charge`, `i_m_hbond_donors`, `i_m_hbond_acceptors`, `r_m_tpsa`, `r_m_logp`, `i_m_num_rings`, `i_m_num_aromatic_rings`, `i_m_rotatable_bonds`, `b_m_is_aromatic`, `b_m_in_ring`, `b_m_conjugated`, `i_m_color`, `i_m_mmod_type`, `s_m_mmod_res`, `r_m_Energy`, `s_m_entry_id`, `s_m_entry_name`, `s_m_m2io_version`, `i_m_ct_format`

## 8. Error Handling & Edge Cases

### Error Types

Reuses the existing exception hierarchy. No new exception classes.

| Scenario | Exception |
|---|---|
| File cannot be opened/created | `MaestroParseError` |
| Write to closed writer | `OEMaestroError` |
| maeparser write failure | `MaestroParseError` |
| gzip compression failure | `MaestroParseError` |

### Edge Cases

- **Empty molecule (0 atoms):** Writes a valid CT block with empty atom/bond blocks.
- **No title:** `s_m_title` written as empty string.
- **Disconnected fragments:** Written as-is in a single CT block (standard Maestro behavior).
- **Explicit hydrogens:** Written if present on the molecule. Implicit H counts not written.
- **Stereochemistry:** Not written as `i_m_stereo_parity`. Maestro derives stereo from 3D coordinates.
- **Aromatic bonds:** `OEBondBase::GetOrder()` returns Kekulé order. Maestro uses Kekulé representation.
- **Append to non-existent file:** Falls back to CREATE behavior (writes header).

## 9. Testing Strategy

### C++ Tests (GoogleTest)

1. **`test_maestro_tag_converter.cpp`:**
   - `ToFormatted` with all bitmask combinations
   - `ToMaestroTag` with full keys (passthrough), partial keys (inference), missing type/owner
   - `IsFullMaestroKey` edge cases
   - `FromMaestro` / `ToMaestro` bulk round-trip on MaestroMol ↔ OEMolBase
   - Conformer-level generic data preservation

2. **`test_mol_converter.cpp` (extend existing):**
   - Single atom molecule (write direction)
   - Multi-atom with bonds, formal charges, isotopes
   - Residue data preservation
   - Partial charge round-trip
   - Multi-conformer → vector<MaestroMol> with per-conformer coordinates
   - Generic data tag reconstruction
   - Empty molecule

3. **`test_maestro_writer.cpp`:**
   - Write single MaestroMol, read back with MaestroReader, compare
   - Write multiple MaestroMols sequentially
   - Append mode (write, close, reopen append, write more, read all back)
   - Gzip compression (write `.mae.gz`, read back)
   - Empty atom/bond blocks

4. **`test_oemaestro_writer.cpp`:**
   - Write OEGraphMol, read back, compare atom/bond/property data
   - Write multi-conformer OEMol, verify CT count matches conformer count
   - Full round-trip: read `.mae` → OEMol → write `.mae` → read back → compare
   - oeofstream construction
   - Config options

5. **`test_oe_write_maestro.cpp`:**
   - Single-molecule write and read-back
   - Config passthrough

### Python Tests (pytest)

6. **`test_oemaestro_writer.py`:**
   - `OEMaestroWriter` with context manager
   - Write and read back via `OEMaestroReader`
   - `OEWriteMaestro` free function
   - Multi-conformer round-trip
   - `.mae.gz` extension handling

### Testing Principle

Round-trip is the primary validation. Read known `.mae` fixtures (`simple.mae`, `multi.mae`, `conformers.mae`, `protein.mae`) → OEMol → write → read back → compare.

## New Files

| File | Type |
|---|---|
| `include/oemaestro/OEMaestroTagConverter.h` | Header |
| `include/oemaestro/MaestroWriter.h` | Header |
| `include/oemaestro/OEMaestroWriter.h` | Header |
| `include/oemaestro/OEWriteMaestro.h` | Header |
| `src/OEMaestroTagConverter.cpp` | Implementation |
| `src/MaestroWriter.cpp` | Implementation |
| `src/OEMaestroWriter.cpp` | Implementation |
| `src/OEWriteMaestro.cpp` | Implementation |
| `tests/cpp/test_maestro_tag_converter.cpp` | Test |
| `tests/cpp/test_maestro_writer.cpp` | Test |
| `tests/cpp/test_oemaestro_writer.cpp` | Test |
| `tests/cpp/test_oe_write_maestro.cpp` | Test |
| `tests/python/test_oemaestro_writer.py` | Test |

## Modified Files

| File | Change |
|---|---|
| `include/oemaestro/Enums.h` | Add `OEMaestroWriteMode`, `OEMaestroWriterConfig` class |
| `include/oemaestro/MaestroMol.h` | Add `isotope` and `partial_charge` fields to `MaestroAtom` |
| `include/oemaestro/MolConverter.h` | Add write-direction `Convert` overloads, replace `tags_` with `OEMaestroTagConverter`, update argument order to `(dst, src)` |
| `include/oemaestro/StreamAdapter.h` | Add `OEOutputStreamBuf`, `make_maeparser_ostream` |
| `include/oemaestro/oemaestro.h` | Include new headers |
| `src/MaestroMol.cpp` | Update `ToString()` and `Clear()` for new fields |
| `src/MaestroReader.cpp` | Populate `isotope` and `partial_charge` fields; add to structural property exclusion set |
| `src/MolConverter.cpp` | Implement write-direction, refactor to use `OEMaestroTagConverter`, update argument order |
| `src/StreamAdapter.cpp` | Implement output stream adapter |
| `swig/oemaestro.i` | Expose writer classes, enums, free functions |
| `python/oemaestro/__init__.py` | Add `OEMaestroWriter` class, `OEWriteMaestro` function |
| `CMakeLists.txt` | Add new source files |
| `src/OEMaestroReader.cpp` | Update `Convert` call sites to `(dst, src)` argument order |
| `src/OEReadMaestro.cpp` | Update `Convert` call sites to `(dst, src)` argument order |
| `src/OEMaestroDesignUnitReader.cpp` | Update `Convert` call sites to `(dst, src)` argument order |
| `src/OEReadMaestroDesignUnit.cpp` | Update `Convert` call sites to `(dst, src)` argument order |
| `tests/cpp/test_mol_converter.cpp` | Add write-direction tests, update existing tests for `(dst, src)` order |
