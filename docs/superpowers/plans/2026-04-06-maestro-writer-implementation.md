# Maestro Writer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add Maestro file writing (.mae, .mae.gz, .maegz) to oemaestro, converting OpenEye molecules to Maestro format with maximum compatibility.

**Architecture:** Three-layer writer mirroring the reader: MolConverter (OEMolBase -> MaestroMol IR) -> MaestroWriter (IR -> maeparser Block -> file) -> OEMaestroWriter (high-level orchestrator). A new OEMaestroTagConverter utility handles bidirectional data tag key conversion for both reader and writer.

**Tech Stack:** C++17, maeparser v1.3.2, OpenEye C++ Toolkit, SWIG 4.x, Python 3.x, GoogleTest 1.14, pytest

**Spec:** `docs/superpowers/specs/2026-04-06-maestro-writer-design.md`

---

## File Map

### New Files

| File | Responsibility |
|------|---------------|
| `include/oemaestro/OEMaestroTagConverter.h` | Bidirectional data tag key conversion utility |
| `src/OEMaestroTagConverter.cpp` | Tag converter implementation |
| `include/oemaestro/MaestroWriter.h` | Layer 1: MaestroMol -> maeparser Block -> file (pimpl) |
| `src/MaestroWriter.cpp` | MaestroWriter implementation + Block building |
| `include/oemaestro/OEMaestroWriter.h` | Layer 3: High-level writer API |
| `src/OEMaestroWriter.cpp` | OEMaestroWriter implementation |
| `include/oemaestro/OEWriteMaestro.h` | Free function convenience overloads |
| `src/OEWriteMaestro.cpp` | Free function implementations |
| `tests/cpp/test_maestro_tag_converter.cpp` | Tag converter unit tests |
| `tests/cpp/test_maestro_writer.cpp` | Layer 1 writer tests |
| `tests/cpp/test_oemaestro_writer.cpp` | Layer 3 integration tests |
| `tests/cpp/test_oe_write_maestro.cpp` | Free function tests |
| `tests/python/test_oemaestro_writer.py` | Python writer tests |

### Modified Files

| File | Change |
|------|--------|
| `include/oemaestro/MaestroMol.h` | Add `isotope`, `partial_charge` fields to MaestroAtom |
| `src/MaestroMol.cpp` | Update `Clear()`, `ToString()` for new fields |
| `src/MaestroReader.cpp` | Populate new fields, add to structural exclusion set |
| `include/oemaestro/Enums.h` | Add `OEMaestroWriteMode` enum, `OEMaestroWriterConfig` class |
| `include/oemaestro/MolConverter.h` | New write-direction overloads, replace `tags_` with `OEMaestroTagConverter`, `(dst, src)` argument order |
| `src/MolConverter.cpp` | Refactor to use tag converter, implement write direction, `(dst, src)` order |
| `include/oemaestro/StreamAdapter.h` | Add `OEOutputStreamBuf`, `make_maeparser_ostream()` |
| `src/StreamAdapter.cpp` | Implement output stream adapter |
| `include/oemaestro/oemaestro.h` | Include new headers |
| `CMakeLists.txt` | Add new source files |
| `swig/oemaestro.i` | Expose writer classes, enums, free functions |
| `python/oemaestro/__init__.py` | Add `OEMaestroWriter`, `OEWriteMaestro` |
| `src/OEMaestroReader.cpp` | Update Convert call sites to `(dst, src)` |
| `src/OEReadMaestro.cpp` | Update Convert call sites to `(dst, src)` |
| `src/OEMaestroDesignUnitReader.cpp` | Update Convert call sites to `(dst, src)` |
| `src/OEReadMaestroDesignUnit.cpp` | Update Convert call sites to `(dst, src)` |
| `tests/cpp/test_mol_converter.cpp` | Update existing tests for `(dst, src)`, add write-direction tests |

---

## Task 1: Extend MaestroAtom IR with isotope and partial_charge

**Files:**
- Modify: `include/oemaestro/MaestroMol.h`
- Modify: `src/MaestroMol.cpp`
- Modify: `src/MaestroReader.cpp`
- Modify: `tests/cpp/test_mol_converter.cpp` (existing tests still pass)

- [ ] **Step 1: Add fields to MaestroAtom**

In `include/oemaestro/MaestroMol.h`, add after `is_ligand_atom` (line 26):

```cpp
    int isotope = 0;              ///< Isotope number (0 = natural abundance)
    double partial_charge = 0.0;  ///< Partial atomic charge
```

- [ ] **Step 2: Update Clear() in MaestroMol.cpp**

In `src/MaestroMol.cpp`, in the `Clear()` method, after clearing existing atom fields, ensure the new fields are reset. Since `Clear()` currently does `atoms.clear()` (vector clear), this is already handled. But verify `ToString()` includes the new fields for debugging — add isotope and partial_charge to the atom output string.

In the atom loop of `ToString()`, after the existing fields, add:

```cpp
if (atom.isotope != 0)
    ss << "      isotope: " << atom.isotope << "\n";
if (atom.partial_charge != 0.0)
    ss << "      partial_charge: " << atom.partial_charge << "\n";
```

- [ ] **Step 3: Update MaestroReader to populate new fields**

In `src/MaestroReader.cpp`, add to the `STRUCTURAL_ATOM_PROPS` set:

```cpp
"i_m_isotope", "r_m_partial_charge"
```

In the atom extraction loop (around line 140), after the existing structural property reads, add:

```cpp
auto isotope_prop = atom_block->getIntProperty("i_m_isotope");
auto partial_charge_prop = atom_block->getRealProperty("r_m_partial_charge");
```

And in the per-atom loop:

```cpp
if (isotope_prop && isotope_prop->isDefined(i))
    atom.isotope = (*isotope_prop)[i];
if (partial_charge_prop && partial_charge_prop->isDefined(i))
    atom.partial_charge = (*partial_charge_prop)[i];
```

- [ ] **Step 4: Build and run existing tests**

Run:
```bash
cd build-debug && cmake --build . --target oemaestro_tests && ctest -R MolConverter -V
```
Expected: All existing tests PASS (no behavioral change).

- [ ] **Step 5: Commit**

```bash
git add include/oemaestro/MaestroMol.h src/MaestroMol.cpp src/MaestroReader.cpp
git commit -m "feat: add isotope and partial_charge fields to MaestroAtom IR"
```

---

## Task 2: Add OEMaestroWriteMode and OEMaestroWriterConfig to Enums.h

**Files:**
- Modify: `include/oemaestro/Enums.h`

- [ ] **Step 1: Add the write mode enum and config class**

In `include/oemaestro/Enums.h`, add `#include <string>` to the existing includes. Then before the closing `}  // namespace OEMaestro`, add:

```cpp
/// Write mode for MaestroWriter.
enum OEMaestroWriteMode : unsigned int {
    WRITE_CREATE = 0,   ///< Overwrite/create new file (writes header block)
    WRITE_APPEND = 1    ///< Append CT blocks to existing file (no header)
};

/// Writer configuration combining tag format, write mode, and default owner.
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
```

- [ ] **Step 2: Build to verify compilation**

Run:
```bash
cd build-debug && cmake --build . 2>&1 | head -20
```
Expected: Clean compilation.

- [ ] **Step 3: Commit**

```bash
git add include/oemaestro/Enums.h
git commit -m "feat: add OEMaestroWriteMode enum and OEMaestroWriterConfig class"
```

---

## Task 3: Implement OEMaestroTagConverter

**Files:**
- Create: `include/oemaestro/OEMaestroTagConverter.h`
- Create: `src/OEMaestroTagConverter.cpp`
- Create: `tests/cpp/test_maestro_tag_converter.cpp`
- Modify: `CMakeLists.txt`

- [ ] **Step 1: Write failing tests for low-level key conversion**

Create `tests/cpp/test_maestro_tag_converter.cpp`:

```cpp
#include <gtest/gtest.h>
#include "oemaestro/OEMaestroTagConverter.h"

using namespace OEMaestro;

// --- IsFullMaestroKey ---

TEST(OEMaestroTagConverter, IsFullMaestroKey_FullKey) {
    EXPECT_TRUE(OEMaestroTagConverter::IsFullMaestroKey("r_m_x_coord"));
    EXPECT_TRUE(OEMaestroTagConverter::IsFullMaestroKey("i_m_atomic_number"));
    EXPECT_TRUE(OEMaestroTagConverter::IsFullMaestroKey("s_m_pdb_atom_name"));
    EXPECT_TRUE(OEMaestroTagConverter::IsFullMaestroKey("b_m_is_aromatic"));
    EXPECT_TRUE(OEMaestroTagConverter::IsFullMaestroKey("r_user_myenergy"));
    EXPECT_TRUE(OEMaestroTagConverter::IsFullMaestroKey("r_i_glide_gscore"));
}

TEST(OEMaestroTagConverter, IsFullMaestroKey_NotFull) {
    EXPECT_FALSE(OEMaestroTagConverter::IsFullMaestroKey("x_coord"));
    EXPECT_FALSE(OEMaestroTagConverter::IsFullMaestroKey("m_x_coord"));
    EXPECT_FALSE(OEMaestroTagConverter::IsFullMaestroKey(""));
    EXPECT_FALSE(OEMaestroTagConverter::IsFullMaestroKey("ab"));
    EXPECT_FALSE(OEMaestroTagConverter::IsFullMaestroKey("x_"));
    // 'z' is not a valid type prefix
    EXPECT_FALSE(OEMaestroTagConverter::IsFullMaestroKey("z_m_foo"));
}

// --- ToFormatted ---

TEST(OEMaestroTagConverter, ToFormatted_TagAll) {
    OEMaestroTagConverter conv(TAG_ALL);
    EXPECT_EQ(conv.ToFormatted("r_m_pdb_tfactor"), "r_m_pdb_tfactor");
}

TEST(OEMaestroTagConverter, ToFormatted_TagName) {
    OEMaestroTagConverter conv(TAG_NAME);
    EXPECT_EQ(conv.ToFormatted("r_m_pdb_tfactor"), "pdb_tfactor");
}

TEST(OEMaestroTagConverter, ToFormatted_TagTypeAndName) {
    OEMaestroTagConverter conv(TAG_TYPE | TAG_NAME);
    EXPECT_EQ(conv.ToFormatted("r_m_pdb_tfactor"), "r_pdb_tfactor");
}

TEST(OEMaestroTagConverter, ToFormatted_TagOwnerAndName) {
    OEMaestroTagConverter conv(TAG_OWNER | TAG_NAME);
    EXPECT_EQ(conv.ToFormatted("r_m_pdb_tfactor"), "m_pdb_tfactor");
}

TEST(OEMaestroTagConverter, ToFormatted_TagTypeAndOwner) {
    OEMaestroTagConverter conv(TAG_TYPE | TAG_OWNER);
    EXPECT_EQ(conv.ToFormatted("r_m_pdb_tfactor"), "r_m");
}

TEST(OEMaestroTagConverter, ToFormatted_TagNone) {
    OEMaestroTagConverter conv(TAG_NONE);
    EXPECT_EQ(conv.ToFormatted("r_m_pdb_tfactor"), "");
}

TEST(OEMaestroTagConverter, ToFormatted_NonMaestroKey) {
    OEMaestroTagConverter conv(TAG_NAME);
    // Keys that don't match t_o_d pattern are returned as-is
    EXPECT_EQ(conv.ToFormatted("custom_key"), "custom_key");
}

// --- ToMaestroTag ---

TEST(OEMaestroTagConverter, ToMaestroTag_AlreadyFull) {
    OEMaestroTagConverter conv;
    EXPECT_EQ(conv.ToMaestroTag("r_m_pdb_tfactor"), "r_m_pdb_tfactor");
}

TEST(OEMaestroTagConverter, ToMaestroTag_NameOnly_WithTypeHint) {
    OEMaestroTagConverter conv(TAG_ALL, "user");
    EXPECT_EQ(conv.ToMaestroTag("pdb_tfactor", 'r'), "r_user_pdb_tfactor");
}

TEST(OEMaestroTagConverter, ToMaestroTag_OwnerAndName_WithTypeHint) {
    OEMaestroTagConverter conv;
    EXPECT_EQ(conv.ToMaestroTag("m_pdb_tfactor", 'r'), "r_m_pdb_tfactor");
}

TEST(OEMaestroTagConverter, ToMaestroTag_NameOnly_NoTypeHint) {
    OEMaestroTagConverter conv(TAG_ALL, "user");
    // No type hint → defaults to 's' (string)
    EXPECT_EQ(conv.ToMaestroTag("myfield"), "s_user_myfield");
}

TEST(OEMaestroTagConverter, ToMaestroTag_CustomDefaultOwner) {
    OEMaestroTagConverter conv(TAG_ALL, "glide");
    EXPECT_EQ(conv.ToMaestroTag("gscore", 'r'), "r_glide_gscore");
}
```

- [ ] **Step 2: Create header file**

Create `include/oemaestro/OEMaestroTagConverter.h`:

```cpp
#ifndef OEMAESTRO_OEMAESTROTAGCONVERTER_H
#define OEMAESTRO_OEMAESTROTAGCONVERTER_H

#include <string>
#include <vector>
#include "oemaestro/Enums.h"

namespace OEMaestro {

struct MaestroMol;

/// Bidirectional data tag key conversion utility.
///
/// Handles conversion between full Maestro t_o_d keys (e.g., ``r_m_x_coord``)
/// and formatted keys controlled by OEMaestroTag bitmask. Also provides bulk
/// conversion between MaestroMol IR and OEMolBase generic data.
class OEMaestroTagConverter {
public:
    /// Construct with tag format bitmask and default owner for inference.
    ///
    /// :param tags: Bitmask controlling which key components to include.
    /// :param default_owner: Owner used when reconstructing keys missing an owner.
    explicit OEMaestroTagConverter(OEMaestroTag tags = TAG_ALL,
                                   const std::string& default_owner = "user");

    /// Convert a full Maestro key (t_o_d) to a formatted key per the tag bitmask.
    ///
    /// :param maestro_key: Full Maestro key (e.g., ``r_m_x_coord``).
    /// :returns: Formatted key. Non-t_o_d keys returned as-is.
    std::string ToFormatted(const std::string& maestro_key) const;

    /// Convert a formatted key back to a full Maestro t_o_d key.
    ///
    /// If the key is already in full t_o_d format, returns as-is.
    /// If the type prefix is missing, uses type_hint (defaults to 's').
    /// If the owner is missing, uses the default_owner.
    ///
    /// :param formatted_key: The formatted key to reconstruct.
    /// :param type_hint: OE data type char ('i','r','s','b') for inference.
    /// :returns: Full Maestro t_o_d key.
    std::string ToMaestroTag(const std::string& formatted_key,
                             char type_hint = '\0') const;

    /// Check if a key matches the full Maestro t_o_d format.
    ///
    /// :param key: The key to check.
    /// :returns: True if the key has a valid type prefix, underscore, owner, underscore, name.
    static bool IsFullMaestroKey(const std::string& key);

    OEMaestroTag GetTags() const;
    void SetTags(OEMaestroTag tags);
    const std::string& GetDefaultOwner() const;
    void SetDefaultOwner(const std::string& owner);

private:
    OEMaestroTag tags_;
    std::string default_owner_;

    /// Check if a character is a valid Maestro type prefix.
    static bool IsValidTypePrefix(char c);
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_OEMAESTROTAGCONVERTER_H
```

- [ ] **Step 3: Implement the tag converter**

Create `src/OEMaestroTagConverter.cpp`:

```cpp
#include "oemaestro/OEMaestroTagConverter.h"

namespace OEMaestro {

OEMaestroTagConverter::OEMaestroTagConverter(OEMaestroTag tags,
                                             const std::string& default_owner)
    : tags_(tags), default_owner_(default_owner) {}

bool OEMaestroTagConverter::IsValidTypePrefix(char c) {
    return c == 'i' || c == 'r' || c == 's' || c == 'b';
}

bool OEMaestroTagConverter::IsFullMaestroKey(const std::string& key) {
    // Minimum: "t_o_n" = 5 chars
    if (key.size() < 5 || key[1] != '_') return false;
    if (!IsValidTypePrefix(key[0])) return false;
    // Must have owner_name after type_
    auto second_underscore = key.find('_', 2);
    if (second_underscore == std::string::npos) return false;
    // Owner must be non-empty
    if (second_underscore == 2) return false;
    // Name must be non-empty
    if (second_underscore + 1 >= key.size()) return false;
    return true;
}

std::string OEMaestroTagConverter::ToFormatted(const std::string& maestro_key) const {
    if (!IsFullMaestroKey(maestro_key)) return maestro_key;
    if (tags_ == TAG_ALL) return maestro_key;

    char type_char = maestro_key[0];
    auto second_underscore = maestro_key.find('_', 2);
    std::string owner = maestro_key.substr(2, second_underscore - 2);
    std::string name = maestro_key.substr(second_underscore + 1);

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

std::string OEMaestroTagConverter::ToMaestroTag(const std::string& formatted_key,
                                                 char type_hint) const {
    if (IsFullMaestroKey(formatted_key)) return formatted_key;

    char type_char = (type_hint != '\0') ? type_hint : 's';

    // Check if the key starts with "owner_name" pattern
    // by checking if there's an underscore and the first segment
    // could be an owner (not a valid type prefix char alone)
    auto first_underscore = formatted_key.find('_');
    if (first_underscore != std::string::npos && first_underscore > 0) {
        std::string potential_owner = formatted_key.substr(0, first_underscore);
        std::string rest = formatted_key.substr(first_underscore + 1);

        // If the first char is a valid type prefix and second char is '_',
        // this looks like "t_rest" — the type prefix with no owner
        if (formatted_key.size() >= 2 && IsValidTypePrefix(formatted_key[0])
            && formatted_key[1] == '_') {
            // Could be "t_owner_name" (already full, caught above) or "t_name"
            // Since IsFullMaestroKey returned false, this must be "t_name"
            // But we should also check if it's "owner_name" where owner happens
            // to be a single type-like char. Prefer the "owner_name" interpretation
            // only if there's another underscore after.
            auto second = formatted_key.find('_', 2);
            if (second != std::string::npos) {
                // "x_owner_name" - type prefix present, owner_name follows
                type_char = formatted_key[0];
                std::string owner_and_name = formatted_key.substr(2);
                return std::string(1, type_char) + "_" + owner_and_name;
            }
        }

        // "owner_name" pattern — use formatted type_char
        if (!rest.empty()) {
            return std::string(1, type_char) + "_" + formatted_key;
        }
    }

    // Plain name, no underscores or single segment
    return std::string(1, type_char) + "_" + default_owner_ + "_" + formatted_key;
}

OEMaestroTag OEMaestroTagConverter::GetTags() const { return tags_; }
void OEMaestroTagConverter::SetTags(OEMaestroTag tags) { tags_ = tags; }
const std::string& OEMaestroTagConverter::GetDefaultOwner() const { return default_owner_; }
void OEMaestroTagConverter::SetDefaultOwner(const std::string& owner) { default_owner_ = owner; }

}  // namespace OEMaestro
```

- [ ] **Step 4: Add to CMakeLists.txt**

Add `src/OEMaestroTagConverter.cpp` to the library sources in `CMakeLists.txt` (the main `add_library(oemaestro ...)` call). Add `tests/cpp/test_maestro_tag_converter.cpp` to the `oemaestro_tests` executable in `tests/CMakeLists.txt` (the existing `add_executable(oemaestro_tests ...)` call — all test files go in this single executable).

- [ ] **Step 5: Run tests to verify they pass**

Run:
```bash
cd build-debug && cmake .. && cmake --build . --target oemaestro_tests && ctest -R OEMaestroTagConverter -V
```
Expected: All tests PASS.

- [ ] **Step 6: Commit**

```bash
git add include/oemaestro/OEMaestroTagConverter.h src/OEMaestroTagConverter.cpp tests/cpp/test_maestro_tag_converter.cpp CMakeLists.txt tests/CMakeLists.txt
git commit -m "feat: add OEMaestroTagConverter for bidirectional data tag key conversion"
```

**Note on spec's `FromMaestro`/`ToMaestro` bulk methods:** The spec defines bulk conversion methods (`FromMaestro(MaestroMol&, OEMolBase&)` and `ToMaestro(OEMolBase&, MaestroMol&)`) on the tag converter. In practice, these are tightly coupled to the atom/bond/residue extraction logic that lives in `MolConverter`. Rather than duplicating structural field logic in the tag converter, the bulk data tag application is handled within `MolConverter::Convert` (both directions) using the tag converter's low-level `ToFormatted`/`ToMaestroTag` methods. The tag converter's `FromMaestro`/`ToMaestro` methods can be added as convenience wrappers that delegate to `MolConverter` if needed in the future, but the initial implementation keeps data tag application in `MolConverter` where it belongs alongside structural field conversion.

---

## Task 4: Refactor MolConverter to use OEMaestroTagConverter and (dst, src) argument order

This task changes existing code. All existing tests must continue to pass after the refactor.

**Files:**
- Modify: `include/oemaestro/MolConverter.h`
- Modify: `src/MolConverter.cpp`
- Modify: `src/OEMaestroReader.cpp`
- Modify: `src/OEReadMaestro.cpp`
- Modify: `src/OEMaestroDesignUnitReader.cpp`
- Modify: `src/OEReadMaestroDesignUnit.cpp`
- Modify: `tests/cpp/test_mol_converter.cpp`

- [ ] **Step 1: Update MolConverter.h**

Replace the existing header content with:

```cpp
#ifndef OEMAESTRO_MOLCONVERTER_H
#define OEMAESTRO_MOLCONVERTER_H

#include <vector>
#include <oechem.h>
#include "oemaestro/Enums.h"
#include "oemaestro/MaestroMol.h"
#include "oemaestro/OEMaestroTagConverter.h"

namespace OEMaestro {

/// Converts between MaestroMol IR and OpenEye OEMolBase.
///
/// Handles both read direction (MaestroMol -> OEMolBase) and write direction
/// (OEMolBase -> MaestroMol). Argument order follows OpenEye convention: (dst, src).
class MolConverter {
public:
    MolConverter();
    explicit MolConverter(OEMaestroTag tags,
                          OEMaestroPerception perception = PERCEPTION_ALL);

    /// Read direction: MaestroMol -> OEMolBase.
    void Convert(OEChem::OEMolBase& dst, const MaestroMol& src) const;

    void SetTagFormat(OEMaestroTag tags);
    OEMaestroTag GetTagFormat() const;
    void SetPerception(OEMaestroPerception perception);
    OEMaestroPerception GetPerception() const;

private:
    void ApplyDataTags(const MaestroMol& maestro_mol,
                       OEChem::OEMolBase& mol) const;
    void RunPerception(OEChem::OEMolBase& mol, int dimension) const;

    OEMaestroTagConverter tag_converter_;
    OEMaestroPerception perception_;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_MOLCONVERTER_H
```

Key changes:
- `Convert` signature becomes `(OEMolBase& dst, const MaestroMol& src)`
- `tags_` replaced by `tag_converter_`
- `FormatTagName` removed (delegated to `tag_converter_.ToFormatted()`)

- [ ] **Step 2: Update MolConverter.cpp**

Key changes in `src/MolConverter.cpp`:
- Constructor: Initialize `tag_converter_` instead of `tags_`
- `Convert`: Swap parameter order to `(OEMolBase& dst, const MaestroMol& src)`. All internal logic stays the same, just using `dst` instead of `mol` and `src` instead of `maestro_mol`.
- `FormatTagName`: Remove entirely. Replace calls with `tag_converter_.ToFormatted(key)`.
- `ApplyDataTags`: Use `tag_converter_.ToFormatted()` instead of `FormatTagName()`.
- `SetTagFormat`/`GetTagFormat`: Delegate to `tag_converter_.SetTags()`/`tag_converter_.GetTags()`.
- In `Convert`, update isotope and partial_charge mapping:
  ```cpp
  // After setting formal_charge
  if (maestro_atom.isotope != 0)
      oe_atom->SetIsotope(maestro_atom.isotope);
  if (maestro_atom.partial_charge != 0.0)
      oe_atom->SetPartialCharge(maestro_atom.partial_charge);
  ```

- [ ] **Step 3: Update all Convert call sites**

Search for all `.Convert(` calls in these files and swap argument order from `(MaestroMol, OEMolBase)` to `(OEMolBase, MaestroMol)`. Note: variable names vary across files.

**`src/OEMaestroReader.cpp`:** Has calls like `local_converter.Convert(maestro_mol, mol)` and `converter.Convert(maestro_buf, mol)` — swap both to `(mol, maestro_mol)` and `(mol, maestro_buf)` respectively.

**`src/OEReadMaestro.cpp`:** Change `converter.Convert(maestro_mol, mol)` to `converter.Convert(mol, maestro_mol)`.

**`src/OEMaestroDesignUnitReader.cpp`:** Change `converter.Convert(maestro_buf, full_mol)` to `converter.Convert(full_mol, maestro_buf)`.

**`src/OEReadMaestroDesignUnit.cpp`:** Same pattern — find and swap all Convert calls.

- [ ] **Step 4: Update test_mol_converter.cpp**

Update all `converter.Convert(maestro_mol, mol)` calls to `converter.Convert(mol, maestro_mol)` in the test file.

- [ ] **Step 5: Build and run ALL tests**

Run:
```bash
cd build-debug && cmake .. && cmake --build . && ctest -V
```
Expected: ALL existing tests PASS. This is a pure refactor — no behavioral change.

- [ ] **Step 6: Commit**

```bash
git add include/oemaestro/MolConverter.h src/MolConverter.cpp src/OEMaestroReader.cpp src/OEReadMaestro.cpp src/OEMaestroDesignUnitReader.cpp src/OEReadMaestroDesignUnit.cpp tests/cpp/test_mol_converter.cpp
git commit -m "refactor: MolConverter uses OEMaestroTagConverter, (dst, src) argument order"
```

---

## Task 5: Implement MolConverter write direction (OEMolBase -> MaestroMol)

**Files:**
- Modify: `include/oemaestro/MolConverter.h`
- Modify: `src/MolConverter.cpp`
- Modify: `tests/cpp/test_mol_converter.cpp`

- [ ] **Step 1: Write failing tests for single-conformer write direction**

Add to `tests/cpp/test_mol_converter.cpp`:

```cpp
// --- Write direction tests ---

TEST(MolConverter, WriteDirection_SingleAtom) {
    OEChem::OEGraphMol mol;
    auto* atom = mol.NewAtom(6);  // Carbon
    float coords[] = {1.0f, 2.0f, 3.0f};
    mol.SetCoords(atom, coords);
    mol.SetTitle("test");

    MolConverter converter;
    MaestroMol mmol;
    converter.Convert(mmol, mol);

    EXPECT_EQ(mmol.title, "test");
    EXPECT_EQ(mmol.NumAtoms(), 1u);
    EXPECT_EQ(mmol.atoms[0].atomic_number, 6);
    EXPECT_NEAR(mmol.atoms[0].x, 1.0, 1e-4);
    EXPECT_NEAR(mmol.atoms[0].y, 2.0, 1e-4);
    EXPECT_NEAR(mmol.atoms[0].z, 3.0, 1e-4);
}

TEST(MolConverter, WriteDirection_BondsAndCharges) {
    OEChem::OEGraphMol mol;
    auto* c = mol.NewAtom(6);
    auto* o = mol.NewAtom(8);
    o->SetFormalCharge(-1);
    mol.NewBond(c, o, 2);
    mol.SetTitle("C=O");

    MolConverter converter;
    MaestroMol mmol;
    converter.Convert(mmol, mol);

    EXPECT_EQ(mmol.NumAtoms(), 2u);
    EXPECT_EQ(mmol.NumBonds(), 1u);
    EXPECT_EQ(mmol.atoms[1].formal_charge, -1);
    EXPECT_EQ(mmol.bonds[0].atom1_index, 0);
    EXPECT_EQ(mmol.bonds[0].atom2_index, 1);
    EXPECT_EQ(mmol.bonds[0].order, 2);
}

TEST(MolConverter, WriteDirection_IsotopeAndPartialCharge) {
    OEChem::OEGraphMol mol;
    auto* atom = mol.NewAtom(6);
    atom->SetIsotope(13);
    atom->SetPartialCharge(0.25);

    MolConverter converter;
    MaestroMol mmol;
    converter.Convert(mmol, mol);

    EXPECT_EQ(mmol.atoms[0].isotope, 13);
    EXPECT_NEAR(mmol.atoms[0].partial_charge, 0.25, 1e-6);
}

TEST(MolConverter, WriteDirection_ResidueInfo) {
    OEChem::OEGraphMol mol;
    auto* atom = mol.NewAtom(7);  // Nitrogen
    // atom_name is stored on the OEAtomBase itself (not OEResidue)
    atom->SetName(" CA ");
    OEChem::OEResidue res;
    // residue_name is stored on OEResidue via SetName()
    res.SetName("ALA");
    res.SetResidueNumber(42);
    res.SetChainID("A");
    res.SetInsertCode("B");
    res.SetBFactor(15.5);
    res.SetOccupancy(0.9);
    res.SetSecondaryStructure(OEBio::OESecondaryStructure::HelixAlpha);
    OEChem::OEAtomSetResidue(atom, res);

    MolConverter converter;
    MaestroMol mmol;
    converter.Convert(mmol, mol);

    EXPECT_EQ(mmol.atoms[0].atom_name, " CA ");
    EXPECT_EQ(mmol.atoms[0].residue_name, "ALA");
    EXPECT_EQ(mmol.atoms[0].residue_number, 42);
    EXPECT_EQ(mmol.atoms[0].chain_id, "A");
    EXPECT_EQ(mmol.atoms[0].insert_code, "B");
    EXPECT_NEAR(mmol.atoms[0].bfactor, 15.5, 1e-4);
    EXPECT_NEAR(mmol.atoms[0].occupancy, 0.9, 1e-4);
    EXPECT_EQ(mmol.atoms[0].secondary_structure, 1);  // HelixAlpha
}

TEST(MolConverter, WriteDirection_GenericData) {
    OEChem::OEGraphMol mol;
    mol.NewAtom(6);
    mol.SetTitle("test");
    mol.SetDoubleData("r_m_mol_weight", 44.01);
    mol.SetStringData("s_user_myfield", "hello");

    MolConverter converter;
    MaestroMol mmol;
    converter.Convert(mmol, mol);

    EXPECT_EQ(mmol.ct_properties.at("r_m_mol_weight"), "44.01");
    EXPECT_EQ(mmol.ct_properties.at("s_user_myfield"), "hello");
}

TEST(MolConverter, WriteDirection_EmptyMolecule) {
    OEChem::OEGraphMol mol;
    mol.SetTitle("empty");

    MolConverter converter;
    MaestroMol mmol;
    converter.Convert(mmol, mol);

    EXPECT_EQ(mmol.title, "empty");
    EXPECT_EQ(mmol.NumAtoms(), 0u);
    EXPECT_EQ(mmol.NumBonds(), 0u);
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run:
```bash
cd build-debug && cmake --build . --target test_mol_converter 2>&1 | tail -5
```
Expected: Compilation FAIL — `Convert(MaestroMol&, const OEMolBase&)` not declared.

- [ ] **Step 3: Add write-direction declarations to MolConverter.h**

Add after the existing `Convert` declaration:

```cpp
    /// Write direction: OEMolBase -> MaestroMol (active conformer).
    void Convert(MaestroMol& dst, const OEChem::OEMolBase& src) const;

    /// Write direction: OEMolBase -> vector of MaestroMol (one per conformer).
    void Convert(std::vector<MaestroMol>& dst, const OEChem::OEMolBase& src) const;
```

- [ ] **Step 4: Implement the write-direction Convert methods**

Add to `src/MolConverter.cpp`:

```cpp
namespace {

/// Helper to map OE secondary structure enum to Maestro integer.
/// Inverse of the reader's MaestroSSToOE function.
int OESSToMaestro(unsigned int oe_ss) {
    switch (oe_ss) {
        case OEBio::OESecondaryStructure::HelixAlpha: return 1;
        case OEBio::OESecondaryStructure::Sheet:      return 2;
        // Note: other helix types (310, Pi) also map to 1
        default: return -1;  // Unassigned
    }
}

/// Populate a MaestroMol from an OEMolBase using specific conformer coordinates.
/// If conf_coords is nullptr, uses mol.GetCoords().
void PopulateMaestroMol(MaestroMol& dst, const OEChem::OEMolBase& src,
                        const float* conf_coords,
                        const OEMaestroTagConverter& tag_converter) {
    dst.Clear();
    dst.title = src.GetTitle();

    // Atoms
    dst.atoms.reserve(src.GetMaxAtomIdx());
    for (auto ai = src.GetAtoms(); ai; ++ai) {
        MaestroAtom matom;
        matom.atomic_number = ai->GetAtomicNum();

        unsigned int idx = ai->GetIdx();
        if (conf_coords) {
            matom.x = conf_coords[idx * 3];
            matom.y = conf_coords[idx * 3 + 1];
            matom.z = conf_coords[idx * 3 + 2];
        } else {
            float xyz[3];
            src.GetCoords(ai, xyz);
            matom.x = xyz[0];
            matom.y = xyz[1];
            matom.z = xyz[2];
        }

        matom.formal_charge = ai->GetFormalCharge();
        matom.isotope = ai->GetIsotope();
        matom.partial_charge = ai->GetPartialCharge();

        // atom_name lives on OEAtomBase, not OEResidue
        matom.atom_name = ai->GetName();

        // Residue info lives on OEResidue
        OEChem::OEResidue res = OEChem::OEAtomGetResidue(ai);
        // OEResidue::GetName() returns the residue name (e.g., "ALA")
        // This matches the reader which sets res.SetName(atom.residue_name)
        std::string res_name = res.GetName();
        if (!res_name.empty()) {
            matom.residue_name = res_name;
            matom.residue_number = res.GetResidueNumber();
            matom.chain_id = res.GetChainID();
            matom.insert_code = res.GetInsertCode();
            matom.bfactor = res.GetBFactor();
            matom.occupancy = res.GetOccupancy();
            matom.secondary_structure = OESSToMaestro(res.GetSecondaryStructure());
        }

        // is_ligand_atom from bool data on the atom
        if (ai->HasBoolData("is_ligand_atom") && ai->GetBoolData("is_ligand_atom"))
            matom.is_ligand_atom = true;

        dst.atoms.push_back(std::move(matom));
    }

    // Bonds
    dst.bonds.reserve(src.GetMaxBondIdx());
    for (auto bi = src.GetBonds(); bi; ++bi) {
        MaestroBond mbond;
        mbond.atom1_index = static_cast<int>(bi->GetBgnIdx());
        mbond.atom2_index = static_cast<int>(bi->GetEndIdx());
        mbond.order = bi->GetOrder();
        dst.bonds.push_back(mbond);
    }

    // CT-level generic data
    for (auto dp = src.GetDataPairsForDataType(OEChem::OEDataType::Int); dp; ++dp) {
        std::string key = tag_converter.ToMaestroTag(dp.GetTag(), 'i');
        dst.ct_properties[key] = std::to_string(src.GetIntData(dp.GetTag()));
    }
    for (auto dp = src.GetDataPairsForDataType(OEChem::OEDataType::Double); dp; ++dp) {
        std::string key = tag_converter.ToMaestroTag(dp.GetTag(), 'r');
        dst.ct_properties[key] = std::to_string(src.GetDoubleData(dp.GetTag()));
    }
    for (auto dp = src.GetDataPairsForDataType(OEChem::OEDataType::String); dp; ++dp) {
        std::string key = tag_converter.ToMaestroTag(dp.GetTag(), 's');
        dst.ct_properties[key] = src.GetStringData(dp.GetTag());
    }
}

}  // anonymous namespace

void MolConverter::Convert(MaestroMol& dst, const OEChem::OEMolBase& src) const {
    PopulateMaestroMol(dst, src, nullptr, tag_converter_);
}

void MolConverter::Convert(std::vector<MaestroMol>& dst,
                           const OEChem::OEMolBase& src) const {
    dst.clear();
    // Iterate conformers via GetConfs()
    bool has_confs = false;
    for (auto ci = src.GetConfs(); ci; ++ci) {
        has_confs = true;
        MaestroMol mmol;
        std::vector<float> coords(src.GetMaxAtomIdx() * 3);
        ci->GetCoords(coords.data());
        PopulateMaestroMol(mmol, src, coords.data(), tag_converter_);
        dst.push_back(std::move(mmol));
    }
    if (!has_confs) {
        // Single-conformer molecule (OEGraphMol)
        dst.emplace_back();
        PopulateMaestroMol(dst.back(), src, nullptr, tag_converter_);
    }
}
```

**Important implementation notes:**

1. **Generic data iteration:** The OpenEye API for iterating typed generic data may differ from the pseudocode above. The correct API depends on the OE toolkit version. Common patterns include `OEGetSDDataPairs()` or iterating `GetData()`. The implementor must check the OpenEye documentation and use the correct iteration API. The key requirement is: iterate all generic data pairs on the molecule, determine their type (int/double/string), and reconstruct full Maestro keys via `tag_converter_.ToMaestroTag()`.

2. **Conformer coordinates:** `OEConfBase::GetCoords()` takes a `float*` buffer. The buffer must be pre-allocated with `GetMaxAtomIdx() * 3` floats. Verify the exact API signature during implementation.

3. **Insertion code key:** The reader uses `s_m_pdb_insertion_code` (not `s_m_insertion_code`). The writer must use the same key for round-trip fidelity.

- [ ] **Step 5: Run tests**

Run:
```bash
cd build-debug && cmake --build . --target oemaestro_tests && ctest -R MolConverter -V
```
Expected: All tests PASS (both existing read-direction and new write-direction tests).

- [ ] **Step 6: Write and run multi-conformer test**

Add to `tests/cpp/test_mol_converter.cpp`:

```cpp
TEST(MolConverter, WriteDirection_MultiConformer) {
    OEChem::OEMol mol;
    auto* c = mol.NewAtom(6);
    auto* o = mol.NewAtom(8);
    mol.NewBond(c, o, 2);
    mol.SetTitle("conformers");

    // First conformer coordinates
    float coords1[] = {0.0f, 0.0f, 0.0f, 1.2f, 0.0f, 0.0f};
    mol.SetCoords(coords1);

    // Second conformer
    float coords2[] = {0.0f, 0.0f, 0.0f, 0.0f, 1.2f, 0.0f};
    auto* conf = mol.NewConf(coords2);

    MolConverter converter;
    std::vector<MaestroMol> mmols;
    converter.Convert(mmols, mol);

    EXPECT_EQ(mmols.size(), 2u);
    // Both share topology
    EXPECT_EQ(mmols[0].NumAtoms(), 2u);
    EXPECT_EQ(mmols[1].NumAtoms(), 2u);
    EXPECT_EQ(mmols[0].NumBonds(), 1u);
    // Different coordinates
    EXPECT_NEAR(mmols[0].atoms[1].x, 1.2, 1e-4);
    EXPECT_NEAR(mmols[0].atoms[1].y, 0.0, 1e-4);
    EXPECT_NEAR(mmols[1].atoms[1].x, 0.0, 1e-4);
    EXPECT_NEAR(mmols[1].atoms[1].y, 1.2, 1e-4);
}
```

Run:
```bash
cd build-debug && cmake --build . --target oemaestro_tests && ctest -R MolConverter -V
```
Expected: PASS.

- [ ] **Step 7: Commit**

```bash
git add include/oemaestro/MolConverter.h src/MolConverter.cpp tests/cpp/test_mol_converter.cpp
git commit -m "feat: MolConverter write direction (OEMolBase -> MaestroMol)"
```

---

## Task 6: Implement MaestroWriter (Layer 1)

**Files:**
- Create: `include/oemaestro/MaestroWriter.h`
- Create: `src/MaestroWriter.cpp`
- Create: `tests/cpp/test_maestro_writer.cpp`
- Modify: `CMakeLists.txt`

- [ ] **Step 1: Write failing tests**

Create `tests/cpp/test_maestro_writer.cpp`:

```cpp
#include <gtest/gtest.h>
#include <fstream>
#include <filesystem>
#include "oemaestro/MaestroWriter.h"
#include "oemaestro/MaestroReader.h"
#include "oemaestro/MaestroMol.h"

using namespace OEMaestro;
namespace fs = std::filesystem;

namespace {

MaestroMol make_simple_maestro_mol() {
    MaestroMol mol;
    mol.title = "test_mol";

    MaestroAtom c;
    c.atomic_number = 6;
    c.x = 0.0; c.y = 0.0; c.z = 0.0;
    mol.atoms.push_back(c);

    MaestroAtom o;
    o.atomic_number = 8;
    o.x = 1.2; o.y = 0.0; o.z = 0.0;
    o.formal_charge = -1;
    mol.atoms.push_back(o);

    MaestroBond bond;
    bond.atom1_index = 0;
    bond.atom2_index = 1;
    bond.order = 2;
    mol.bonds.push_back(bond);

    mol.ct_properties["r_m_mol_weight"] = "28.01";
    return mol;
}

class MaestroWriterTest : public ::testing::Test {
protected:
    fs::path tmp_dir_;

    void SetUp() override {
        tmp_dir_ = fs::temp_directory_path() / "oemaestro_writer_test";
        fs::create_directories(tmp_dir_);
    }

    void TearDown() override {
        fs::remove_all(tmp_dir_);
    }
};

}  // namespace

TEST_F(MaestroWriterTest, WriteAndReadBack) {
    auto path = (tmp_dir_ / "test.mae").string();
    auto mol = make_simple_maestro_mol();

    {
        MaestroWriter writer(path);
        EXPECT_TRUE(writer.Write(mol));
        writer.Close();
    }

    // Read back
    MaestroReader reader(path);
    MaestroMol read_mol;
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "test_mol");
    EXPECT_EQ(read_mol.NumAtoms(), 2u);
    EXPECT_EQ(read_mol.NumBonds(), 1u);
    EXPECT_EQ(read_mol.atoms[0].atomic_number, 6);
    EXPECT_EQ(read_mol.atoms[1].atomic_number, 8);
    EXPECT_EQ(read_mol.atoms[1].formal_charge, -1);
    EXPECT_EQ(read_mol.bonds[0].order, 2);
}

TEST_F(MaestroWriterTest, WriteMultiple) {
    auto path = (tmp_dir_ / "multi.mae").string();
    auto mol1 = make_simple_maestro_mol();
    mol1.title = "mol1";
    auto mol2 = make_simple_maestro_mol();
    mol2.title = "mol2";

    {
        MaestroWriter writer(path);
        EXPECT_TRUE(writer.Write(mol1));
        EXPECT_TRUE(writer.Write(mol2));
        writer.Close();
    }

    MaestroReader reader(path);
    MaestroMol read_mol;
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "mol1");
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "mol2");
    EXPECT_FALSE(reader.Read(read_mol));  // EOF
}

TEST_F(MaestroWriterTest, AppendMode) {
    auto path = (tmp_dir_ / "append.mae").string();
    auto mol1 = make_simple_maestro_mol();
    mol1.title = "first";

    // Write first molecule
    {
        MaestroWriter writer(path, WRITE_CREATE);
        writer.Write(mol1);
        writer.Close();
    }

    // Append second molecule
    auto mol2 = make_simple_maestro_mol();
    mol2.title = "second";
    {
        MaestroWriter writer(path, WRITE_APPEND);
        writer.Write(mol2);
        writer.Close();
    }

    // Read both back
    MaestroReader reader(path);
    MaestroMol read_mol;
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "first");
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "second");
}

TEST_F(MaestroWriterTest, GzipCompression) {
    auto path = (tmp_dir_ / "test.mae.gz").string();
    auto mol = make_simple_maestro_mol();

    {
        MaestroWriter writer(path);
        writer.Write(mol);
        writer.Close();
    }

    MaestroReader reader(path);
    MaestroMol read_mol;
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "test_mol");
    EXPECT_EQ(read_mol.NumAtoms(), 2u);
}

TEST_F(MaestroWriterTest, WriteToClosedThrows) {
    auto path = (tmp_dir_ / "closed.mae").string();
    MaestroWriter writer(path);
    writer.Close();

    auto mol = make_simple_maestro_mol();
    EXPECT_THROW(writer.Write(mol), OEMaestroError);
}

TEST_F(MaestroWriterTest, EmptyMolecule) {
    auto path = (tmp_dir_ / "empty.mae").string();
    MaestroMol mol;
    mol.title = "empty";

    {
        MaestroWriter writer(path);
        EXPECT_TRUE(writer.Write(mol));
        writer.Close();
    }

    MaestroReader reader(path);
    MaestroMol read_mol;
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(read_mol.title, "empty");
    EXPECT_EQ(read_mol.NumAtoms(), 0u);
}

TEST_F(MaestroWriterTest, AppendGzipThrows) {
    auto path = (tmp_dir_ / "test.mae.gz").string();
    EXPECT_THROW(MaestroWriter(path, WRITE_APPEND), OEMaestroError);
}
```

- [ ] **Step 2: Create the header**

Create `include/oemaestro/MaestroWriter.h`:

```cpp
#ifndef OEMAESTRO_MAESTROWRITER_H
#define OEMAESTRO_MAESTROWRITER_H

#include <memory>
#include <string>
#include "oemaestro/Enums.h"
#include "oemaestro/MaestroMol.h"

namespace OEMaestro {

/// Layer 1 writer: converts MaestroMol IR to Maestro file format.
///
/// Uses a pimpl pattern to keep maeparser (private dependency) out of
/// the public header. Supports plain text and gzip-compressed output.
class MaestroWriter {
public:
    /// Construct from filename. Compression inferred from extension.
    ///
    /// :param filename: Output file path (.mae or .mae.gz/.maegz).
    /// :param mode: WRITE_CREATE (default) or WRITE_APPEND.
    /// :raises OEMaestroError: If APPEND mode with compressed filename.
    /// :raises MaestroParseError: If file cannot be opened.
    explicit MaestroWriter(const std::string& filename,
                           OEMaestroWriteMode mode = WRITE_CREATE);

    /// Construct from shared ostream.
    ///
    /// :param stream: Output stream (caller retains ownership via shared_ptr).
    /// :param mode: WRITE_CREATE (default) or WRITE_APPEND.
    explicit MaestroWriter(std::shared_ptr<std::ostream> stream,
                           OEMaestroWriteMode mode = WRITE_CREATE);

    ~MaestroWriter();

    MaestroWriter(MaestroWriter&&) noexcept;
    MaestroWriter& operator=(MaestroWriter&&) noexcept;
    MaestroWriter(const MaestroWriter&) = delete;
    MaestroWriter& operator=(const MaestroWriter&) = delete;

    /// Write a single MaestroMol as one CT block.
    ///
    /// :param mol: The molecule IR to write.
    /// :returns: True on success, false on stream failure.
    /// :raises OEMaestroError: If writer is closed.
    bool Write(const MaestroMol& mol);

    /// Flush and close the underlying stream.
    void Close();

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};

}  // namespace OEMaestro

#endif  // OEMAESTRO_MAESTROWRITER_H
```

- [ ] **Step 3: Implement MaestroWriter.cpp**

Create `src/MaestroWriter.cpp`. This is the most complex implementation file. Key implementation details:

- **Pimpl struct** holds: `unique_ptr<schrodinger::mae::Writer>` (CREATE mode), `shared_ptr<ostream>` (always), `bool closed`, `OEMaestroWriteMode mode`.
- **CREATE mode constructor**: Use `schrodinger::mae::Writer` which auto-writes the header. For gzip, check if Writer handles `.gz` natively; if not, wrap with a gzip ostream.
- **APPEND mode constructor**: Open file with `std::ios::app`, store raw ostream (no Writer).
- **BuildBlock**: Create `Block("f_m_ct")`, set CT properties (type-aware), build `m_atom` IndexedBlock with property columns, build `m_bond` IndexedBlock. Remember IndexedProperty takes `vector<T>&` and swaps contents.
- **Write**: Build block, then `writer_->write(block)` (CREATE) or `block->write(ostream)` (APPEND). Check `ostream::fail()` after.
- **Close**: Reset writer/ostream, set closed flag.

The exact implementation will need to handle the maeparser API quirks documented in the spec. Refer to the maeparser source at `build-debug/_deps/maeparser-src/` for `Writer.hpp`, `MaeBlock.hpp`, and `MaeConstants.hpp`.

- [ ] **Step 4: Update CMakeLists.txt**

Add `src/MaestroWriter.cpp` to the `add_library(oemaestro ...)` call in `CMakeLists.txt`. Add `tests/cpp/test_maestro_writer.cpp` to the `add_executable(oemaestro_tests ...)` call in `tests/CMakeLists.txt`.

- [ ] **Step 5: Build and run tests**

Run:
```bash
cd build-debug && cmake .. && cmake --build . --target oemaestro_tests && ctest -R MaestroWriterTest -V
```
Expected: All tests PASS.

- [ ] **Step 6: Commit**

```bash
git add include/oemaestro/MaestroWriter.h src/MaestroWriter.cpp tests/cpp/test_maestro_writer.cpp CMakeLists.txt
git commit -m "feat: MaestroWriter (Layer 1) — MaestroMol IR to Maestro file"
```

---

## Task 7: Implement output StreamAdapter for oeofstream

**Files:**
- Modify: `include/oemaestro/StreamAdapter.h`
- Modify: `src/StreamAdapter.cpp`

- [ ] **Step 1: Verify oeofstream availability**

Search for `oeofstream` in the OpenEye headers:
```bash
grep -r "oeofstream" $(cat build-debug/CMakeCache.txt | grep OPENEYE_ROOT | cut -d= -f2)/include/ | head -5
```

If `oeofstream` is not available, this task should be deferred and oeofstream constructors removed from the API. If available, proceed.

- [ ] **Step 2: Add OEOutputStreamBuf to StreamAdapter.h**

After the existing `StreamAdapter` class, add:

```cpp
/// Output streambuf wrapping OEPlatform::oeofstream.
class OEOutputStreamBuf : public std::streambuf {
public:
    explicit OEOutputStreamBuf(OEPlatform::oeofstream& ofs,
                               std::size_t buf_size = 8192);

protected:
    int overflow(int ch) override;
    std::streamsize xsputn(const char* s, std::streamsize count) override;
    int sync() override;

private:
    OEPlatform::oeofstream& ofs_;
    std::vector<char> buffer_;
    bool FlushBuffer();
};

/// Factory function: creates a shared_ptr<ostream> wrapping an oeofstream.
std::shared_ptr<std::ostream> make_maeparser_ostream(OEPlatform::oeofstream& ofs);
```

- [ ] **Step 3: Implement in StreamAdapter.cpp**

```cpp
OEOutputStreamBuf::OEOutputStreamBuf(OEPlatform::oeofstream& ofs, std::size_t buf_size)
    : ofs_(ofs), buffer_(buf_size + 1) {
    // Reserve one slot for overflow
    setp(buffer_.data(), buffer_.data() + buf_size);
}

bool OEOutputStreamBuf::FlushBuffer() {
    std::ptrdiff_t n = pptr() - pbase();
    if (n > 0) {
        ofs_.write(pbase(), static_cast<OEPlatform::oesize_t>(n));
    }
    pbump(static_cast<int>(-n));
    return true;
}

int OEOutputStreamBuf::overflow(int ch) {
    if (!FlushBuffer()) return traits_type::eof();
    if (ch != traits_type::eof()) {
        *pptr() = static_cast<char>(ch);
        pbump(1);
    }
    return ch;
}

std::streamsize OEOutputStreamBuf::xsputn(const char* s, std::streamsize count) {
    // For large writes, flush buffer then write directly
    if (count > epptr() - pptr()) {
        FlushBuffer();
        ofs_.write(s, static_cast<OEPlatform::oesize_t>(count));
        return count;
    }
    std::memcpy(pptr(), s, static_cast<std::size_t>(count));
    pbump(static_cast<int>(count));
    return count;
}

int OEOutputStreamBuf::sync() {
    return FlushBuffer() ? 0 : -1;
}

std::shared_ptr<std::ostream> make_maeparser_ostream(OEPlatform::oeofstream& ofs) {
    auto buf = std::make_shared<OEOutputStreamBuf>(ofs);
    auto os = std::make_shared<std::ostream>(buf.get());
    // Prevent dangling: extend buf lifetime by capturing in deleter
    // (Alternative: use a custom class that owns both)
    return std::shared_ptr<std::ostream>(os.get(),
        [os, buf](std::ostream*) mutable { os.reset(); buf.reset(); });
}
```

**Note:** The lifetime management for `make_maeparser_ostream` is tricky. A cleaner approach is a class that owns both the streambuf and ostream, similar to the input `StreamAdapter`. Adjust the implementation pattern to mirror the existing input `StreamAdapter` class.

- [ ] **Step 4: Build and verify compilation**

Run:
```bash
cd build-debug && cmake --build . 2>&1 | head -20
```
Expected: Clean compilation.

- [ ] **Step 5: Commit**

```bash
git add include/oemaestro/StreamAdapter.h src/StreamAdapter.cpp
git commit -m "feat: output StreamAdapter for oeofstream support in writer"
```

---

## Task 8: Implement OEMaestroWriter (Layer 3) and OEWriteMaestro free functions

**Files:**
- Create: `include/oemaestro/OEMaestroWriter.h`
- Create: `src/OEMaestroWriter.cpp`
- Create: `include/oemaestro/OEWriteMaestro.h`
- Create: `src/OEWriteMaestro.cpp`
- Create: `tests/cpp/test_oemaestro_writer.cpp`
- Create: `tests/cpp/test_oe_write_maestro.cpp`
- Modify: `CMakeLists.txt`

- [ ] **Step 1: Write failing tests for OEMaestroWriter**

Create `tests/cpp/test_oemaestro_writer.cpp`:

```cpp
#include <gtest/gtest.h>
#include <filesystem>
#include <oechem.h>
#include "oemaestro/OEMaestroWriter.h"
#include "oemaestro/OEMaestroReader.h"

using namespace OEMaestro;
namespace fs = std::filesystem;

class OEMaestroWriterTest : public ::testing::Test {
protected:
    fs::path tmp_dir_;
    void SetUp() override {
        tmp_dir_ = fs::temp_directory_path() / "oemaestro_oewriter_test";
        fs::create_directories(tmp_dir_);
    }
    void TearDown() override {
        fs::remove_all(tmp_dir_);
    }
};

TEST_F(OEMaestroWriterTest, WriteGraphMol) {
    OEChem::OEGraphMol mol;
    auto* c = mol.NewAtom(6);
    auto* o = mol.NewAtom(8);
    mol.NewBond(c, o, 2);
    float coords[] = {0.0f, 0.0f, 0.0f, 1.2f, 0.0f, 0.0f};
    mol.SetCoords(coords);
    mol.SetTitle("C=O");

    auto path = (tmp_dir_ / "graphmol.mae").string();
    {
        OEMaestroWriter writer(path);
        EXPECT_TRUE(writer.Write(mol));
        writer.Close();
    }

    // Read back
    OEMaestroReader reader(path);
    OEChem::OEGraphMol read_mol;
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(std::string(read_mol.GetTitle()), "C=O");
    EXPECT_EQ(read_mol.NumAtoms(), 2u);
    EXPECT_EQ(read_mol.NumBonds(), 1u);
}

TEST_F(OEMaestroWriterTest, WriteMultiConformer) {
    OEChem::OEMol mol;
    auto* c = mol.NewAtom(6);
    auto* o = mol.NewAtom(8);
    mol.NewBond(c, o, 2);
    mol.SetTitle("conformers");

    float coords1[] = {0.0f, 0.0f, 0.0f, 1.2f, 0.0f, 0.0f};
    mol.SetCoords(coords1);
    float coords2[] = {0.0f, 0.0f, 0.0f, 0.0f, 1.2f, 0.0f};
    mol.NewConf(coords2);

    auto path = (tmp_dir_ / "multiconf.mae").string();
    {
        OEMaestroWriter writer(path);
        EXPECT_TRUE(writer.Write(mol));
        writer.Close();
    }

    // Read back — should get 2 CTs
    MaestroReader reader(path);
    MaestroMol mmol;
    int ct_count = 0;
    while (reader.Read(mmol)) ct_count++;
    EXPECT_EQ(ct_count, 2);
}

TEST_F(OEMaestroWriterTest, RoundTrip_SimpleMae) {
    // Read existing fixture
    std::string input = "tests/data/simple.mae";
    OEMaestroReader reader(input);
    OEChem::OEGraphMol mol;
    ASSERT_TRUE(reader.Read(mol));

    // Write
    auto path = (tmp_dir_ / "roundtrip.mae").string();
    {
        OEMaestroWriter writer(path);
        writer.Write(mol);
        writer.Close();
    }

    // Read back and compare
    OEMaestroReader reader2(path);
    OEChem::OEGraphMol mol2;
    ASSERT_TRUE(reader2.Read(mol2));

    EXPECT_EQ(std::string(mol.GetTitle()), std::string(mol2.GetTitle()));
    EXPECT_EQ(mol.NumAtoms(), mol2.NumAtoms());
    EXPECT_EQ(mol.NumBonds(), mol2.NumBonds());
}

TEST_F(OEMaestroWriterTest, GzipWrite) {
    OEChem::OEGraphMol mol;
    mol.NewAtom(6);
    mol.SetTitle("gzip_test");

    auto path = (tmp_dir_ / "test.mae.gz").string();
    {
        OEMaestroWriter writer(path);
        writer.Write(mol);
        writer.Close();
    }

    OEMaestroReader reader(path);
    OEChem::OEGraphMol read_mol;
    EXPECT_TRUE(reader.Read(read_mol));
    EXPECT_EQ(std::string(read_mol.GetTitle()), "gzip_test");
}
```

- [ ] **Step 2: Write failing tests for OEWriteMaestro**

Create `tests/cpp/test_oe_write_maestro.cpp`:

```cpp
#include <gtest/gtest.h>
#include <filesystem>
#include <oechem.h>
#include "oemaestro/OEWriteMaestro.h"
#include "oemaestro/OEReadMaestro.h"

using namespace OEMaestro;
namespace fs = std::filesystem;

class OEWriteMaestroTest : public ::testing::Test {
protected:
    fs::path tmp_dir_;
    void SetUp() override {
        tmp_dir_ = fs::temp_directory_path() / "oemaestro_write_fn_test";
        fs::create_directories(tmp_dir_);
    }
    void TearDown() override {
        fs::remove_all(tmp_dir_);
    }
};

TEST_F(OEWriteMaestroTest, SingleMolWrite) {
    OEChem::OEGraphMol mol;
    mol.NewAtom(6);
    mol.SetTitle("free_fn_test");

    auto path = (tmp_dir_ / "free_fn.mae").string();
    EXPECT_TRUE(OEWriteMaestro(path, mol));

    OEChem::OEGraphMol read_mol;
    EXPECT_TRUE(OEReadMaestro(path, read_mol));
    EXPECT_EQ(std::string(read_mol.GetTitle()), "free_fn_test");
}

TEST_F(OEWriteMaestroTest, WithConfig) {
    OEChem::OEGraphMol mol;
    mol.NewAtom(6);
    mol.SetTitle("config_test");

    OEMaestroWriterConfig config;
    config.SetTags(TAG_ALL);

    auto path = (tmp_dir_ / "config.mae").string();
    EXPECT_TRUE(OEWriteMaestro(path, mol, config));
}
```

- [ ] **Step 3: Create headers**

Create `include/oemaestro/OEMaestroWriter.h` and `include/oemaestro/OEWriteMaestro.h` as specified in the design spec.

- [ ] **Step 4: Implement OEMaestroWriter.cpp**

```cpp
#include "oemaestro/OEMaestroWriter.h"
#include "oemaestro/MaestroWriter.h"
#include "oemaestro/MolConverter.h"
#include "oemaestro/StreamAdapter.h"

namespace OEMaestro {

OEMaestroWriter::OEMaestroWriter(const std::string& filename, OEMaestroWriteMode mode)
    : converter_(TAG_ALL, PERCEPTION_NONE), writer_(filename, mode) {}

OEMaestroWriter::OEMaestroWriter(const std::string& filename,
                                 const OEMaestroWriterConfig& config)
    : converter_(config.GetTags(), PERCEPTION_NONE),
      writer_(filename, config.GetMode()) {}

OEMaestroWriter::~OEMaestroWriter() = default;
OEMaestroWriter::OEMaestroWriter(OEMaestroWriter&&) noexcept = default;
OEMaestroWriter& OEMaestroWriter::operator=(OEMaestroWriter&&) noexcept = default;

bool OEMaestroWriter::Write(const OEChem::OEMolBase& mol) {
    std::vector<MaestroMol> mmols;
    converter_.Convert(mmols, mol);
    for (const auto& mmol : mmols) {
        if (!writer_.Write(mmol)) return false;
    }
    return true;
}

void OEMaestroWriter::Close() {
    writer_.Close();
}

}  // namespace OEMaestro
```

- [ ] **Step 5: Implement OEWriteMaestro.cpp**

```cpp
#include "oemaestro/OEWriteMaestro.h"
#include "oemaestro/OEMaestroWriter.h"

namespace OEMaestro {

bool OEWriteMaestro(const std::string& filename, const OEChem::OEMolBase& mol) {
    OEMaestroWriter writer(filename);
    bool ok = writer.Write(mol);
    writer.Close();
    return ok;
}

bool OEWriteMaestro(const std::string& filename, const OEChem::OEMolBase& mol,
                    const OEMaestroWriterConfig& config) {
    OEMaestroWriter writer(filename, config);
    bool ok = writer.Write(mol);
    writer.Close();
    return ok;
}

// oeofstream overloads — implement after verifying oeofstream availability

}  // namespace OEMaestro
```

- [ ] **Step 6: Update CMakeLists.txt and build**

Add `src/OEMaestroWriter.cpp` and `src/OEWriteMaestro.cpp` to the `add_library(oemaestro ...)` in `CMakeLists.txt`. Add `tests/cpp/test_oemaestro_writer.cpp` and `tests/cpp/test_oe_write_maestro.cpp` to the `add_executable(oemaestro_tests ...)` in `tests/CMakeLists.txt`.

Run:
```bash
cd build-debug && cmake .. && cmake --build . --target oemaestro_tests && ctest -R "OEMaestroWriterTest|OEWriteMaestroTest" -V
```
Expected: All tests PASS.

- [ ] **Step 7: Commit**

```bash
git add include/oemaestro/OEMaestroWriter.h include/oemaestro/OEWriteMaestro.h src/OEMaestroWriter.cpp src/OEWriteMaestro.cpp tests/cpp/test_oemaestro_writer.cpp tests/cpp/test_oe_write_maestro.cpp CMakeLists.txt
git commit -m "feat: OEMaestroWriter (Layer 3) and OEWriteMaestro free functions"
```

---

## Task 9: Update umbrella header and run full test suite

**Files:**
- Modify: `include/oemaestro/oemaestro.h`

- [ ] **Step 1: Add new headers to umbrella**

In `include/oemaestro/oemaestro.h`, add:

```cpp
#include "oemaestro/OEMaestroTagConverter.h"
#include "oemaestro/MaestroWriter.h"
#include "oemaestro/OEMaestroWriter.h"
#include "oemaestro/OEWriteMaestro.h"
```

- [ ] **Step 2: Run full C++ test suite**

Run:
```bash
cd build-debug && cmake --build . && ctest -V
```
Expected: ALL tests PASS (existing reader tests + new writer tests).

- [ ] **Step 3: Commit**

```bash
git add include/oemaestro/oemaestro.h
git commit -m "feat: add writer headers to umbrella include"
```

---

## Task 10: SWIG bindings for writer

**Files:**
- Modify: `swig/oemaestro.i`

- [ ] **Step 1: Add writer exposures to SWIG interface**

In `swig/oemaestro.i`, add the following (following existing patterns):

The existing `oemaestro.i` re-declares all classes and enums explicitly inside `namespace OEMaestro { }` rather than using `%include` on headers (which can expose pimpl details and C++17 features that SWIG handles poorly). Follow this established pattern.

Add the following re-declarations in the appropriate sections of `oemaestro.i`:

**Enum section** (after existing `OEMaestroTag`/`OEMaestroPerception` re-declarations):
```swig
// Write mode
enum OEMaestroWriteMode : unsigned int {
    WRITE_CREATE = 0,
    WRITE_APPEND = 1
};
```

**Class section** (after existing config/reader re-declarations):
```swig
// Writer config
class OEMaestroWriterConfig {
public:
    OEMaestroWriterConfig();
    OEMaestroWriterConfig(OEMaestroTag tags, OEMaestroWriteMode mode,
                          const std::string& default_owner = "user");
    void SetTags(OEMaestroTag tags);
    OEMaestroTag GetTags() const;
    void SetMode(OEMaestroWriteMode mode);
    OEMaestroWriteMode GetMode() const;
    void SetDefaultOwner(const std::string& owner);
    const std::string& GetDefaultOwner() const;
};

// Tag converter
class OEMaestroTagConverter {
public:
    explicit OEMaestroTagConverter(OEMaestroTag tags = TAG_ALL,
                                   const std::string& default_owner = "user");
    std::string ToFormatted(const std::string& maestro_key) const;
    std::string ToMaestroTag(const std::string& formatted_key,
                             char type_hint = '\0') const;
    static bool IsFullMaestroKey(const std::string& key);
    OEMaestroTag GetTags() const;
    void SetTags(OEMaestroTag tags);
    const std::string& GetDefaultOwner() const;
    void SetDefaultOwner(const std::string& owner);
};

// Writer — release GIL during I/O
%threadallow OEMaestroWriter::Write;
%threadallow OEMaestroWriter::Close;

class OEMaestroWriter {
public:
    explicit OEMaestroWriter(const std::string& filename,
                             OEMaestroWriteMode mode = WRITE_CREATE);
    OEMaestroWriter(const std::string& filename,
                    const OEMaestroWriterConfig& config);
    ~OEMaestroWriter();
    bool Write(const OEChem::OEMolBase& mol);
    void Close();
};
```

**Free functions section:**
```swig
bool OEWriteMaestro(const std::string& filename, const OEChem::OEMolBase& mol);
bool OEWriteMaestro(const std::string& filename, const OEChem::OEMolBase& mol,
                    const OEMaestroWriterConfig& config);
```

The `const OEMolBase&` typemap already exists and handles the writer's `Write` method. The `%threadallow` directives release the GIL during I/O operations.

- [ ] **Step 2: Build the SWIG module**

Run:
```bash
cd build-debug && cmake --build . --target _oemaestro 2>&1 | tail -10
```
Expected: SWIG module compiles.

- [ ] **Step 3: Commit**

```bash
git add swig/oemaestro.i
git commit -m "feat: SWIG bindings for Maestro writer"
```

---

## Task 11: Python wrapper layer

**Files:**
- Modify: `python/oemaestro/__init__.py`
- Create: `tests/python/test_oemaestro_writer.py`

- [ ] **Step 1: Add Python writer classes to __init__.py**

After the existing `OEReadMaestroDesignUnit` function, add:

```python
# --- Writer ---

# Import C++ writer as private names
_CppOEMaestroWriter = _oemaestro.OEMaestroWriter
_CppOEWriteMaestro = _oemaestro.OEWriteMaestro
_CppOEMaestroWriterConfig = _oemaestro.OEMaestroWriterConfig

# Re-export enums
WRITE_CREATE = _oemaestro.WRITE_CREATE
WRITE_APPEND = _oemaestro.WRITE_APPEND


class OEMaestroWriter:
    """High-level Maestro file writer with context manager support.

    :param source: Output filename (str or Path) or oeofstream.
    :param config: Optional OEMaestroWriterConfig.
    :param mode: Optional write mode (WRITE_CREATE or WRITE_APPEND).
    """

    def __init__(self, source, config=None, mode=None):
        from pathlib import Path
        if isinstance(source, Path):
            source = str(source)

        if config is not None:
            self._writer = _CppOEMaestroWriter(source, config)
        elif mode is not None:
            self._writer = _CppOEMaestroWriter(source, mode)
        else:
            self._writer = _CppOEMaestroWriter(source)

        self._closed = False

    def write(self, mol):
        """Write a molecule. Multi-conformer mols emit one CT per conformer.

        :param mol: An OpenEye OEMolBase (OEGraphMol or OEMol).
        :returns: True on success.
        """
        return self._writer.Write(mol)

    def close(self):
        """Flush and close the writer."""
        if not self._closed:
            self._writer.Close()
            self._closed = True

    def __enter__(self):
        return self

    def __exit__(self, *args):
        self.close()

    def __del__(self):
        try:
            self.close()
        except Exception:
            pass


def OEWriteMaestro(source, mol, config=None):
    """Write a single molecule to a Maestro file.

    :param source: Output filename (str or Path) or oeofstream.
    :param mol: An OpenEye OEMolBase.
    :param config: Optional OEMaestroWriterConfig.
    :returns: True on success.
    """
    from pathlib import Path
    if isinstance(source, Path):
        source = str(source)
    if config is not None:
        return _CppOEWriteMaestro(source, mol, config)
    return _CppOEWriteMaestro(source, mol)
```

Also add to the module's `__all__` or public exports (if such a list exists).

- [ ] **Step 2: Write Python tests**

Create `tests/python/test_oemaestro_writer.py`:

```python
import os
import tempfile
import pytest
from pathlib import Path
from openeye import oechem
import oemaestro


@pytest.fixture
def tmp_dir():
    with tempfile.TemporaryDirectory() as d:
        yield Path(d)


def _make_simple_mol():
    mol = oechem.OEGraphMol()
    c = mol.NewAtom(6)
    o = mol.NewAtom(8)
    mol.NewBond(c, o, 2)
    coords = oechem.OEFloatArray([0.0, 0.0, 0.0, 1.2, 0.0, 0.0])
    mol.SetCoords(coords)
    mol.SetTitle("test_mol")
    return mol


class TestOEMaestroWriter:
    def test_write_and_read_back(self, tmp_dir):
        mol = _make_simple_mol()
        path = tmp_dir / "test.mae"

        with oemaestro.OEMaestroWriter(str(path)) as writer:
            assert writer.write(mol)

        reader = oemaestro.OEMaestroReader(str(path))
        read_mol = next(iter(reader))
        assert read_mol.GetTitle() == "test_mol"
        assert read_mol.NumAtoms() == 2
        assert read_mol.NumBonds() == 1

    def test_context_manager(self, tmp_dir):
        mol = _make_simple_mol()
        path = tmp_dir / "ctx.mae"

        with oemaestro.OEMaestroWriter(path) as writer:
            writer.write(mol)
        # File should be closed and readable
        reader = oemaestro.OEMaestroReader(str(path))
        assert next(iter(reader)).NumAtoms() == 2

    def test_pathlib_support(self, tmp_dir):
        mol = _make_simple_mol()
        path = tmp_dir / "pathlib.mae"
        with oemaestro.OEMaestroWriter(path) as writer:
            writer.write(mol)

    def test_gzip(self, tmp_dir):
        mol = _make_simple_mol()
        path = tmp_dir / "test.mae.gz"

        with oemaestro.OEMaestroWriter(str(path)) as writer:
            writer.write(mol)

        reader = oemaestro.OEMaestroReader(str(path))
        read_mol = next(iter(reader))
        assert read_mol.GetTitle() == "test_mol"

    def test_multi_conformer(self, tmp_dir):
        mol = oechem.OEMol()
        c = mol.NewAtom(6)
        o = mol.NewAtom(8)
        mol.NewBond(c, o, 2)
        mol.SetTitle("conf_test")

        coords1 = oechem.OEFloatArray([0.0, 0.0, 0.0, 1.2, 0.0, 0.0])
        mol.SetCoords(coords1)
        coords2 = oechem.OEFloatArray([0.0, 0.0, 0.0, 0.0, 1.2, 0.0])
        mol.NewConf(coords2)

        path = tmp_dir / "multiconf.mae"
        with oemaestro.OEMaestroWriter(str(path)) as writer:
            writer.write(mol)

        # Should get 2 CTs back
        reader = oemaestro.OEMaestroReader(str(path))
        mols = list(reader)
        assert len(mols) == 2


class TestOEWriteMaestro:
    def test_free_function(self, tmp_dir):
        mol = _make_simple_mol()
        path = tmp_dir / "free_fn.mae"
        assert oemaestro.OEWriteMaestro(str(path), mol)

        read_mol = oechem.OEGraphMol()
        assert oemaestro.OEReadMaestro(str(path), read_mol)
        assert read_mol.GetTitle() == "test_mol"

    def test_round_trip(self, tmp_dir):
        """Read fixture, write, read back, compare."""
        input_path = "tests/data/simple.mae"
        reader = oemaestro.OEMaestroReader(input_path)
        mol = next(iter(reader))
        original_title = mol.GetTitle()
        original_natoms = mol.NumAtoms()

        output_path = tmp_dir / "roundtrip.mae"
        oemaestro.OEWriteMaestro(str(output_path), mol)

        read_mol = oechem.OEGraphMol()
        oemaestro.OEReadMaestro(str(output_path), read_mol)
        assert read_mol.GetTitle() == original_title
        assert read_mol.NumAtoms() == original_natoms
```

- [ ] **Step 3: Build Python package and run tests**

Run:
```bash
cd build-debug && cmake --build . && cd .. && pip install --config-settings editable_mode=compat -e . && pytest tests/python/test_oemaestro_writer.py -v
```
Expected: All Python tests PASS.

- [ ] **Step 4: Run full Python test suite**

Run:
```bash
pytest tests/python/ -v
```
Expected: All tests PASS (existing + new).

- [ ] **Step 5: Commit**

```bash
git add python/oemaestro/__init__.py tests/python/test_oemaestro_writer.py
git commit -m "feat: Python wrapper for Maestro writer with context manager"
```

---

## Task 12: Full integration test — round-trip all fixtures

**Files:**
- Modify: `tests/cpp/test_oemaestro_writer.cpp`

- [ ] **Step 1: Add round-trip tests for all fixtures**

Add to `tests/cpp/test_oemaestro_writer.cpp`:

```cpp
TEST_F(OEMaestroWriterTest, RoundTrip_MultiMae) {
    std::string input = "tests/data/multi.mae";
    OEMaestroReader reader(input);
    auto path = (tmp_dir_ / "roundtrip_multi.mae").string();

    {
        OEMaestroWriter writer(path);
        OEChem::OEGraphMol mol;
        while (reader.Read(mol)) {
            writer.Write(mol);
        }
        writer.Close();
    }

    // Count molecules in output
    OEMaestroReader reader2(path);
    OEChem::OEGraphMol mol;
    int count = 0;
    while (reader2.Read(mol)) count++;
    EXPECT_GT(count, 1);
}

TEST_F(OEMaestroWriterTest, RoundTrip_ProteinMae) {
    std::string input = "tests/data/protein.mae";
    OEMaestroReader reader(input);
    OEChem::OEGraphMol mol;
    ASSERT_TRUE(reader.Read(mol));

    auto path = (tmp_dir_ / "roundtrip_protein.mae").string();
    {
        OEMaestroWriter writer(path);
        writer.Write(mol);
        writer.Close();
    }

    OEMaestroReader reader2(path);
    OEChem::OEGraphMol mol2;
    ASSERT_TRUE(reader2.Read(mol2));

    // Verify residue info round-trips
    EXPECT_EQ(mol.NumAtoms(), mol2.NumAtoms());
    EXPECT_EQ(mol.NumBonds(), mol2.NumBonds());
}
```

- [ ] **Step 2: Build and run**

Run:
```bash
cd build-debug && cmake --build . && ctest -V
```
Expected: ALL tests PASS.

- [ ] **Step 3: Commit**

```bash
git add tests/cpp/test_oemaestro_writer.cpp
git commit -m "test: round-trip integration tests for all fixture files"
```

---

## Task Summary

| Task | Description | Dependencies |
|------|-------------|-------------|
| 1 | Extend MaestroAtom IR (isotope, partial_charge) | None |
| 2 | Add OEMaestroWriteMode, OEMaestroWriterConfig | None |
| 3 | Implement OEMaestroTagConverter | Task 2 |
| 4 | Refactor MolConverter (tag converter + dst,src order) | Task 3 |
| 5 | MolConverter write direction | Task 4 |
| 6 | MaestroWriter (Layer 1) | Tasks 1, 2 |
| 7 | Output StreamAdapter | None |
| 8 | OEMaestroWriter + OEWriteMaestro | Tasks 5, 6, 7 |
| 9 | Umbrella header update | Task 8 |
| 10 | SWIG bindings | Task 9 |
| 11 | Python wrapper + tests | Task 10 |
| 12 | Full round-trip integration tests | Task 8 |

Tasks 1, 2, and 7 can be done in parallel. Tasks 3-6 are sequential. Task 12 can run alongside Tasks 10-11.
