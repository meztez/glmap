---
okf_version: "0.3"
title: "glmap — GPU-Accelerated WebGL2 Mapping for R"
description: "Canonical OKF v0.3 knowledge map, architecture overview, hard invariants, and onboarding guide for meztez/glmap."
---

# glmap — GPU-Accelerated WebGL2 Mapping for R

**`glmap`** (`meztez/glmap`, MIT, `v1.0.3`) is a high-performance WebGL2 + MapLibre GL JS interactive mapping package for R (`sf`, `terra`, `wk`, `nanoarrow`, `DuckDB`, `Shiny`, `Quarto`) engineered as a GPU-accelerated, drop-in replacement for `leaflet` and `leaflet.extras`.

Instead of serializing geometries to GeoJSON text or encoding rasters as static PNGs, `glmap` packs geometries and `Float32` raster bands in native C++17 (`cpp11`), triangulates polygon rings with holes in C++ (`GLMap/earstrip` + `mapbox/earcut.hpp`), and streams 48-byte-aligned `GLMP` / `GLMR` binary buffers directly into WebGL2 Vertex Buffer Objects (VBOs) and `RGBA32F` textures rendered in lockstep with MapLibre GL JS `4.7.1`.

## Architecture at a Glance

```text
R spatial inputs (sf, sfc, terra::SpatRaster, wk, nanoarrow, DuckDB, data.frame)
   │
   ▼  C++17 (src/glmap_cpp.cpp via cpp11, GLMap/earstrip zero-copy SEXP ring adapter)
GLMP (vector) & GLMR (Float32 raster) 48-byte binary packets
   │
   ├── <= ~500k features / static HTML / Quarto / webR: inline_raw / inline_gzip (zlib -> DecompressionStream)
   ├── 500k–10M features (interactive / Shiny): httpuv 127.0.0.1 Range + C++ spatial grid index (/viewport/<id>)
   └── 10M–100M+ rows: DuckDB SQL bbox & LOD pushdown (add_duckdb() -> /viewport/<id>)
   │
   ▼  WebGL2 + MapLibre GL JS v4.7.1 (inst/js-src/glmap.js -> minified inst/htmlwidgets/glmap.js)
GPU shaders: SDF points, icon texture atlas/cluster/LOD, 3D extruded polygons,
             additive Gaussian heatmaps, 4-channel RGBA LUT Float32 rasters + hillshading
   │
   └── Shiny incremental updates: glmap_proxy() (0 ms uniform & layer diffs, debounced _groups)
```

## Package & API Surface

- **Public API (`NAMESPACE`):** 166 exported symbols (103 native snake_case `glmap` functions + 63 drop-in `leaflet` / `leaflet.extras` camelCase compatibility aliases in `R/zzz_leaflet_compat.R`), plus 2 S3 methods (`[.gl_icon_list`, `[.gl_awesome_icon_list`).
- **Lean Runtime Dependencies (`DESCRIPTION`):** `Imports` contains only `base64enc`, `cli`, `grDevices`, `htmlwidgets`, `httpuv`, `jsonlite`, `rlang`, `stats`, `utils`, `viridisLite` (`LinkingTo: cpp11`, `SystemRequirements: C++17`). Heavy spatial/DB/browser stacks (`sf`, `terra`, `wk`, `nanoarrow`, `duckdb`, `DBI`, `shiny`, `crosstalk`, `V8`, `chromote`) stay optional in `Suggests`.
- **Bundled Third-Party Components (`inst/COPYRIGHTS`):** `GLMap/earstrip` (`src/earstrip.h`, ISC), `mapbox/earcut.hpp` (`src/earcut.h`, ISC), and `MapLibre GL JS v4.7.1` (`inst/htmlwidgets/lib/maplibre-gl/`, BSD-3-Clause).
- **Live Documentation:** pkgdown site at `https://meztez.github.io/glmap/` and OKF Knowledge Base viewer at `https://meztez.github.io/glmap/blueprint/` (served from `main:/docs` and rebuilt by `.github/workflows/pkgdown.yaml`).

## Knowledge Map

| Document | Purpose |
| --- | --- |
| [decisions.md](decisions.md) | Numbered architectural decisions (`D-01`–`D-10`): binary `GLMP`/`GLMR`, C++17 `earstrip`, MapLibre `4.7.1` pin, DuckDB, Shiny proxy, and asset minification |
| [playbook.md](playbook.md) | Prerequisites, C++17/`cpp11` build & sync, JS/CSS Terser minification, `R CMD check` / CRAN release workflow, and Pages deployment |

- Agent & contributor instructions (including Golden Rules & `leaflet` $\rightarrow$ `glmap` migration table): [AGENTS.md](../AGENTS.md)

## Starter Prompt

```text
You are working on `glmap` (`meztez/glmap` — GPU-Accelerated WebGL2 Mapping for R, C++17 + MapLibre GL JS 4.7.1).
Before proposing or making changes:
1. Read in order: `AGENTS.md`, `okf/index.md`, `okf/decisions.md`, `okf/playbook.md`.
2. Respect all Hard Invariants and accepted `D-XX` decisions:
   - Never upgrade MapLibre GL JS past v4.7.1 without verifying 3D `customLayerMatrix()` and UMD bundle compatibility (`D-03`).
   - Edit JS/CSS only in `inst/js-src/` and run `Rscript tools/minify_assets.R` (`D-10`).
   - Keep `src/cpp11.cpp` and `R/cpp11.R` synchronized when modifying `[[cpp11::register]]` C++ functions (`D-02`).
   - Keep `NAMESPACE` / `man/*.Rd` roxygen-generated and `Suggests` guarded via `requireNamespace()` (`D-05`).
   - Use direct `~column` aesthetic mapping and `glmap_proxy()` for Shiny incremental updates (`D-04`, `D-09`).
3. Verify changes with `R CMD INSTALL --no-multiarch .`, `Rscript -e "testthat::test_local('.')"`, `R CMD build . && R CMD check --no-manual *.tar.gz`, and `python3 scripts/check-okf.py`.

Task: <describe your task here>
```
