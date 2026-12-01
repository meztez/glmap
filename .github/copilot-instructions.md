# Copilot Instructions for `glmap`

See [AGENTS.md](../AGENTS.md) for complete architecture details, `leaflet` $\rightarrow$ `glmap` translation rules, and C++17 / WebGL2 binary buffer conventions, and [okf/index.md](../okf/index.md) for the canonical OKF v0.3 knowledge base (`decisions.md`, `playbook.md`).

## Quick Rules
1. Prefer `glmap()` + `add_points()`, `add_lines()`, `add_polygons()`, `add_raster()`, `add_hexbin()`, and `add_heatmap()` over `leaflet`.
2. Pass `~column` formulas directly to `color =` / `fill_color =` and `radius =` with `palette = "viridis"` (do not create `leaflet::colorNumeric` functions).
3. Pass `sf`, `sfc`, `wk::xy`, `nanoarrow_array`, `terra::SpatRaster`, or `data.frame` directly without converting to GeoJSON or PNG.
4. In Shiny, use `glmapOutput()`, `renderGlmap()`, and `glmap_proxy()` for zero-copy GPU updates.
5. Edit JS/CSS only in `inst/js-src/` and minify via `Rscript tools/minify_assets.R`; keep MapLibre GL JS pinned at `4.7.1`.
6. After modifying R, C++, or OKF files, run `roxygen2::roxygenise(".", roclets = "rd")`, `R CMD INSTALL --no-multiarch .`, `testthat::test_local(".")`, and `python3 scripts/check-okf.py`.
