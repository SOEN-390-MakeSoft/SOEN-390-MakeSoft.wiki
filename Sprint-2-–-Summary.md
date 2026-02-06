SPRINT 2 SUMMARY, TO BE COMPLETED

## Data Workflow Establishment
To bridge the gap between static architectural blueprints and a dynamic navigation system, we established a robust three-stage data pipeline. This workflow ensures that every floorplan is not just a picture, but a geolocated dataset capable of supporting pathfinding and interactive UI elements.

### Pipeline Highlights

* **Stage 1 - Vectorization (Inkscape)**: Conversion of raster images into optimized SVG "Master Assets," ensuring clean geometry and efficient file sizes.

* **Stage 2 - Parallel Processing**:

    - **Visual Layer (Figma)**: "Beautification" of assets to produce high-contrast, user-friendly PNGs that follow our project's design system.

    - **Logic Layer (JOSM)**: Transformation of vectors into "Intelligent Data" via real-world geolocalization and standardized IndoorOSM tagging.

- **Stage 3: Multi-Layer Runtime**: Integration of GeoJSON (logic), PNG (display), and SVG (dynamic highlighting) to create a seamless user experience.

Full Technical Breakdown: [Data Workflow & Digitization Pipeline](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/wiki/Indoor-Mapping-%26-Data-Strategy#data-workflow)