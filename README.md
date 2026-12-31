# NC Mountains · Hurricane Helene Flood & Terrain Explorer

An interactive, self-contained geospatial webpage exploring Hurricane Helene’s flooding across three western North Carolina mountain corridors:

- **Asheville Confluence** — French Broad & Swannanoa Rivers, River Arts District, Biltmore Village (`1,953–3,108 ft`)
- **Black Mountain & I-40** — Upper Swannanoa Valley & Montreat Gorge (`2,214–4,355 ft`)
- **Chimney Rock & Lake Lure** — Hickory Nut Gorge & Broad River Canyon (`979–3,962 ft`)

## Features

- **Historical topography & swipe compare** — Real scanned 1:24,000 USGS topographic quadrangles (`1935/36`, `1947/83`, `1965`, `1992–98`), modern `2024 USGSTopo`, and `3DEP` bare-earth LiDAR relief with a draggable split-screen curtain.
- **Area development & runoff amplification** — Multi-year MRLC NLCD impervious surface layers (`2001`, `2021`, `2001→2021 Growth Δ`, and `1936` pre-urban baseline) integrated directly into the runoff model.
- **Physics-based water flow simulation** — Priority-Flood depression filling, D8 & Multiple Flow Direction (MFD) accumulation, animated downhill runoff particles, and a live **Height Above Nearest Drainage (HAND)** flood stage slider (`0–35 ft`).
- **Interactive watershed tracer** — Click anywhere on the terrain to trace water downhill, displaying elevation drop, distance, average grade, and intersection with the observed Helene flood zone.
- **Roads, rail & ground-truth overlays** — Toggleable USGS Interstates, US/NC highways, local streets, railroads (auto-flagged when wet), NC Floodplain Mapping estimated Helene inundation polygons, USGS landslide inventory points, elevation contours, and NHD hydrography.
- **Light / dark theme** — Follows system preference with a header toggle.

## Data Sources

- **USGS 3D Elevation Program (3DEP)** — Bare-earth DEM & derived hillshade, slope, contours, and HAND model
- **USGS Historical Topographic Map Collection (HTMC)** — 1:24,000 quadrangle scans (Asheville, Black Mountain, Bat Cave, Lake Lure)
- **MRLC National Land Cover Database (NLCD)** — Urban Imperviousness (`2001–2021`)
- **NC Floodplain Mapping Program** — Estimated Helene Flood Inundation (`Jan 2025`)
- **USGS Landslide Hazards Program** — Preliminary Hurricane Helene Landslide Inventory
- **USGS National Map** — Transportation & National Hydrography Dataset (NHD)
