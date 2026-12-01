---
title: "Playbook"
status: active
---

# Playbook — glmap — GPU-Accelerated WebGL2 Mapping for R

Operational commands, C++17 / `cpp11` sync rules, frontend JS/CSS minification, CRAN release checks, and GitHub Pages deployment for `meztez/glmap`.

## Prerequisites

- **R `>= 4.1.0`** (uses native pipe `|>` across examples, vignettes, and docs).
- **C++17 toolchain:** GCC (e.g. GCC 14+ on Linux / Rtools on Windows) or Clang (macOS) supporting `CXX_STD = CXX17` (`src/Makevars`, `src/Makevars.win`).
- **Core R build packages:** `cpp11` (`LinkingTo`), `roxygen2` (configured for `8.1.0`, markdown enabled), `testthat (>= 3.0.0)`, `devtools` / `rcmdcheck`, and `pkgdown` (for docs builds).
- **Optional R `Suggests` for full tests & asset pipeline:** `sf`, `terra`, `wk`, `nanoarrow`, `DBI`, `duckdb`, `shiny`, `crosstalk`, `htmltools`, `knitr`, `rmarkdown`, `V8` (for `tools/minify_assets.R`), and `chromote` (for headless Chromium `gl_save_png()` tests).
- **Python `3.11+`:** Required for zero-dependency OKF v0.3 checks (`scripts/check-okf.py`).
- **`uv` (optional, for local OKF viewer builds):** Runs `uvx --from git+https://github.com/Boostao/blueprint blueprint viewer . --output docs/blueprint`.

## Setup, Build, Install & Test

```bash
# 1. Install glmap locally (compiles C++17 src/glmap_cpp.cpp & src/cpp11.cpp)
R CMD INSTALL --no-multiarch .

# 2. Run unit tests (tests/testthat/test-glmap.R)
Rscript -e "testthat::test_local('.')"

# 3. Regenerate man/*.Rd documentation from roxygen2 tags
#    (use full roxygen2::roxygenise() when adding/removing @export tags so NAMESPACE updates)
Rscript -e "roxygen2::roxygenise('.', roclets = 'rd')"

# 4. Run full tarball CRAN-style check (matches .github/workflows/R-CMD-check.yaml)
R CMD build --no-manual --compact-vignettes=gs+qpdf . \
  && R CMD check --no-manual *.tar.gz \
  && rm -rf *.tar.gz *.Rcheck

# 5. Run OKF v0.3 hygiene & NAMESPACE parity gate
python3 scripts/check-okf.py
```

### Checking `NAMESPACE` Parity

`scripts/okf_checks.d/r_namespace_parity.py` verifies automatically that any export count stated in active `okf/` docs matches `NAMESPACE` (currently **166 exported symbols**) and that any `glmap_*()` function referenced in `okf/` is actually exported (e.g. `glmap_proxy()`). Whenever exports change, regenerate `NAMESPACE` via `roxygen2::roxygenise()`, update `_pkgdown.yml` reference sections, and update the count in [index.md](index.md).

## C++17 & `cpp11` Registration Sync

`src/glmap_cpp.cpp` exposes 6 `[[cpp11::register]]` functions (`cpp_pack_points_xy`, `cpp_pack_sfc_binary`, `cpp_pack_raster_float32`, `cpp_build_spatial_index`, `cpp_query_spatial_index`, `cpp_hexbin_aggregate`).

1. If `decor` is installed, run `Rscript -e "cpp11::cpp_register()"` after adding or modifying any `[[cpp11::register]]` function signature.
2. **On Windows without `decor` installed:** Manually synchronize **both** `src/cpp11.cpp` (wrapper `extern "C" SEXP _glmap_<fn>(...)` + `CallEntries[]` arg count) **and** `R/cpp11.R` (`.Call(\`_glmap_<fn>\`, ...)`) before running `R CMD INSTALL --no-multiarch .`.
3. **Binary header lockstep:** Never alter field sizes or offsets in `GlmpHeader` / `GlmrHeader` (48 bytes packed, `#pragma pack(push, 1)`) without updating `read_glmp_header()` in `R/transport.R` and the binary parser in `inst/js-src/glmap.js`.
4. **CDT Steiner point isolation:** Keep `earstrip::Triangulator` `extraPoints()` isolated via `ring_starts` so polygon outline stroke rendering never draws interior chords.

## JavaScript & CSS Widget Workflow

1. **Always edit canonical sources:**
   - `inst/js-src/glmap.js`
   - `inst/js-src/glmap.css`
2. **Never hand-edit minified targets:** `inst/htmlwidgets/glmap.js` and `inst/htmlwidgets/lib/glmap-gl/glmap.css` are generated artifacts.
3. **Minify & sync pkgdown article bindings:**
   ```bash
   Rscript tools/minify_assets.R
   ```
   Requires R package `V8` and downloads/caches `terser@5.39.0` in `tempdir()`. Reserves global identifiers `GLMapInstance`, `HTMLWidgets`, `Shiny`, and `maplibregl`.
4. **Cache-busting on releases:** When JS or CSS behavior changes for a release, bump `version:` under `glmap-gl` in `inst/htmlwidgets/glmap.yaml` to match `DESCRIPTION` `Version`.
5. **MapLibre GL JS pin (`4.7.1`):** Do **not** blindly bump `maplibre-gl` in `inst/htmlwidgets/glmap.yaml` / `inst/htmlwidgets/lib/maplibre-gl/`. Scheduled auto-updates are disabled (`D-03`); evaluate new versions only via manual `workflow_dispatch` on `.github/workflows/update-maplibre.yaml` (which runs `tools/update_maplibre.R`, `rcmdcheck`, and a headless Chromium WebGL2 smoke test).

## CRAN & Release Checklist

1. Ensure all `R/*.R` files contain ASCII-only strings and comments (avoid CRAN non-ASCII warnings).
2. Confirm every optional `Suggests` package (`sf`, `terra`, `wk`, `nanoarrow`, `duckdb`, `DBI`, `shiny`, `crosstalk`, `V8`, `chromote`) is guarded with `requireNamespace(..., quietly = TRUE)` in runtime code, examples, and tests.
3. Verify `.Rbuildignore` excludes all non-package files (`^AGENTS\.md$`, `^CLAUDE\.md$`, `^okf/`, `^\.agents/`, `^okf\.toml$`, `^scripts/`, `^\.blueprint-harvest/`, `^site/`, `^\.gitattributes$`, `^\.github/`, `^docs$`, `^pkgdown$`, `^tools$`, `^_pkgdown\.yml$`).
4. Verify third-party copyright attributions in `DESCRIPTION` (`Authors@R` `role = "cph"`) match `inst/COPYRIGHTS` (`GLMap/earstrip`, `mapbox/earcut.hpp`, `MapLibre GL JS v4.7.1`).
5. Bump `Version` in `DESCRIPTION` and `glmap-gl` version in `inst/htmlwidgets/glmap.yaml`, update `NEWS.md` and `cran-comments.md`, ensure every exported topic is listed in `_pkgdown.yml`, and verify `.github/workflows/R-CMD-check.yaml` passes across macOS, Windows, and Ubuntu (`devel`, `release`, `oldrel-1`) with **0 errors | 0 warnings | 0 notes**.

## Documentation Site & GitHub Pages (`{root}/blueprint/`)

- **Live URLs:**
  - Package website (`pkgdown`): `https://meztez.github.io/glmap/`
  - Interactive OKF v0.3 Knowledge Base Viewer: `https://meztez.github.io/glmap/blueprint/`
- **How GitHub Pages deploys:**
  - Repository Pages is configured in legacy mode serving from `main:/docs`, while `.github/workflows/pkgdown.yaml` also builds `docs/` (pkgdown site + `docs/blueprint/index.html`) and publishes to `gh-pages`.
  - After `pkgdown::build_site_github_pages()`, `.github/workflows/pkgdown.yaml` builds `docs/blueprint/index.html` via:
    ```bash
    uvx --from git+https://github.com/Boostao/blueprint blueprint viewer . --output docs/blueprint
    ```
  - When updating `okf/` docs directly on `main`, rebuild `docs/blueprint/index.html` locally with the same command and commit it alongside `okf/` changes so `https://meztez.github.io/glmap/blueprint/` updates immediately on merge.
  - `docs` is listed in `okf.toml` `prune_dirs` and auto-pruned by `_pkgdown.yml`, so generated HTML/Markdown in `docs/` never triggers OKF stray-markdown errors.

## Access, Optional Provider Keys & External Services

Default basemaps (`"dark"`, `"positron"`, `"voyager"`, `"osm"`, `"satellite"`, `"none"`) and OpenFreeMap / CARTO / OSM / Esri / USGS providers require **no API key**. Optional commercial vector/raster providers read keys at runtime via `gl_set_api_key()` or environment variables (never commit keys to the repository):

| Resource | Owner / System | Access / Retrieval Method | Notes |
| --- | --- | --- | --- |
| Optional tile provider API keys | User runtime environment | `gl_set_api_key()` or env vars: `CARTO_API_KEY`, `MAPTILER_API_KEY`, `STADIA_API_KEY`, `THUNDERFOREST_API_KEY`, `JAWG_API_KEY`, `MAPBOX_ACCESS_TOKEN` | Never commit keys; default basemaps require none |
| GitHub repository, Pages & Actions | `meztez/glmap` maintainer | GitHub repo admin (`GITHUB_TOKEN` used by `R-CMD-check.yaml`, `pkgdown.yaml`, `okf-hygiene.yml`, `update-maplibre.yaml`) | No extra repository secrets required for CI |
| Synthetic benchmark datasets | In-package generator | `gl_benchmark_data(n_points = ..., n_polygons = ...)` | Zero external fixture downloads needed for tests |
| CRAN submission metadata | Maintainer | `cran-comments.md` + `R CMD build --compact-vignettes=gs+qpdf` | Exclude Blueprint/OKF paths via `.Rbuildignore` |

## Repository Conventions

- Follow [AGENTS.md](../AGENTS.md) for hard invariants, Golden Rules, and `leaflet` $\rightarrow$ `glmap` refactoring rules.
- Record durable architecture, wire-format, dependency-pin, or API contract changes in [decisions.md](decisions.md) using the next sequential `D-XX` ID.
- Keep `scripts/check-okf.py` and `scripts/okf_checks.d/r_namespace_parity.py` unmodified (upgrade via `blueprint upgrade .`).
