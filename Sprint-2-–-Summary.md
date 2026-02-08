This sprint focused on delivering ES-1: Explore the Campus Map, implementing the core map navigation features for the Campus Guide application. The team successfully delivered interactive campus map viewing, building identification and visualization with distinguishing colors, campus switching functionality between SGW and Loyola, GPS-based location services to identify the user's current building, and building information panels displaying details when tapped. We also established comprehensive testing infrastructure including unit tests, end-to-end testing with Detox, and SonarQube integration for code quality monitoring.

The sprint started slower than anticipated due to the learning curve of working with new technologies and coordinating to get everyone on the same page. However, the pace kept picking up as team members became more familiar with the codebase and development workflows. Initial research on indoor floor plans provided valuable insights for future development. Several minor bugs were identified and fixed during the sprint, including UI issues on physical devices, color rendering problems, and data inconsistencies in building entries. The backend architecture was also refactored to follow proper layered conventions, improving code maintainability.

No user stories were pushed to Sprint 3 or removed from the backlog. All planned work for ES-1 was completed successfully, delivering a fully functional interactive campus map experience.

| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-1.1   | 12          | DONE   |
| US-1.2   | 18          | DONE   |
| US-1.3   | 7           | DONE   |
| US-1.4   | 9           | DONE   |
| US-1.5   | 12          | DONE   |
| T-4.1.1 | 11          | DONE   |
| **Total**| **69**      | **69** |

Project velocity after 2 sprints: 69 USPs completed out of 69 planned (100% completion rate). Cumulative velocity: 106 SPs across both sprints.

The burndown chart clearly reflects the sprint's progression. The chart shows a relatively flat period during the first few days (January 26-28) as the team worked through the initial learning curve and coordination phase. This plateau represents the time spent familiarizing with React Native, Google Maps integration, and establishing development workflows.
<img width="2560" height="1327" alt="Sprint 2" src="https://github.com/user-attachments/assets/7625f2b8-f91c-4e2a-9940-280de4edc316" />


## Data Workflow Establishment
To bridge the gap between static architectural blueprints and a dynamic navigation system, we established a robust three-stage data pipeline. This workflow ensures that every floorplan is not just a picture, but a geolocated dataset capable of supporting pathfinding and interactive UI elements.

### Pipeline Highlights

* **Stage 1 - Vectorization (Inkscape)**: Conversion of raster images into optimized SVG "Master Assets," ensuring clean geometry and efficient file sizes.

* **Stage 2 - Parallel Processing**:

    - **Visual Layer (Figma)**: "Beautification" of assets to produce high-contrast, user-friendly PNGs that follow our project's design system.

    - **Logic Layer (JOSM)**: Transformation of vectors into "Intelligent Data" via real-world geolocalization and standardized IndoorOSM tagging.

- **Stage 3: Multi-Layer Runtime**: Integration of GeoJSON (logic), PNG (display), and SVG (dynamic highlighting) to create a seamless user experience.

Full Technical Breakdown: [Data Workflow & Digitization Pipeline](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/wiki/Indoor-Mapping-%26-Data-Strategy#data-workflow)