# LA River Path Gap — interactive maps

Bicycle and pedestrian crash analysis for the unfinished stretch of the Los Angeles
River path (Riverside Dr, Elysian Valley → Atlantic Blvd, Vernon/Maywood).

Published via GitHub Pages so the maps can be embedded in a website or blog post.

| Page | What it shows |
|---|---|
| `metro-gap-map.html` | Metro's draft staff recommendation and the 2.5-mile stretch it leaves out |
| `la-river-gap-map.html` | Full 7.6-mile gap: crashes, hot spots, heatmap |
| `density-speed-report.html` | Density, posted speed and vehicle-type analysis |

**Data:** TIMS/SWITRS pedestrian and bicycle crashes, 8 Nov 2016 – 31 Mar 2026
(Transportation Injury Mapping System, UC Berkeley SafeTREC). Each map carries its own
"where this data comes from" panel with the query recipe, citation and caveats.

Each HTML file is self-contained (Leaflet is inlined); only basemap tiles are served
remotely, by Esri.

Built by `scripts/08_build_web_deploy.py`.
