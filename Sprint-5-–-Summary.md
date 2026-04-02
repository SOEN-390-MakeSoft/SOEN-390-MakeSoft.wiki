# Sprint 5 Summary

This sprint focused on delivering ES-4: Indoor Directions, implementing the core indoor navigation features for the Campus Guide application. The team successfully delivered the ability to locate specific rooms on an indoor map, calculate the shortest indoor paths, and utilize accessible indoor routes (avoiding stairs/escalators). Furthermore, we successfully integrated underground tunnel navigation and seamless end-to-end routing between rooms across different buildings and campuses. We also implemented indoor points of interest (POI) viewing with category filters and established comprehensive acceptance tests for all newly added features. 

The team tackled complex challenges related to routing algorithms and GeoJSON parsing for indoor floor plans. As the team grew more comfortable with the indoor logic and data structures, the pace of delivery remained highly efficient. Several bugs were identified and fixed during the sprint, including issues with room selection disappearing on iOS, POI sidebar filters displaying incorrectly on menu screens, and cross-building navigation errors. The codebase was also actively refactored to extract complex hook logic (e.g., `useIndoorRoomPicker`), improve test assertions, and resolve stale React closures, greatly improving overall maintainability and stability.

No user stories were pushed to the next sprint or removed from the backlog. All planned work for ES-4 was completed successfully, delivering a fully functional indoor map and navigation experience.

| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-4.1   | 5           | DONE   |
| US-4.2   | 5           | DONE   |
| US-4.3   | 8           | DONE   |
| US-4.4   | 8           | DONE   |
| US-4.5   | 19          | DONE   |
| US-4.6   | 26          | DONE   |
| **Total**| **71**      | **71** |

Project velocity for Sprint 5: 71 USPs completed out of 71 planned (100% completion rate). 

The burndown chart clearly reflects the sprint's progression. The chart shows a steady and consistent burndown period throughout the sprint (March 9 - March 22) as the team worked through initial GeoJSON data integration and algorithm research, followed by rapid task closures as the frontend UI components and bug fixes were finalized towards the end of the iteration.