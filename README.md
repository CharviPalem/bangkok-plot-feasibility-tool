# Bangkok Yor. 9 Plot Feasibility & 3D Massing Tool

An interactive browser-based architectural feasibility prototype for irregular plots in **Bangkok's High-Density Residential Zone (Yor. 9 / ย.9)**, built around Thong Lo (Sukhumvit 55).

- **Live Demo:** https://bangkok-plot-feasibility-tool.netlify.app/
- **Repository:** https://github.com/CharviPalem/bangkok-plot-feasibility-tool

## Key Features
- **Interactive Polygon Vertex Editing:** Drag vertices directly on the live map to reshape irregular plots and immediately recalculate buildable envelopes, GFA, and compliance status.
- **Bangkok Yor. 9 Regulatory Engine:**
  - **FAR Limit:** `7.0` maximum Floor Area Ratio (`Total GFA / Plot Area`).
  - **OSR (Open Space Ratio):** Minimum `4.5%` of total GFA required as unbuilt open space (`Plot Area - Footprint >= 0.045 * Total GFA`).
  - **2:1 Road-Width Height Envelope:** Evaluates allowable building height against abutting road width (`2 * (Road Width + 6 m)`).
  - **High-Rise Road Access Check:** Validates minimum `10 m` road width access for high-rise configurations.
  - **Setback & Sliver Guardrails:** Computes inward polygon offsets via Turf.js and cleanly catches degenerate/collapsed plots (`Plot too small for setbacks`) with zero `NaN` or runtime errors.
- **Massing Strategy Comparison:** Toggle between **Tower (35% footprint)** and **Podium (95% footprint)** configurations on a live 3D map with surrounding urban context buildings and camera rotation controls.

## Tech Stack
- **MapLibre GL JS:** Live vector basemap, surrounding 3D building extrusions, and real-time 3D massing rendering.
- **Turf.js:** Geodesic polygon area calculation, inward setback buffering, and geometry validation.
- **Vanilla HTML5 / CSS3 / JavaScript:** Self-contained single-file client architecture (`index.html`) with zero build dependencies.

## Engineering Constants & Modeling Assumptions
- **Floor-to-Floor Height:** Standardized at `3.5 m` per floor.
- **Prototype Height Ceiling:** Building height is capped at `31.5 m` (`9 floors`) in the current prototype configuration to evaluate mid-to-high-density podium and tower massing envelopes cleanly within browser viewport bounds while still validating the full `2:1` road-width slope limit (`2 * (Road Width + 6 m)`) in the compliance panel.
