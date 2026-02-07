This sprint focused on delivering ES-0: Application Readiness & Foundations, establishing the core infrastructure and development environment necessary for building the Campus Guide application. The team successfully set up the full-stack architecture including Spring Boot backend, React Native frontend, PostgreSQL database, and CI/CD pipelines. We also completed foundational planning work including comprehensive persona development, complete project backlog structuring, architectural diagrams, and burndown chart configuration.

The sprint went smoothly overall. The team discussed and agreed on the technology stack (React Native, Spring Boot, PostgreSQL) early on, as documented in the team bidding document. The setup process was straightforward and completed without issues. The team maintained strong communication and successfully delivered all planned work.

No user stories were pushed to Sprint 2 or removed from the backlog. All foundational work was completed as planned, positioning the team well for feature development in subsequent sprints.

| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-0.1   | 10          | DONE   |
| US-0.2   | 3           | DONE   |
| US-0.3   | 6           | DONE   |
| US-0.4   | 5           | DONE   |
| US-0.5   | 7           | DONE   |
| US-0.6   | 6           | DONE   |
| **Total**| **37**      | **37** |

Project velocity after 1 sprint: 37 USPs completed out of 37 planned (100% completion rate)

## Burndown chart
This chart was generated using [The Hale's GitHub Projects Burndown Chart tool](https://github.com/thehale/github-projects-burndown-chart).
The flat line during the first week (January 12-16) is a data artifact caused by transferring repository ownership to a GitHub organization. Issues created before the transfer date are reflected in the chart even though the sprint officially started January 12, 2026. This technical limitation does not reflect actual work patterns during that period.
Once past this initial plateau, the chart shows steady progress from January 17-21 as team members completed setup and planning tasks.
While the actual progress line stayed above the ideal line for most of the sprint, the team successfully completed all 37 story points by the deadline. The strong finish demonstrates effective time management and team coordination.
<img width="2560" height="1327" alt="Burndown chart Sprint 1" src="https://github.com/user-attachments/assets/5b4f7394-9d0a-4887-b845-e089ffa89235" />



## Research

As indoor navigation was a new domain for the team, Sprint 1 focused on a comprehensive evaluation of rendering engines and data pipelines. The goal was to identify a stack that supports multi-floor spatial awareness without proprietary licensing constraints.

### Key Outcomes

- **Engine Selection** - Transitioned away from Google Maps and Mapbox due to closed-source limitations and API costs. Selected MapLibre GL for its high-performance WebGL rendering and open-source nature.

- **Plugin Integration** - Adopted map-gl-indoor to manage level-switching and spatial data filtering natively within the MapLibre environment.

- **Asset Pipeline** - Developed a cross-tool workflow using Inkscape for vectorization, Figma for UI decoration, and JOSM for geographic tagging and georeferencing.

Detailed Documentation: [Full Indoor Mapping Research & Toolchain Selection](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/wiki/Indoor-Mapping-%26-Data-Strategy#research)