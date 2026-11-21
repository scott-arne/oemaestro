# Add `_preload_bundled_libs()` to openeye-swig Template

## Summary

The openeye-swig cookiecutter template's `__init__.py` is missing a function to preload libraries bundled by `auditwheel` on Linux. Any project that adds a non-OpenEye C++ dependency (via FetchContent, system package, etc.) will fail to import on Linux when installed from a wheel, because the bundled `.libs/` directory isn't on the linker search path.

This was discovered while aligning oemaestro to the template. oemaestro has `maeparser` as a FetchContent dependency, and `auditwheel repair` bundles it (along with its transitive deps like boost/ICU) into `oemaestro.libs/`. Without explicit preloading, `import oemaestro` fails with `OSError: cannot load library`.

## Problem

When `auditwheel repair` processes a wheel, it:

1. Copies non-excluded shared libraries into a `<package>.libs/` (or `.<package>.libs/`) directory
2. Rewrites `DT_NEEDED` entries in the extension `.so` to point to the hashed copies
3. Sets `RUNPATH` to `$ORIGIN/../<package>.libs`

This works for simple cases, but fails when bundled libraries have **inter-dependencies**. For example, maeparser depends on boost, which pulls in ICU libraries with a dependency chain:

```
libicui18n.so → libicuuc.so → libicudata.so
```

A single-pass `ctypes.CDLL` load in alphabetical order may try to load `libicui18n` before `libicudata`, causing an `OSError`. The solution is a multi-pass retry loop.

## Proposed Change

Add `_preload_bundled_libs()` to the template's `python/{{cookiecutter.project_slug}}/__init__.py`, called between `_preload_shared_libs()` and `_check_openeye_version()`:

```python
def _preload_bundled_libs():
    """Preload libraries bundled by auditwheel from the .libs directory.

    auditwheel repair bundles non-manylinux dependencies (e.g. libraries
    from FetchContent or system packages) into a ``<package>.libs/``
    directory next to the package. The bundled copies have hashed filenames
    and must be loaded before the C extension to satisfy its DT_NEEDED
    entries.

    Libraries may have inter-dependencies, so we do multiple passes
    until no new libraries can be loaded.
    """
    import sys
    if sys.platform != 'linux':
        return

    import ctypes
    pkg_name = __name__
    pkg_dir = os.path.dirname(os.path.abspath(__file__))
    site_dir = os.path.dirname(pkg_dir)
    for libs_name in (f'{pkg_name}.libs', f'.{pkg_name}.libs'):
        libs_dir = os.path.join(site_dir, libs_name)
        if not os.path.isdir(libs_dir):
            continue
        remaining = [
            os.path.join(libs_dir, f)
            for f in sorted(os.listdir(libs_dir))
            if '.so' in f
        ]
        # Multi-pass: keep retrying until no progress (handles dep ordering)
        while remaining:
            failed = []
            for lib_path in remaining:
                try:
                    ctypes.CDLL(lib_path, mode=ctypes.RTLD_GLOBAL)
                except OSError:
                    failed.append(lib_path)
            if len(failed) == len(remaining):
                break  # No progress, stop
            remaining = failed
```

Then update the initialization sequence:

```python
_ensure_library_compat()
_preload_shared_libs()
_preload_bundled_libs()   # <-- new
_check_openeye_version()
```

## Why This Belongs in the Template

1. **Not project-specific.** Any project that adds a non-OpenEye C++ dependency triggers this. The template's `[tool.oe-build].expected-missing-libs` already anticipates that OpenEye libs are excluded from auditwheel — the corollary is that everything else *is* bundled.

2. **Zero cost when not needed.** If no `.libs/` directory exists (i.e., the project has no extra C++ deps), the function returns immediately on the `os.path.isdir` check.

3. **The multi-pass pattern is non-obvious.** A naive single-pass load fails silently or with a confusing `OSError`. The retry-until-no-progress pattern handles arbitrary dependency ordering without needing to know the dependency graph. This is the kind of thing that takes hours to debug and you don't want every downstream project to rediscover.

4. **The CI workflow already handles the other side.** The template's `build-wheels.yml` adds `$ORIGIN/../<package>.libs` to RPATH via `patchelf`, which is the build-time half of the solution. `_preload_bundled_libs()` is the runtime half that ensures the libraries are actually loaded before the extension imports.

## Testing

The template's test suite should add a validation in `test_content.py` that `_preload_bundled_libs` is defined in the generated `__init__.py`. The integration test (`test_integration.py`) implicitly covers this since `import <package>` would fail on Linux if the function were missing and the project had bundled deps.
