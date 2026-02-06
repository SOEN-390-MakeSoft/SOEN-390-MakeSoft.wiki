SPRINT 1 SUMMARY, TO BE COMPLETED

## Research

As indoor navigation was a new domain for the team, Sprint 1 focused on a comprehensive evaluation of rendering engines and data pipelines. The goal was to identify a stack that supports multi-floor spatial awareness without proprietary licensing constraints.

### Key Outcomes

- **Engine Selection** - Transitioned away from Google Maps and Mapbox due to closed-source limitations and API costs. Selected MapLibre GL for its high-performance WebGL rendering and open-source nature.

- **Plugin Integration** - Adopted map-gl-indoor to manage level-switching and spatial data filtering natively within the MapLibre environment.

- **Asset Pipeline** - Developed a cross-tool workflow using Inkscape for vectorization, Figma for UI decoration, and JOSM for geographic tagging and georeferencing.

Detailed Documentation: [Full Indoor Mapping Research & Toolchain Selection](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/wiki/Indoor-Mapping-%26-Data-Strategy#research)