# OEMaestro Template Alignment Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Align oemaestro to the openeye-swig cookiecutter template's patterns, tools, and conventions so all projects in this family share infrastructure.

**Architecture:** Replace custom version management (`scripts/version.py`) with `vrzn`; refactor hand-written SWIG typemaps to use the template's macro-based system; adopt the TOML-driven `build_python.py`; update `__init__.py` symlink strategy; modernize CI workflow to use GitHub variables; restructure test CMake to match template nesting.

**Tech Stack:** vrzn, SWIG 5, scikit-build-core, CMake 3.16+, GoogleTest 1.15.2, GitHub Actions

---

## File Map

| Action | File | Responsibility |
|--------|------|----------------|
| Replace | `scripts/build_python.py` | TOML-driven wheel build (template copy) |
| Delete  | `scripts/version.py` | Replaced by vrzn |
| Create  | `vrzn.toml` | Version location registry for vrzn |
| Modify  | `pyproject.toml` | Add `[tool.oe-build]`, add vrzn to dev deps |
| Modify  | `swig/oemaestro.i` | Refactor typemaps to macro-based system, add version macros |
| Modify  | `python/oemaestro/__init__.py` | Align symlink strategy to template |
| Modify  | `.github/workflows/build-wheels.yml` | Use `vars.*`, add validation step |
| Create  | `tests/cpp/CMakeLists.txt` | Nested test build (GTest fetch + sources) |
| Modify  | `tests/CMakeLists.txt` | Delegate to `tests/cpp/` subdirectory |
| Modify  | `CMakeLists.txt` | Minor universal2 alignment |

---

### Task 1: Add vrzn.toml and Remove scripts/version.py

**Files:**
- Create: `vrzn.toml`
- Delete: `scripts/version.py`
- Modify: `pyproject.toml` (add vrzn to dev deps)

- [ ] **Step 1: Create vrzn.toml**

```toml
[[locations]]
file = "pyproject.toml"
type = "pyproject-version"

[[locations]]
file = "python/pyproject.toml"
type = "pyproject-version"

[[locations]]
file = "python/oemaestro/__init__.py"
type = "python-dunder"

[[locations]]
file = "python/oemaestro/__init__.py"
type = "python-version-info"

[[locations]]
file = "CMakeLists.txt"
type = "cmake-project"

[[locations]]
file = "include/oemaestro/oemaestro.h"
type = "c-define"
prefix = "OEMAESTRO"

[[locations]]
file = "swig/oemaestro.i"
type = "c-define"
prefix = "OEMAESTRO"
```

Note: The SWIG `.i` file does not yet have version macros. They will be added in Task 3 when we refactor the typemaps.

- [ ] **Step 2: Add vrzn to dev dependencies in pyproject.toml**

In `pyproject.toml`, change:
```toml
dev = ["pytest>=7.0"]
```
to:
```toml
dev = ["pytest>=7.0", "vrzn>=0.1.0"]
```

- [ ] **Step 3: Verify vrzn reads all locations correctly**

Run: `cd /Users/johnss51/Development/cpp/oemaestro && vrzn get`

Expected: All locations show version `0.5.2` except the SWIG `.i` file (which will fail until Task 3 adds the defines). Verify the other 6 locations are found and consistent.

- [ ] **Step 4: Delete scripts/version.py**

Remove the file: `scripts/version.py`

- [ ] **Step 5: Commit**

```bash
git add vrzn.toml pyproject.toml
git rm scripts/version.py
git commit -m "refactor: replace scripts/version.py with vrzn for version management"
```

---

### Task 2: Add [tool.oe-build] Section to pyproject.toml

**Files:**
- Modify: `pyproject.toml`

- [ ] **Step 1: Add [tool.oe-build] section**

Append to the end of `pyproject.toml` (after the `[tool.pytest.ini_options]` section):

```toml
# =============================================================================
# TOML-driven build configuration for scripts/build_python.py
# =============================================================================
# This section is read by build_python.py to parameterize the build.
# The script itself is identical across all projects — only this config changes.
[tool.oe-build]
package-name = "oemaestro"
cmake-test-flag = "OEMAESTRO_BUILD_TESTS"
rpath-strategy = "platform"  # "platform" = @loader_path/../openeye/libs/{platform}, "simple" = @loader_path

# OpenEye libraries that are expected to be missing from delocate
# (they are provided at runtime by openeye-toolkits, not bundled in the wheel)
expected-missing-libs = [
    "liboechem", "liboesystem", "liboeplatform",
    "liboemath", "libzstd",
]

# Additional CMake defines passed during wheel build (beyond the standard ones)
[tool.oe-build.extra-cmake-defines]
```

- [ ] **Step 2: Commit**

```bash
git add pyproject.toml
git commit -m "build: add [tool.oe-build] section for TOML-driven wheel builds"
```

---

### Task 3: Replace build_python.py with Template Version

**Files:**
- Replace: `scripts/build_python.py`

- [ ] **Step 1: Replace build_python.py**

Copy `/Users/johnss51/Development/cookiecutter/openeye-swig/{{cookiecutter.project_slug}}/scripts/build_python.py` to `/Users/johnss51/Development/cpp/oemaestro/scripts/build_python.py`.

The template's `build_python.py` is generic — it reads all project-specific values from `[tool.oe-build]` in `pyproject.toml`. No modifications needed.

- [ ] **Step 2: Verify the script loads config correctly**

Run: `cd /Users/johnss51/Development/cpp/oemaestro && python scripts/build_python.py --help`

Expected: Help text prints without errors. The script should find `[tool.oe-build]` and show usage.

- [ ] **Step 3: Commit**

```bash
git add scripts/build_python.py
git commit -m "build: replace project-specific build_python.py with generic TOML-driven version"
```

---

### Task 4: Refactor SWIG Typemaps to Macro-Based System

This is the largest change. The current `swig/oemaestro.i` has hand-written typemaps for 3 OpenEye types (`OEMolBase`, `OEDesignUnit`, `OEUnaryAtomPred`). The template provides macro-based typemaps covering 30+ types. We need to:

1. Replace the hand-written type checkers with `DEFINE_OE_TYPE_CHECKER` macro
2. Replace the hand-written typemaps with `OE_CROSS_RUNTIME_REF_TYPEMAPS` macro
3. Add forward declarations for the full type library
4. Add version macros
5. Preserve oemaestro-specific content (classes, enums, extensions, exception handling)

**Files:**
- Modify: `swig/oemaestro.i`

- [ ] **Step 1: Replace the cross-runtime compatibility section (lines 35-225)**

Replace everything from the forward declarations through the typemaps (lines 35-225) with the template's macro-based system. This means replacing:

1. The minimal forward declarations (lines 38-45) with the full set from the template (OEChem, OEBio, OEDocking, OEPlatform, OESystem namespaces)
2. The hand-written `_SwigPyObjectCompat`, `_oemaestro_extract_swig_ptr`, `_oemaestro_is_oemolbase`, `_oemaestro_is_oedesignunit`, `_oemaestro_is_oeunaryatompred` (lines 55-116) with the template's `_SwigPyObjectCompat` + `_oemaestro_extract_swig_ptr` + `DEFINE_OE_TYPE_CHECKER` macro + all checker instantiations
3. The 6 hand-written typemaps (lines 119-225) with the `OE_CROSS_RUNTIME_REF_TYPEMAPS` and `OE_CROSS_RUNTIME_NULLABLE_PTR_TYPEMAPS` macro definitions + all instantiations

**Preserve** these oemaestro-specific items that must remain:
- The `OEChem::OEUnaryAtomPred` typedef in the `%{ %}` block (lines 27-32)
- All the oemaestro includes in the `%{ %}` block (lines 6-21)
- The `OEUnaryAtomPred` forward declaration (add to the OEChem forward decls)
- A typemap for `OEUnaryAtomPred` (the template doesn't include this; add it as an `OE_CROSS_RUNTIME_REF_TYPEMAPS` call)

The new forward declarations section should be:

```swig
// ============================================================================
// Forward declarations for cross-module SWIG type resolution
// ============================================================================
namespace OEChem {
    class OEMolBase;
    class OEMCMolBase;
    class OEMol;
    class OEGraphMol;
    class OEAtomBase;
    class OEBondBase;
    class OEConfBase;
    class OEMatchBase;
    class OEMolDatabase;
    class oemolistream;
    class oemolostream;
    class OEQMol;
    class OEResidue;
    class OEUniMolecularRxn;
    class OEUnaryAtomPred;
}

namespace OEBio {
    class OEDesignUnit;
    class OEHierView;
    class OEHierResidue;
    class OEHierFragment;
    class OEHierChain;
    class OEInteractionHint;
    class OEInteractionHintContainer;
}

namespace OEDocking {
    class OEReceptor;
}

namespace OEPlatform {
    class oeifstream;
    class oeofstream;
    class oeisstream;
    class oeosstream;
}

namespace OESystem {
    class OEScalarGrid;
    class OERecord;
    class OEMolRecord;
}
```

The new cross-runtime section in `%{ %}` should use:
```c
struct _SwigPyObjectCompat {
    PyObject_HEAD
    void *ptr;
};

static void* _oemaestro_extract_swig_ptr(PyObject* obj) {
    PyObject* thisAttr = PyObject_GetAttrString(obj, "this");
    if (!thisAttr) {
        PyErr_Clear();
        return NULL;
    }
    void* ptr = ((_SwigPyObjectCompat*)thisAttr)->ptr;
    Py_DECREF(thisAttr);
    return ptr;
}

#define DEFINE_OE_TYPE_CHECKER(TAG, MODULE, CLASS) \
    static PyObject* _oemaestro_oe_##TAG##_type = NULL; \
    static bool _oemaestro_is_##TAG(PyObject* obj) { \
        if (!_oemaestro_oe_##TAG##_type) { \
            PyObject* mod = PyImport_ImportModule(MODULE); \
            if (mod) { \
                _oemaestro_oe_##TAG##_type = PyObject_GetAttrString(mod, CLASS); \
                Py_DECREF(mod); \
            } \
            if (!_oemaestro_oe_##TAG##_type) return false; \
        } \
        return PyObject_IsInstance(obj, _oemaestro_oe_##TAG##_type) == 1; \
    }

// ---- Molecule types (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oemolbase,    "openeye.oechem", "OEMolBase")
DEFINE_OE_TYPE_CHECKER(oemcmolbase,  "openeye.oechem", "OEMCMolBase")
DEFINE_OE_TYPE_CHECKER(oemol,        "openeye.oechem", "OEMol")
DEFINE_OE_TYPE_CHECKER(oegraphmol,   "openeye.oechem", "OEGraphMol")
DEFINE_OE_TYPE_CHECKER(oeqmol,       "openeye.oechem", "OEQMol")

// ---- Atom / bond / conformer / residue (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oeatombase,   "openeye.oechem", "OEAtomBase")
DEFINE_OE_TYPE_CHECKER(oebondbase,   "openeye.oechem", "OEBondBase")
DEFINE_OE_TYPE_CHECKER(oeconfbase,   "openeye.oechem", "OEConfBase")
DEFINE_OE_TYPE_CHECKER(oeresidue,    "openeye.oechem", "OEResidue")
DEFINE_OE_TYPE_CHECKER(oematchbase,  "openeye.oechem", "OEMatchBase")

// ---- Molecule I/O (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oemolistream, "openeye.oechem", "oemolistream")
DEFINE_OE_TYPE_CHECKER(oemolostream, "openeye.oechem", "oemolostream")
DEFINE_OE_TYPE_CHECKER(oemoldatabase,"openeye.oechem", "OEMolDatabase")

// ---- Reactions (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oeunimolecularrxn, "openeye.oechem", "OEUniMolecularRxn")

// ---- Predicates (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oeunaryatompred, "openeye.oechem", "OEUnaryAtomPred")

// ---- Platform streams (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oeifstream,   "openeye.oechem", "oeifstream")
DEFINE_OE_TYPE_CHECKER(oeofstream,   "openeye.oechem", "oeofstream")
DEFINE_OE_TYPE_CHECKER(oeisstream,   "openeye.oechem", "oeisstream")
DEFINE_OE_TYPE_CHECKER(oeosstream,   "openeye.oechem", "oeosstream")

// ---- Records (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oerecord,     "openeye.oechem", "OERecord")
DEFINE_OE_TYPE_CHECKER(oemolrecord,  "openeye.oechem", "OEMolRecord")

// ---- Bio / hierarchy (openeye.oechem) ----
DEFINE_OE_TYPE_CHECKER(oedesignunit, "openeye.oechem", "OEDesignUnit")
DEFINE_OE_TYPE_CHECKER(oehierview,   "openeye.oechem", "OEHierView")
DEFINE_OE_TYPE_CHECKER(oehierresidue,"openeye.oechem", "OEHierResidue")
DEFINE_OE_TYPE_CHECKER(oehierfragment,"openeye.oechem","OEHierFragment")
DEFINE_OE_TYPE_CHECKER(oehierchain,  "openeye.oechem", "OEHierChain")
DEFINE_OE_TYPE_CHECKER(oeinteractionhint,          "openeye.oechem", "OEInteractionHint")
DEFINE_OE_TYPE_CHECKER(oeinteractionhintcontainer, "openeye.oechem", "OEInteractionHintContainer")

// ---- Grid (openeye.oegrid) ----
DEFINE_OE_TYPE_CHECKER(oescalargrid, "openeye.oegrid", "OEScalarGrid")

// ---- Docking (openeye.oedocking) ----
DEFINE_OE_TYPE_CHECKER(oereceptor,   "openeye.oedocking", "OEReceptor")

#undef DEFINE_OE_TYPE_CHECKER

// ---- OEScalarGrid return-type helper (zero-copy pointer swap) ----
static PyObject* _oemaestro_wrap_as_oe_grid(OESystem::OEScalarGrid* grid) {
    if (!grid) {
        Py_RETURN_NONE;
    }
    PyObject* oegrid_mod = PyImport_ImportModule("openeye.oegrid");
    if (!oegrid_mod) {
        delete grid;
        return NULL;
    }
    PyObject* grid_cls = PyObject_GetAttrString(oegrid_mod, "OEScalarGrid");
    Py_DECREF(oegrid_mod);
    if (!grid_cls) {
        delete grid;
        return NULL;
    }
    PyObject* oe_grid = PyObject_CallNoArgs(grid_cls);
    Py_DECREF(grid_cls);
    if (!oe_grid) {
        delete grid;
        return NULL;
    }
    PyObject* thisAttr = PyObject_GetAttrString(oe_grid, "this");
    if (!thisAttr) {
        PyErr_Clear();
        Py_DECREF(oe_grid);
        delete grid;
        return NULL;
    }
    _SwigPyObjectCompat* swig_this = (_SwigPyObjectCompat*)thisAttr;
    delete reinterpret_cast<OESystem::OEScalarGrid*>(swig_this->ptr);
    swig_this->ptr = grid;
    Py_DECREF(thisAttr);
    return oe_grid;
}
```

The typemap macros and instantiations should be placed after the `%}` closing brace, before the STL includes section:

```swig
// ============================================================================
// Typemap generator macros
// ============================================================================

%define OE_CROSS_RUNTIME_REF_TYPEMAPS(CPP_TYPE, CHECKER, ERR_MSG)

%typemap(in) const CPP_TYPE& (void *argp = 0, int res = 0) {
    res = SWIG_ConvertPtr($input, &argp, $descriptor, 0);
    if (!SWIG_IsOK(res)) {
        if (CHECKER($input)) {
            argp = _oemaestro_extract_swig_ptr($input);
            if (argp) res = SWIG_OK;
        }
    }
    if (!SWIG_IsOK(res)) {
        SWIG_exception_fail(SWIG_ArgError(res), ERR_MSG);
    }
    if (!argp) {
        SWIG_exception_fail(SWIG_NullReferenceError, "Null reference.");
    }
    $1 = reinterpret_cast< $1_ltype >(argp);
}

%typemap(typecheck, precedence=10) const CPP_TYPE& {
    void *vptr = 0;
    int res = SWIG_ConvertPtr($input, &vptr, $descriptor, SWIG_POINTER_NO_NULL);
    $1 = SWIG_IsOK(res) ? 1 : CHECKER($input) ? 1 : 0;
}

%typemap(in) CPP_TYPE& (void *argp = 0, int res = 0) {
    res = SWIG_ConvertPtr($input, &argp, $descriptor, 0);
    if (!SWIG_IsOK(res)) {
        if (CHECKER($input)) {
            argp = _oemaestro_extract_swig_ptr($input);
            if (argp) res = SWIG_OK;
        }
    }
    if (!SWIG_IsOK(res)) {
        SWIG_exception_fail(SWIG_ArgError(res), ERR_MSG);
    }
    if (!argp) {
        SWIG_exception_fail(SWIG_NullReferenceError, "Null reference.");
    }
    $1 = reinterpret_cast< $1_ltype >(argp);
}

%typemap(typecheck, precedence=10) CPP_TYPE& {
    void *vptr = 0;
    int res = SWIG_ConvertPtr($input, &vptr, $descriptor, SWIG_POINTER_NO_NULL);
    $1 = SWIG_IsOK(res) ? 1 : CHECKER($input) ? 1 : 0;
}

%enddef

%define OE_CROSS_RUNTIME_NULLABLE_PTR_TYPEMAPS(CPP_TYPE, CHECKER, ERR_MSG)

%typemap(in) const CPP_TYPE* (void *argp = 0, int res = 0) {
    if ($input == Py_None) {
        $1 = NULL;
    } else {
        res = SWIG_ConvertPtr($input, &argp, $descriptor, 0);
        if (!SWIG_IsOK(res)) {
            if (CHECKER($input)) {
                argp = _oemaestro_extract_swig_ptr($input);
                if (argp) res = SWIG_OK;
            }
        }
        if (!SWIG_IsOK(res)) {
            SWIG_exception_fail(SWIG_ArgError(res), ERR_MSG);
        }
        $1 = reinterpret_cast< $1_ltype >(argp);
    }
}

%typemap(typecheck, precedence=10) const CPP_TYPE* {
    if ($input == Py_None) {
        $1 = 1;
    } else {
        void *vptr = 0;
        int res = SWIG_ConvertPtr($input, &vptr, $descriptor, 0);
        $1 = SWIG_IsOK(res) ? 1 : CHECKER($input) ? 1 : 0;
    }
}

%enddef

// ============================================================================
// Typemap declarations for all OpenEye types
// ============================================================================

// ---- Molecule hierarchy (OEChem) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEMolBase,    _oemaestro_is_oemolbase,    "Expected OEMolBase-derived object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEMCMolBase,  _oemaestro_is_oemcmolbase,  "Expected OEMCMolBase-derived object (OEMCMolBase or OEMol).")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEMol,        _oemaestro_is_oemol,        "Expected OEMol object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEGraphMol,   _oemaestro_is_oegraphmol,   "Expected OEGraphMol object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEQMol,       _oemaestro_is_oeqmol,       "Expected OEQMol object.")

// ---- Atom / bond / conformer / residue / match (OEChem) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEAtomBase,   _oemaestro_is_oeatombase,   "Expected OEAtomBase-derived object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEBondBase,   _oemaestro_is_oebondbase,   "Expected OEBondBase-derived object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEConfBase,   _oemaestro_is_oeconfbase,   "Expected OEConfBase-derived object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEResidue,    _oemaestro_is_oeresidue,    "Expected OEResidue object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEMatchBase,  _oemaestro_is_oematchbase,  "Expected OEMatchBase-derived object.")

// ---- Molecule I/O (OEChem) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::oemolistream,  _oemaestro_is_oemolistream, "Expected oemolistream object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::oemolostream,  _oemaestro_is_oemolostream, "Expected oemolostream object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEMolDatabase, _oemaestro_is_oemoldatabase,"Expected OEMolDatabase object.")

// ---- Reactions (OEChem) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEUniMolecularRxn, _oemaestro_is_oeunimolecularrxn, "Expected OEUniMolecularRxn object.")

// ---- Predicates (OEChem -- oemaestro-specific) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEUnaryAtomPred, _oemaestro_is_oeunaryatompred, "Expected OEUnaryAtomPred object.")

// ---- Platform streams (OEPlatform) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEPlatform::oeifstream, _oemaestro_is_oeifstream, "Expected oeifstream object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEPlatform::oeofstream, _oemaestro_is_oeofstream, "Expected oeofstream object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEPlatform::oeisstream, _oemaestro_is_oeisstream, "Expected oeisstream object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEPlatform::oeosstream, _oemaestro_is_oeosstream, "Expected oeosstream object.")

// ---- Records (OESystem) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OESystem::OERecord,    _oemaestro_is_oerecord,    "Expected OERecord object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OESystem::OEMolRecord, _oemaestro_is_oemolrecord, "Expected OEMolRecord object.")

// ---- Bio / hierarchy (OEBio) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEBio::OEDesignUnit,   _oemaestro_is_oedesignunit, "Expected OEDesignUnit object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEBio::OEHierView,     _oemaestro_is_oehierview,   "Expected OEHierView object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEBio::OEHierResidue,  _oemaestro_is_oehierresidue,"Expected OEHierResidue object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEBio::OEHierFragment,  _oemaestro_is_oehierfragment,"Expected OEHierFragment object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEBio::OEHierChain,    _oemaestro_is_oehierchain,  "Expected OEHierChain object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEBio::OEInteractionHint,          _oemaestro_is_oeinteractionhint,          "Expected OEInteractionHint object.")
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEBio::OEInteractionHintContainer, _oemaestro_is_oeinteractionhintcontainer, "Expected OEInteractionHintContainer object.")

// ---- Grid (OESystem) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OESystem::OEScalarGrid, _oemaestro_is_oescalargrid, "Expected OEScalarGrid-derived object.")
OE_CROSS_RUNTIME_NULLABLE_PTR_TYPEMAPS(OESystem::OEScalarGrid, _oemaestro_is_oescalargrid, "Expected OEScalarGrid or None.")

// OEScalarGrid return-type typemap (wraps C++ grid as native openeye.oegrid object)
%typemap(out) OESystem::OEScalarGrid* {
    $result = _oemaestro_wrap_as_oe_grid($1);
    if (!$result) SWIG_fail;
}

// ---- Docking (OEDocking) ----
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEDocking::OEReceptor, _oemaestro_is_oereceptor, "Expected OEReceptor object.")
```

**Preserve unchanged:** Everything from `// STL typemaps` onward (the STL includes, exception handling, template instantiations, enums, classes, Python extensions) stays exactly as-is.

**Important:** Retain the comment about no `OEMol&` typemap (currently line 171-173) — move it to just after the `OEChem::OEMol` typemap instantiation:

```swig
OE_CROSS_RUNTIME_REF_TYPEMAPS(OEChem::OEMol,        _oemaestro_is_oemol,        "Expected OEMol object.")
// Note: OEMol& typemap is generated by the macro above, but OpenEye's OEMolWrapper*
// cannot be reinterpret_cast to OEMol* across SWIG runtimes. We only expose
// Read(OEMolBase&) which uses the working OEMolBase& typemap.
```

- [ ] **Step 2: Add version macros before the Wrapped API section**

Insert just before the `namespace OEMaestro {` block that declares the enums (around line 265):

```swig
// ============================================================================
// Version macros
// ============================================================================
#define OEMAESTRO_VERSION_MAJOR 0
#define OEMAESTRO_VERSION_MINOR 5
#define OEMAESTRO_VERSION_PATCH 2
```

These will be tracked by the vrzn `c-define` location added in Task 1.

- [ ] **Step 3: Verify vrzn now reads the SWIG file version**

Run: `cd /Users/johnss51/Development/cpp/oemaestro && vrzn get`

Expected: All 7 locations show `0.5.2` and are consistent.

- [ ] **Step 4: Build and test**

Run:
```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --preset default
cmake --build build --target oemaestro_python -j$(sysctl -n hw.ncpu)
```

Expected: SWIG compilation succeeds. No errors from the new typemap macros.

Then run the Python tests:
```bash
cd /Users/johnss51/Development/cpp/oemaestro
pytest tests/python/ -v
```

Expected: All existing tests pass. The macro-based typemaps produce identical runtime behavior for OEMolBase, OEDesignUnit, and OEUnaryAtomPred.

- [ ] **Step 5: Commit**

```bash
git add swig/oemaestro.i
git commit -m "refactor: adopt template macro-based SWIG typemaps for cross-runtime OpenEye types"
```

---

### Task 5: Align __init__.py Symlink Strategy

The template creates compatibility symlinks in the **package directory** (next to `__init__.py`), not in the OpenEye library directory. This avoids write-permission issues with the OpenEye install location.

**Files:**
- Modify: `python/oemaestro/__init__.py`

- [ ] **Step 1: Update _ensure_library_compat() symlink target**

Change the `_ensure_library_compat()` function to create symlinks in the package directory instead of the OE library directory. The key changes:

1. Add `pkg_dir = os.path.dirname(__file__)` after the `oe_lib_dir` check
2. Change the symlink existence check from `os.path.join(oe_lib_dir, expected_name)` to first check if the lib exists in `oe_lib_dir` (so we know it's needed), then check/create the symlink in `pkg_dir`
3. Create symlinks in `pkg_dir` pointing to the actual file in `oe_lib_dir`

Replace `_ensure_library_compat()` with:

```python
def _ensure_library_compat():
    """Create compatibility symlinks when OpenEye library versions differ from build time.

    When oemaestro is built with shared OpenEye libraries, the compiled extension
    records the exact versioned library filenames (e.g., liboechem-4.3.0.1.dylib).
    If the user upgrades openeye-toolkits, these filenames change and the dynamic
    linker fails to load the extension.

    This function detects version mismatches and creates symlinks from the expected
    (build-time) library names to the actual (runtime) library files.
    """
    try:
        from . import _build_info
    except ImportError:
        return False

    if getattr(_build_info, 'OPENEYE_LIBRARY_TYPE', 'STATIC') != 'SHARED':
        return False

    expected_libs = getattr(_build_info, 'OPENEYE_EXPECTED_LIBS', [])
    if not expected_libs:
        return False

    try:
        from openeye import libs
        oe_lib_dir = libs.FindOpenEyeDLLSDirectory()
    except (ImportError, Exception):
        return False

    if not os.path.isdir(oe_lib_dir):
        return False

    pkg_dir = os.path.dirname(__file__)
    created_any = False

    for expected_name in expected_libs:
        if os.path.exists(os.path.join(oe_lib_dir, expected_name)):
            continue

        symlink_path = os.path.join(pkg_dir, expected_name)
        if os.path.islink(symlink_path):
            if os.path.exists(symlink_path):
                continue
            try:
                os.unlink(symlink_path)
            except OSError:
                continue
        elif os.path.exists(symlink_path):
            continue

        match = re.match(r'(lib\w+?)(-[\d.]+)?(\.[\d.]*\w+)$', expected_name)
        if not match:
            continue
        base_name = match.group(1)

        actual_path = None
        for f in os.listdir(oe_lib_dir):
            if f.startswith(base_name + '-') or f.startswith(base_name + '.'):
                actual_path = os.path.join(oe_lib_dir, f)
                break

        if actual_path:
            try:
                os.symlink(actual_path, os.path.join(pkg_dir, expected_name))
                created_any = True
            except OSError:
                pass

    return created_any
```

- [ ] **Step 2: Update _preload_shared_libs() to load from package dir**

The compatibility symlinks are now in the package directory, so update the second preload loop:

Change the block that loads symlinks (around lines 147-156) from:
```python
    expected_libs = getattr(_build_info, 'OPENEYE_EXPECTED_LIBS', [])
    for lib_name in expected_libs:
        lib_path = os.path.join(oe_lib_dir, lib_name)
        if os.path.islink(lib_path):
```
to:
```python
    pkg_dir = os.path.dirname(__file__)
    expected_libs = getattr(_build_info, 'OPENEYE_EXPECTED_LIBS', [])
    for lib_name in expected_libs:
        symlink = os.path.join(pkg_dir, lib_name)
        if os.path.islink(symlink):
            try:
                ctypes.CDLL(symlink, mode=ctypes.RTLD_GLOBAL)
            except OSError:
                pass
```

- [ ] **Step 3: Run tests**

Run: `pytest tests/python/ -v`

Expected: All tests pass (symlink behavior doesn't affect test runs with matching OE versions).

- [ ] **Step 4: Commit**

```bash
git add python/oemaestro/__init__.py
git commit -m "refactor: create compat symlinks in package dir instead of OpenEye lib dir"
```

---

### Task 6: Restructure Test CMake to Match Template Nesting

The template uses `tests/CMakeLists.txt` as a simple delegator to `tests/cpp/CMakeLists.txt` which owns GTest fetching and test executable definition. oemaestro currently puts everything in `tests/CMakeLists.txt`.

**Files:**
- Modify: `tests/CMakeLists.txt`
- Create: `tests/cpp/CMakeLists.txt` (move content from parent)

- [ ] **Step 1: Create tests/cpp/CMakeLists.txt with moved content**

Move the existing `tests/CMakeLists.txt` content into `tests/cpp/CMakeLists.txt`, updating the source file paths (remove `cpp/` prefix since we're now inside `cpp/`), and bump GoogleTest to v1.15.2:

```cmake
include(FetchContent)

FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.15.2
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(googletest)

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
)

target_link_libraries(oemaestro_tests
    PRIVATE
        oemaestro
        GTest::gtest
        maeparser
)

target_compile_definitions(oemaestro_tests PRIVATE
    TEST_DATA_DIR="${CMAKE_CURRENT_SOURCE_DIR}/../data"
)

include(GoogleTest)
gtest_discover_tests(oemaestro_tests)
```

Note: `TEST_DATA_DIR` path changes from `${CMAKE_CURRENT_SOURCE_DIR}/data` to `${CMAKE_CURRENT_SOURCE_DIR}/../data` since we're now one level deeper.

- [ ] **Step 2: Simplify tests/CMakeLists.txt to delegate**

Replace `tests/CMakeLists.txt` with:

```cmake
add_subdirectory(cpp)
```

- [ ] **Step 3: Verify C++ tests still build and pass**

Run:
```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --preset default
cmake --build build -j$(sysctl -n hw.ncpu)
ctest --test-dir build -j$(sysctl -n hw.ncpu) --output-on-failure
```

Expected: All C++ tests build and pass. The `TEST_DATA_DIR` path resolves correctly.

- [ ] **Step 4: Commit**

```bash
git add tests/CMakeLists.txt tests/cpp/CMakeLists.txt
git commit -m "refactor: restructure test CMake to match template nesting (tests/cpp/)"
```

---

### Task 7: Update CI Workflow to Use GitHub Variables

The current workflow hardcodes SDK filenames and the GCS bucket name in `env:`. The template uses `vars.*` (GitHub repository variables) for all configuration, plus a validation step.

**Files:**
- Modify: `.github/workflows/build-wheels.yml`

- [ ] **Step 1: Change env section to use vars**

Replace:
```yaml
env:
  GCS_BUCKET: openeye-sdks
  OPENEYE_VERSION: "2025.2.1"
```
with:
```yaml
env:
  OPENEYE_VERSION: ${{ vars.OPENEYE_VERSION }}
```

- [ ] **Step 2: Add validation step to build-linux job**

Insert after the "Setup Python environment" step and before "Authenticate to Google Cloud":

```yaml
      - name: Validate configuration
        run: |
          errors=0
          if [ -z "${{ vars.OPENEYE_VERSION }}" ]; then
            echo "::error::GitHub variable OPENEYE_VERSION is not set"
            errors=1
          fi
          if [ -z "${{ vars.SDK_BUCKET }}" ]; then
            echo "::error::GitHub variable SDK_BUCKET is not set"
            errors=1
          fi
          SDK_FILENAME="${{ matrix.arch == 'x86_64' && vars.SDK_LINUX_X86_64 || vars.SDK_LINUX_AARCH64 }}"
          if [ -z "$SDK_FILENAME" ]; then
            echo "::error::GitHub variable for SDK filename (SDK_LINUX_X86_64 or SDK_LINUX_AARCH64) is not set"
            errors=1
          fi
          if [ "$errors" -ne 0 ]; then
            echo "::error::Configure required variables in Settings > Variables > Actions"
            exit 1
          fi
```

- [ ] **Step 3: Update SDK download steps to use vars**

In the Linux "Download OpenEye SDK from GCS" step, replace the hardcoded SDK filenames:

Replace:
```yaml
      - name: Download OpenEye SDK from GCS
        run: |
          mkdir -p /opt/openeye
          curl -fsSL \
            -H "Authorization: Bearer ${{ steps.gcp-auth.outputs.access_token }}" \
            "https://storage.googleapis.com/${{ env.GCS_BUCKET }}/${{ matrix.sdk }}" \
```
with:
```yaml
      - name: Download OpenEye SDK from GCS
        env:
          SDK_FILENAME: ${{ matrix.arch == 'x86_64' && vars.SDK_LINUX_X86_64 || vars.SDK_LINUX_AARCH64 }}
        run: |
          mkdir -p /opt/openeye
          curl -fsSL \
            -H "Authorization: Bearer ${{ steps.gcp-auth.outputs.access_token }}" \
            "https://storage.googleapis.com/${{ vars.SDK_BUCKET }}/$SDK_FILENAME" \
```

Also update the license download step:
```yaml
      - name: Download OpenEye license from GCS
        run: |
          curl -fsSL \
            -H "Authorization: Bearer ${{ steps.gcp-auth.outputs.access_token }}" \
            "https://storage.googleapis.com/${{ vars.SDK_BUCKET }}/oe_license.txt" \
```

Remove the `sdk` field from the matrix (it's no longer needed since we use `vars.*`).

- [ ] **Step 4: Update openeye-toolkits install to use vars**

In both Linux and macOS jobs, change:
```yaml
          /opt/venv/bin/pip install openeye-toolkits==${{ env.OPENEYE_VERSION }} \
```
to:
```yaml
          /opt/venv/bin/pip install openeye-toolkits==${{ vars.OPENEYE_VERSION }} \
```

And for macOS:
```yaml
          pip install openeye-toolkits==${{ vars.OPENEYE_VERSION }} \
```

- [ ] **Step 5: Add validation step to build-macos job**

Insert after "Install build dependencies" step:

```yaml
      - name: Validate configuration
        run: |
          errors=0
          if [ -z "${{ vars.OPENEYE_VERSION }}" ]; then
            echo "::error::GitHub variable OPENEYE_VERSION is not set"
            errors=1
          fi
          if [ -z "${{ vars.SDK_BUCKET }}" ]; then
            echo "::error::GitHub variable SDK_BUCKET is not set"
            errors=1
          fi
          if [ -z "${{ vars.SDK_MACOS }}" ]; then
            echo "::error::GitHub variable SDK_MACOS is not set"
            errors=1
          fi
          if [ "$errors" -ne 0 ]; then
            echo "::error::Configure required variables in Settings > Variables > Actions"
            exit 1
          fi
```

- [ ] **Step 6: Update macOS SDK download to use vars**

Replace the hardcoded macOS SDK filename:
```yaml
            "https://storage.googleapis.com/${{ env.GCS_BUCKET }}/OpenEye-toolkits-2025.2.1-macOS-14.8-clang++16-universal.tar.gz" \
```
with:
```yaml
            "https://storage.googleapis.com/${{ vars.SDK_BUCKET }}/${{ vars.SDK_MACOS }}" \
```

And the license download:
```yaml
            "https://storage.googleapis.com/${{ vars.SDK_BUCKET }}/oe_license.txt" \
```

- [ ] **Step 7: Remove linux `boost-devel` and `libzstd-devel` from prerequisites if not needed by maeparser via FetchContent**

Check: maeparser is built from source via FetchContent, and boost/libzstd may be needed by its build. **Keep** `boost-devel` and `libzstd-devel` in the dnf install line since maeparser depends on them. The template doesn't need them because it doesn't use maeparser.

- [ ] **Step 8: Commit**

```bash
git add .github/workflows/build-wheels.yml
git commit -m "ci: use GitHub vars for SDK config, add validation steps"
```

**Post-task:** After pushing, set the following GitHub repository variables in Settings > Variables > Actions:
- `OPENEYE_VERSION`: `2025.2.1`
- `SDK_BUCKET`: `openeye-sdks`
- `SDK_LINUX_X86_64`: `OpenEye-toolkits-2025.2.1-redhat-RHEL8-g++8.5-x64.tar.gz`
- `SDK_LINUX_AARCH64`: `OpenEye-toolkits-2025.2.1-Ubuntu-22.04-g++11.11-aarch64.tar.gz`
- `SDK_MACOS`: `OpenEye-toolkits-2025.2.1-macOS-14.8-clang++16-universal.tar.gz`

---

### Task 8: Minor CMakeLists.txt Alignment

**Files:**
- Modify: `CMakeLists.txt`

- [ ] **Step 1: Align universal2 handling**

The current `CMakeLists.txt` has a slightly different universal2 block than the template (it has an extra `unset(CMAKE_OSX_ARCHITECTURES CACHE)` and a separate deployment target block). The template combines them. Replace lines 18-28:

```cmake
if(APPLE)
    if(OEMAESTRO_UNIVERSAL2)
        set(CMAKE_OSX_ARCHITECTURES "x86_64;arm64" CACHE STRING "Build architectures" FORCE)
    else()
        # Clear any cached universal2 architectures from a previous run
        unset(CMAKE_OSX_ARCHITECTURES CACHE)
    endif()
    if(NOT CMAKE_OSX_DEPLOYMENT_TARGET)
        set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum macOS version")
    endif()
endif()
```

with the template's simpler version:

```cmake
if(APPLE AND OEMAESTRO_UNIVERSAL2)
    set(CMAKE_OSX_ARCHITECTURES "x86_64;arm64" CACHE STRING "Build architectures" FORCE)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "Minimum macOS version" FORCE)
endif()
```

**Note:** This removes the `unset()` for non-universal2 builds and the separate deployment target logic. If you regularly switch between universal2 on/off, the original version is safer — discuss with user whether this simplification is acceptable.

- [ ] **Step 2: Build to verify**

Run:
```bash
cd /Users/johnss51/Development/cpp/oemaestro
cmake --preset default
cmake --build build -j$(sysctl -n hw.ncpu)
```

Expected: Build succeeds.

- [ ] **Step 3: Commit**

```bash
git add CMakeLists.txt
git commit -m "build: align macOS universal2 handling with template pattern"
```

---

## Items Intentionally NOT Changed

These are oemaestro-specific features that the template doesn't have (because it's a minimal template), and should be preserved:

1. **`_preload_bundled_libs()`** in `__init__.py` — oemaestro bundles maeparser via auditwheel, requiring multi-pass preloading
2. **`EXTRA_INSTALL_TARGETS maeparser`** and SONAME symlink in `swig/CMakeLists.txt` — maeparser is a unique dependency
3. **`OEGRID_LIBRARY OEFIZZCHEM_LIBRARY`** in `swig/CMakeLists.txt` EXPECTED_LIB_VARS — oemaestro uses OEGrid
4. **`boost-devel`, `libzstd-devel`** in CI prerequisites — needed for maeparser build
5. **`$ORIGIN/../oemaestro.libs`** RPATH in CI — needed for auditwheel-bundled maeparser
6. **`OEUnaryAtomPred` typedef and typemap** — oemaestro-specific for predicate-based filtering
7. **Custom exception handling** in SWIG — project-specific exceptions (MaestroParseError, MaestroConvertError)
8. **CLI entry point** (`oemaestro.cli:main`) and `rich-click` dependency
9. **All domain-specific classes** (MaestroReader, MolConverter, etc.) in the SWIG interface
10. **`_default_num_threads()`** helper in `__init__.py`
