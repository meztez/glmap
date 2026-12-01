---
title: "Decisions"
status: active
---

# Decisions — glmap — GPU-Accelerated WebGL2 Mapping for R

Durable architectural choices and contract boundaries extracted from the `glmap` codebase and git history. Every entry uses a unique sequential `### D-XX:` identifier. Never reuse or silently delete an accepted ID — mark superseded entries `Superseded by D-YY` and append a new `### D-YY:` record.

Allowed status values: `Proposed`, `Needs Client Sign-Off`, `Accepted`, `Deferred`, `Superseded by D-YY`.

### D-01: Zero-JSON Binary Transport (`GLMP` & `GLMR` 48-Byte Headers)

- **Status:** Accepted
- **Date:** 2026-10-15
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** Standard R `htmlwidgets` packages (such as `leaflet`) serialize `sf` objects into GeoJSON strings via `jsonlite` and re-encode rasters to PNGs, causing multi-second serialization, >100 MB HTML files, and browser crashes past ~50k features.
- **Decision:** Bypass GeoJSON entirely by emitting packed 48-byte-header binary formats directly from C++17 (`#pragma pack(push, 1)` in `src/glmap_cpp.cpp`):
  - **`GLMP`** (vector): 48-byte header (`magic`, `version`, `geom_type`, counts, `has_radius`, `has_elevation`, `bbox[4]`) followed by `Float32` coords, `Uint32` vertex feature IDs, `Uint32` ring starts, `Uint32` triangle indices, `Uint8` RGBA, and optional `Float32` radius/elevation arrays.
  - **`GLMR`** (raster): 48-byte header (`magic`, `version`, `n_bands`, `width`, `height`, `bbox[4]`, `vmin`, `vmax`, `nodata`, `reserved`) followed by raw `Float32` raster band values.
  - Buffers > 64 KB are compressed in R with `memCompress(type = "gzip")` (RFC 1950 `zlib` stream, `mode = "inline_gzip"`) and decoded natively in browsers via `DecompressionStream("deflate"|"gzip")`, while `Emscripten` (webR) forces inline transport.
- **Consequences:** Any change to the 48-byte `GlmpHeader` / `GlmrHeader` struct layout in `src/glmap_cpp.cpp` MUST be mirrored simultaneously in `R/transport.R` (`read_glmp_header()`) and `inst/js-src/glmap.js` binary parsers.

### D-02: Native C++17 (`cpp11`) Backend & Zero-Copy `GLMap/earstrip` Polygon Triangulation

- **Status:** Accepted
- **Date:** 2026-10-26
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** Browser-side JavaScript triangulation blocks the UI thread on thousands of complex polygons with interior holes, and copying R numeric matrices into intermediate `std::vector<std::array<double, 2>>` structures wastes memory and CPU time.
- **Decision:** Compile native code with C++17 (`CXX_STD = CXX17`, `LinkingTo: cpp11`) and triangulate polygons in `src/glmap_cpp.cpp` using `GLMap/earstrip` (`src/earstrip.h` with `#define EARSTRIP_SMALL_CONSTRAINED`) backed by a zero-copy `SfRingView` adapter reading R column-major `REALSXP` ring matrices directly (`02dfc33`). Retain `mapbox/earcut.hpp` (`src/earcut.h`) with full `cph` attribution in `DESCRIPTION` and `inst/COPYRIGHTS`. Isolate Constrained Delaunay Triangulation (CDT) Steiner `extraPoints()` from polygon outline rings via `ring_starts` (`0e05f4d`).
- **Consequences:** Polygon strokes never draw interior chord artifacts on self-intersecting rings; 1M-point packing completes in ~50 ms and hexbin aggregation uses native 64-bit spatial hashing. Because Windows dev machines may lack `decor`, `src/cpp11.cpp` and `R/cpp11.R` must stay manually synchronized whenever `[[cpp11::register]]` functions change.

### D-03: Pin Bundled MapLibre GL JS to v4.7.1 (Final v4.x UMD Release)

- **Status:** Accepted
- **Date:** 2026-11-30
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** `glmap` aligns its custom WebGL2 overlay canvas with pitched/tilted 3D MapLibre cameras via `map.transform.customLayerMatrix()` (`2de31a8`, `61bc70d`) and ships MapLibre as a classic `<script>` UMD dependency via `inst/htmlwidgets/glmap.yaml` so standalone `htmlwidgets`, Quarto, and Shiny work offline without a JS bundler. MapLibre GL JS v5 removes `transform.customLayerMatrix()` and v6+ drops the UMD `dist/maplibre-gl.js` bundle in favor of ESM-only.
- **Decision:** Intentionally pin `inst/htmlwidgets/lib/maplibre-gl/` and `inst/htmlwidgets/glmap.yaml` to **MapLibre GL JS `4.7.1`**, and disable the scheduled cron trigger in `.github/workflows/update-maplibre.yaml` (`c682536`), leaving upgrades strictly opt-in via manual `workflow_dispatch`.
- **Consequences:** Offline standalone HTML widgets and 4x4 perspective 3D camera projections stay rock-solid. Any future upgrade to MapLibre v5+ requires refactoring `_curMatrix` projection math in `inst/js-src/glmap.js` and introducing an explicit UMD/ESM shim before merging.

### D-04: Direct Formula/Column Aesthetic Mapping Instead of Manual Palette Functions

- **Status:** Accepted
- **Date:** 2026-10-15
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** `leaflet` forces repetitive `pal <- colorNumeric("viridis", df$val); addCircleMarkers(color = ~pal(val)) |> addLegend(pal = pal, values = ~val)` boilerplate that separates styling from legend generation and requires extra R allocations.
- **Decision:** Idiomatic `glmap` layer functions accept column formulas (`~col`) or column names directly on `color =` / `fill_color =` / `radius =` alongside `palette = "viridis"` (or `"plasma"`, `"magma"`, `"turbo"`, `"terrain"`, `"rdylbu"`, `"Spectral"`), computing a 256-entry RGB/RGBA lookup table in R/C++ and attaching a synchronized legend automatically. Export `color_numeric()` / `colorNumeric()`, `color_bin()`, `color_quantile()`, and `color_factor()` only for drop-in `leaflet` compatibility and custom overrides.
- **Consequences:** Generated agent and user code stays concise and less error-prone; legends automatically carry interactive **Layer Opacity** sliders (`d8ffe9b`) bound to `layer.id` and `layer.group`.

### D-05: Dual API Strategy — Canonical Snake_Case `glmap` + Drop-In `leaflet` CamelCase Layer

- **Status:** Accepted
- **Date:** 2026-10-26
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** Users migrating existing `leaflet` and `leaflet.extras` scripts, Quarto reports, and Shiny apps want instant GPU speedups without rewriting dozens of function calls, while new code benefits from a consistent modern `tidyverse`-style snake_case API. At the same time, CRAN packaging requires lean hard dependencies.
- **Decision:** Maintain canonical snake_case APIs in `R/map.R`, `R/controls.R`, `R/scales.R`, `R/shiny.R`, `R/transport.R`, `R/duckdb.R`, and `R/plugins.R`, and provide 63 camelCase drop-in aliases (`leaflet()`, `addTiles()`, `addMarkers()`, `addPolygons()`, `addDrawToolbar()`, `leafletProxy()`, `providers`, `%>%`, etc.) in `R/zzz_leaflet_compat.R` (`7646ab6`). Keep `leaflet`, `raster`, `sf`, `terra`, `wk`, `nanoarrow`, `duckdb`, and `shiny` out of `Imports` (optional in `Suggests` guarded with `requireNamespace(..., quietly = TRUE)` per `b4607be` / `744ac26`).
- **Consequences:** Existing `leaflet` apps can swap `library(leaflet)` for `library(glmap)` immediately while new code uses clean snake_case. Both API surfaces share the exact same underlying WebGL2 engine and must stay documented in `NAMESPACE` and `_pkgdown.yml`.

### D-06: Three-Tier Dataset Scaling (`inline` -> `httpuv` C++ Spatial Index -> `DuckDB` Pushdown)

- **Status:** Accepted
- **Date:** 2026-10-15
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** No single transport fits both portable self-contained Quarto HTML files (10k–500k features) and interactive exploration of 10M–100M+ rows in R/Shiny.
- **Decision:** Support three scale-matched transport paths over the same `GLMP` binary wire format:
  1. **`transport = "auto"` / `"inline"` (<= ~500k features):** Inline `zlib` + base64 buffers so `htmlwidgets::saveWidget()`, Quarto, and RMarkdown files work completely offline.
  2. **`transport = "server"` / `dynamic_viewport = TRUE` (500k–10M features):** Local `httpuv` daemon server (`127.0.0.1`, `gl_serve_start()`) serving `/buffer/<id>` (with HTTP `Range` support) and `/viewport/<id>` backed by the C++17 spatial grid index (`gl_spatial_index()`).
  3. **`add_duckdb()` (10M–100M+ rows):** Pushes bounding-box `WHERE` filters and LOD sampling directly into DuckDB's vectorized Parquet/table engine without materializing the full dataset in R RAM.
- **Consequences:** Users scale seamlessly from static reports to out-of-core Parquet tables without switching mapping packages. Local `httpuv` servers bind strictly to loopback (`127.0.0.1`) with CORS headers for browser fetches.

### D-07: Raw `Float32` GPU Raster Textures (`RGBA32F`), Mercator Unprojection & 4-Channel LUTs

- **Status:** Accepted
- **Date:** 2026-10-21
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** `leaflet::addRasterImage()` projects rasters and encodes static PNGs in R; every palette, opacity, or contrast change forces a slow server/R roundtrip, and naive linear-Y quad mapping drifts against vector borders at high latitudes.
- **Decision:** Stream raw `Float32` bands in `GLMR` packets into WebGL2 `RGBA32F` textures (`add_raster()`), apply 1D 4-channel `RGBA` colormap LUTs (preserving per-stop `#RRGGBBAA` alpha so zero/nodata ranges discard cleanly on GPU), unproject Web Mercator fragments back to geographic latitude in `fsRaster` (`d6ff562`), compute surface-normal hillshading on GPU, and pre-aggregate oversized `SpatRaster` inputs before reprojecting to `EPSG:4326` (`0609093`). Support O(1) cursor value readout from the cached `Float32Array` and 0 ms live updates via `set_raster_style()`.
- **Consequences:** Raster styling, hillshade azimuth/altitude, contrast stretch, and band math update at 60 FPS with zero R recomputation; wide-latitude `EPSG:4326` rasters stay tightly aligned with `sf` vector overlays.

### D-08: Three-Mode GPU Marker Engine (`atlas`, `cluster`, `lod`) & Binary-Packed Icon Metadata

- **Status:** Accepted
- **Date:** 2026-11-25
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** Rendering `200k+` custom markers with DOM nodes crashes browsers, while JSON arrays of per-marker icon indices and popup/tooltip strings bloat widget payloads and stall first paint. Lossy picking strides (>150k points) also missed clickable markers.
- **Decision:** Implement three GPU marker rendering strategies (`atlas` sprite texture sheets, screen-space `cluster` with Mercator WebGL spiderfy legs, and zoom-level `lod` cross-fade via `icon_render_options()` / `set_marker_mode()`). For large (`> 4,096`) marker layers, binary-pack icon indices (`u8`/`u16` gzip+base64) and tooltip/popup/feature-ID string tables with deferred async hydration after first draw, coalesce atlas `texImage2D` uploads via `requestAnimationFrame` (`ddfd53a`), perform full zero-stride picking with flat-2D Mercator pre-culling (`a8f4c33`), and default `add_markers()` `opacity = 1.0` for custom icons so basemap labels do not bleed through.
- **Consequences:** Custom icon layers stay responsive beyond 200k markers with exact hover/click hit-testing and clean visual opacity.

### D-09: Shiny Incremental Diffing via `glmap_proxy()` & Debounced Overlay Group State

- **Status:** Accepted
- **Date:** 2026-10-30
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** Re-running `renderGlmap()` destroys the WebGL2 context and MapLibre camera state. In addition, rapid `clearGroup()` + `addLayer()` proxy sequences previously caused transient empty `_groups` emissions back to Shiny, and internal helper groups leaked into the user layer switcher.
- **Decision:** Route all interactive Shiny map updates through `glmap_proxy()` (`deferUntilFlush = TRUE` queuing `glmap-proxy` custom messages per flush cycle), expose `leaflet`-compatible reactive inputs (`_click`, `_bounds`, `_zoom`, `_center`, `_marker_click`, `_shape_click`, `_shape_mouseover`, `_selected`, `_groups`), exclude internal helper groups (`cat_claims_overlay`, `sg_shape`, `js_single_call`) from `☰ Layers` (`c004382`), debounce `_emitActiveGroups` across batched updates (`69163ed`), never delete active overlay groups on `clearGroup` (`c58c434`), and enforce deterministic Leaflet-style pane z-order (`rasters -> polygons -> lines -> heatmaps -> points -> labels`, `6188978`).
- **Consequences:** Shiny apps get glitch-free 0 ms GPU updates, stable layer-switcher checkboxes across rapid reactive invalidations, and isolated CSS stacking (`isolation: isolate; z-index: 0;` in `79abe65`) so the GPU canvas never paints over sibling `absolutePanel` UI controls.

### D-10: Canonical JS/CSS Sources in `inst/js-src/` with V8/Terser Minification Pipeline

- **Status:** Accepted
- **Date:** 2026-10-30
- **Owner / Sign-Off:** Bruno Tremblay
- **Context:** Shipping an unminified ~220 KB JavaScript engine bloats every standalone `htmlwidgets` and Quarto output, yet editing minified JS directly is error-prone and unreviewable in git diffs.
- **Decision:** Maintain canonical, readable frontend sources in `inst/js-src/glmap.js` and `inst/js-src/glmap.css`, and compile them into `inst/htmlwidgets/glmap.js` and `inst/htmlwidgets/lib/glmap-gl/glmap.css` via `Rscript tools/minify_assets.R` (using R's `V8` package + Terser `5.39.0` with `reserved: ['GLMapInstance', 'HTMLWidgets', 'Shiny', 'maplibregl']`, `155c6d2`). The script also syncs pkgdown `docs/articles/*_files/glmap-binding-*/glmap.js` and `glmap.css`. Sync the `glmap-gl` dependency version in `inst/htmlwidgets/glmap.yaml` with package releases to bust stale browser caches (`d3e5da4`).
- **Consequences:** Standalone HTML bundles shrink by ~42% while preserving clean git history in `inst/js-src/`. Never hand-edit `inst/htmlwidgets/glmap.js` directly — it will be overwritten on the next minification run.
