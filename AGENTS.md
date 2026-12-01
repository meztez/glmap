# `glmap` — AI Agent & Developer Instructions (`AGENTS.md`)

This document provides deterministic rules for AI coding agents (GitHub Copilot, Claude Code, Cursor, etc.) and human developers when writing new geospatial visualizations, migrating `leaflet` / `mapview` code to `glmap`, or extending the `glmap` package itself.

---

## Knowledge Routing

Read [okf/index.md](okf/index.md) first, then follow the relevant document below:

<!-- blueprint:routing:start -->
| Need | Canonical Document |
| --- | --- |
| Knowledge map & starter prompt | [okf/index.md](okf/index.md) |
| Decisions (`D-XX`) & sign-offs | [okf/decisions.md](okf/decisions.md) |
| Setup, run, test & access handoff | [okf/playbook.md](okf/playbook.md) |
<!-- blueprint:routing:end -->

- OKF curation & wave-boundary protocol: [.agents/skills/okf-curator/SKILL.md](.agents/skills/okf-curator/SKILL.md)
- Local workstation paths & sibling repos: optional gitignored `.agents.local.md` (never commit personal home paths)

---

## Hard Invariants

- **In-place truth:** Update living docs under `okf/` in place when contracts or architecture change; use wave-boundary curation during parallel agent worktree runs.
- **Zero stray markdown:** Keep active docs inside `okf/` and historical snapshots under `archive/` (or `okf/history/`).
- **Zero secrets or personal paths:** Never commit `.env` files, tile-provider API keys, private keys, or workstation home paths.
- **Single agent source of truth:** Keep `CLAUDE.md` (`@AGENTS.md`) and `.github/copilot-instructions.md` as thin pointers to this file.
- **MapLibre GL JS pinned at `4.7.1`:** Never blindly upgrade bundled `inst/htmlwidgets/lib/maplibre-gl/` to v5+ or v6+; v5 removes `transform.customLayerMatrix()` required for 3D pitched/tilted WebGL2 alignment and v6+ drops the UMD bundle (see `D-03` in [okf/decisions.md](okf/decisions.md)).
- **Edit canonical JS/CSS sources, never minified bundles:** Make frontend changes in `inst/js-src/glmap.js` and `inst/js-src/glmap.css`, then regenerate `inst/htmlwidgets/glmap.js` and `inst/htmlwidgets/lib/glmap-gl/glmap.css` via `Rscript tools/minify_assets.R` (see `D-10`).
- **Keep `cpp11` bindings synchronized:** When changing `[[cpp11::register]]` signatures in `src/glmap_cpp.cpp`, keep `src/cpp11.cpp` and `R/cpp11.R` in exact lockstep (required on Windows environments without `decor`).

## Stack Guardrails

<!-- blueprint:traits:start -->
- **R Package / CRAN Hygiene (`r-pkg`):** Never hand-edit generated `NAMESPACE` or `man/*.Rd` files — update roxygen2 tags and regenerate with `roxygen2::roxygenise()`. Keep Blueprint and OKF paths listed in `.Rbuildignore` so `R CMD check --as-cran` stays clean, and keep `NAMESPACE` export counts documented in `okf/` synchronized with actual exports.
<!-- blueprint:traits:end -->

---

## 1. Golden Rules When Generating R Mapping Code with `glmap`

1. **Use `glmap()` as the primary entry point** (drop-in `leaflet()` camelCase compatibility aliases are also exported in `R/zzz_leaflet_compat.R` for zero-rewrite migration).
2. **Never construct manual palette functions (`leaflet::colorNumeric`, `colorFactor`, `colorBin`)**:
   - In `glmap`, pass the column formula (`~col_name`) or column name string (`"col_name"`) directly to `color =` or `fill_color =`, along with `palette = "viridis"` (or `"plasma"`, `"magma"`, `"turbo"`, `"terrain"`, `"rdylbu"`, `"Spectral"`).
   - `glmap` automatically computes a 256-entry RGB/RGBA lookup table in R/C++ and attaches a matching continuous or categorical legend automatically.
3. **Never convert `sf` to GeoJSON or `terra::SpatRaster` to PNG before calling `glmap`**:
   - Pass `sf`, `sfc`, `wk::xy`, `wk::wkb`, `nanoarrow_array`, `terra::SpatRaster`, `terra::SpatVector`, `stars`, or `data.frame` objects **directly** to `glmap()`, `add_sf()`, `add_points()`, `add_lines()`, `add_polygons()`, or `add_raster()`.
   - C++17 functions (`cpp_pack_points_xy`, `cpp_pack_sfc_binary`, `cpp_pack_raster_float32`) extract coordinates and triangulate polygons (including interior holes via `GLMap/earstrip` and `mapbox/earcut.hpp`) directly from R memory pointers.
4. **Choose the right transport mode for dataset scale**:
   - **Up to ~500k features / standalone HTML / Quarto / RMarkdown**: Keep the default `transport = "auto"` (uses `zlib`-compressed binary inline buffers decoded via browser `DecompressionStream`).
   - **500k to 10M+ features in interactive R / Shiny sessions**: Use `transport = "server"` or `add_points(..., dynamic_viewport = TRUE)` so the C++17 spatial index (`gl_spatial_index()`) streams only the visible bounding box over `httpuv` (`127.0.0.1`).
   - **10M to 100M+ rows in DuckDB or `.parquet` files**: Use `add_duckdb(con, source = "file.parquet", lon = "lon", lat = "lat", color = ~val, where = "...")` to push bounding-box and SQL `WHERE` filters directly into DuckDB's vectorized engine without loading the full table into R memory.
5. **In Shiny apps, always use `glmap_proxy()` for incremental updates**:
   - Never re-run `renderGlmap()` just to change a raster palette, toggle hillshading, hide a layer, or move the camera.
   - Use `glmap_proxy("map_id") |> set_raster_style("layer_id", palette = ..., hillshade = ...)` for 0 ms GPU uniform updates.

---

## 2. Deterministic `leaflet` $\rightarrow$ `glmap` Refactoring Rules for Agents

When asked to migrate an R script or Shiny app from `leaflet` to `glmap`, apply these exact transformations:

| `leaflet` Pattern | Replace With (`glmap`) | Notes |
| :--- | :--- | :--- |
| `library(leaflet)` | `library(glmap)` | Drop `leafgl` / `leafem` imports as well |
| `leaflet(data)` | `glmap(data, basemap = "dark")` | Or `basemap = "positron"` for light mode |
| `|> addTiles()` | `|> set_basemap("osm")` | Or pass `basemap = "osm"` to `glmap()` |
| `|> addProviderTiles(providers$CartoDB.Positron)` | `|> set_basemap("positron")` | Supported: `"dark"`, `"positron"`, `"voyager"`, `"osm"`, `"satellite"`, `"none"` |
| `|> addCircleMarkers(lng = ~x, lat = ~y, radius = 5, color = ~pal(z), fillOpacity = 0.8)` | `|> add_points(lon = ~x, lat = ~y, radius = 5, color = ~z, palette = "viridis", opacity = 0.8)` | Delete `pal <- colorNumeric(...)` |
| `|> addMarkers(lng = ~x, lat = ~y, popup = ~lbl)` | `|> add_points(lon = ~x, lat = ~y, popup = ~lbl)` | Rendered on WebGL2 GPU |
| `|> addLabelOnlyMarkers(lng = ~x, lat = ~y, label = ~lbl)` | `|> add_labels(lon = ~x, lat = ~y, text = ~lbl)` | Crisp halo-outlined labels |
| `|> addPolylines(data = lines_sf, color = "blue", weight = 2)` | `|> add_lines(data = lines_sf, color = "blue", width = 2)` | Note `weight` $\rightarrow$ `width` |
| `|> addPolygons(data = poly_sf, fillColor = ~pal(v), fillOpacity = 0.7, color = "white", weight = 1)` | `|> add_polygons(data = poly_sf, fill_color = ~v, palette = "viridis", fill_opacity = 0.7, line_color = "white", line_width = 1)` | C++17 `GLMap/earstrip` triangulates automatically |
| `|> addRasterImage(r, colors = pal, opacity = 0.8)` | `|> add_raster(r, palette = "terrain", opacity = 0.8, hillshade = TRUE)` | Uploads raw `Float32` texture to GPU |
| `|> addLegend(...)` | *(Remove unless custom legend needed)* | Legends are auto-generated when `color` / `fill_color` is mapped; use `add_legend()` only for custom overrides |
| `|> addLayersControl(...)` | *(Remove)* | Interactive GPU Layer Switcher is enabled by default |
| `|> setView(lng, lat, zoom)` | `|> set_view(lng, lat, zoom)` | Snake_case |
| `|> fitBounds(lng1, lat1, lng2, lat2)` | `|> fit_bounds(c(lng1, lat1, lng2, lat2))` | Also accepts `sf` or `SpatRaster` directly |
| `leafletOutput("map", height = 600)` | `glmapOutput("map", height = "600px")` | Shiny UI |
| `renderLeaflet({ ... })` | `renderGlmap({ ... })` | Shiny Server |
| `leafletProxy("map") |> clearShapes()` | `glmap_proxy("map") |> clear_layers()` | Or `clear_layer("id")` |
| `leafletProxy("map") |> hideGroup("g")` | `glmap_proxy("map") |> set_layer_visibility("g", FALSE)` | Instant GPU toggle |

---

## 3. Repository Architecture (For Agents Modifying `glmap` Internals)

- **`src/glmap_cpp.cpp`, `src/cpp11.cpp`, `src/earstrip.h`, `src/earcut.h`**:
  - C++17 backend using `cpp11` (`CXX_STD = CXX17` in `src/Makevars` / `src/Makevars.win`).
  - Binary packet formats:
    - `GLMP` (48-byte packed header + `Float32` coords + `Uint32` vertex feature IDs + `Uint32` ring starts + `Uint32` triangulated indices + `Uint8` RGBA + optional `Float32` radius & elevation).
    - `GLMR` (48-byte packed header + `Float32` raster band values).
  - Uses zero-copy `SfRingView` over R `SEXP` ring matrices with `GLMap/earstrip` (`#define EARSTRIP_SMALL_CONSTRAINED`, isolating CDT Steiner `extraPoints()` in `ring_starts` so strokes never draw chord artifacts).
  - Note: On Windows without `decor` installed, keep `src/cpp11.cpp` and `R/cpp11.R` synchronized manually when adding new `[[cpp11::register]]` functions, and compile via `R CMD INSTALL --no-multiarch .`.
- **`R/transport.R` & `R/duckdb.R`**:
  - `gl_pack_sf_binary()` (supports `sf`, `sfc`, `wk_xy`, `wk_wkb`, `wk_wkt`, `nanoarrow_array`, `data.frame`), `gl_pack_raster_binary()` (supports `terra::SpatRaster` and `matrix`), `gl_spatial_index()`, `httpuv` daemon server (`gl_serve_start()`, `gl_serve_stop()`), and out-of-core DuckDB/Parquet SQL viewport pushdown (`add_duckdb()`, `gl_duckdb_index()`).
- **`R/map.R`, `R/scales.R`, `R/controls.R`, `R/providers.R`, `R/zzz_leaflet_compat.R`**:
  - Pipeable native API (`glmap()`, `add_sf()`, `add_points()`, `add_markers()`, `add_lines()`, `add_polygons()`, `add_raster()`, `add_hexbin()`, `add_heatmap()`, `add_pmtiles()`, `add_mvt()`), 9-zone control dock (`add_layers_control()`, `add_measure()`, `add_draw_toolbar()`, `add_minimap()`, `add_search_osm()`), provider catalog (`gl_providers`), and drop-in camelCase `leaflet` / `leaflet.extras` compatibility exports.
- **`R/plugins.R` & `R/shiny.R`**:
  - Extension registry (`register_plugin()`, `use_plugin()`, `add_webgl_shader_layer()`, `add_deck_layer()`) and Shiny proxy (`glmap_proxy()`, `glmapOutput()`, `renderGlmap()`).
- **`inst/js-src/glmap.js`, `inst/js-src/glmap.css`, `inst/htmlwidgets/glmap.js`, `tools/minify_assets.R`**:
  - Zero-dependency WebGL2 + MapLibre GL JS `4.7.1` engine, `GLMP`/`GLMR` binary parser, `DecompressionStream("deflate"|"gzip")` decoder, custom GLSL shaders (SDF instanced points, sprite texture atlas icons, 3D extruded polygon prisms with depth pre-pass, additive Gaussian heatmap, multi-band `Float32` raster 4-channel `RGBA` LUT + Mercator latitude unprojection + surface-normal hillshader), 4x4 perspective matrix projection, and interactive controls. Edit `inst/js-src/` and minify via `Rscript tools/minify_assets.R`.

---

## Validation

```bash
# Regenerate man/*.Rd, install locally, minify JS/CSS if edited, and run testthat suite
Rscript tools/minify_assets.R
Rscript -e "roxygen2::roxygenise('.', roclets = 'rd')"
R CMD INSTALL --no-multiarch .
Rscript -e "testthat::test_local('.')"
```

<!-- blueprint:validation:start -->
```bash
python3 scripts/check-okf.py
Rscript -e "devtools::test()"
R CMD build . && R CMD check --no-manual *.tar.gz && rm -rf *.tar.gz *.Rcheck
```
<!-- blueprint:validation:end -->
