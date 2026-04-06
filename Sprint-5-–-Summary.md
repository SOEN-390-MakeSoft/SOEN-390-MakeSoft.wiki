# Sprint 5 Summary

This sprint focused on delivering ES-4: Indoor Directions, implementing the core indoor navigation features for the Campus Guide application. The team successfully delivered the ability to locate specific rooms on an indoor map, calculate the shortest indoor paths, and utilize accessible indoor routes (avoiding stairs/escalators). Furthermore, we successfully integrated underground tunnel navigation and seamless end-to-end routing between rooms across different buildings and campuses. We also implemented indoor points of interest (POI) viewing with category filters and established comprehensive acceptance tests for all newly added features. 

The team tackled complex challenges related to routing algorithms and GeoJSON parsing for indoor floor plans. As the team grew more comfortable with the indoor logic and data structures, the pace of delivery remained highly efficient. Several bugs were identified and fixed during the sprint, including issues with room selection disappearing on iOS, POI sidebar filters displaying incorrectly on menu screens, and cross-building navigation errors. The codebase was also actively refactored to extract complex hook logic (e.g., `useIndoorRoomPicker`), improve test assertions, and resolve stale React closures, greatly improving overall maintainability and stability.

No user stories were pushed to the next sprint or removed from the backlog. All planned work for ES-4 was completed successfully, delivering a fully functional indoor map and navigation experience.

| Story ID | Planned USP | Status |
|----------|-------------|--------|
| [#40 (US-4.1)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/40)   | 5           | DONE   |
| [#41 (US-4.2)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/41)   | 5           | DONE   |
| [#42 (US-4.3)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/42)   | 8           | DONE   |
| [#43 (US-4.4)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/43)   | 8           | DONE   |
| [#245 (US-4.5)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/245)  | 19          | DONE   |
| [#45 (US-4.6)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/45)   | 26          | DONE   |
| **Total**| **71**      | **71** |

Project velocity for Sprint 5: 71 USPs completed out of 71 planned (100% completion rate). 

The burndown chart clearly reflects the sprint's progression and the team's reality during this iteration. As seen in the chart, the first week (March 9 to March 14) shows a flat plateau with almost no closed issues. This initial delay was due to a combination of midterms and our release meetings with the TA and professor. Following a tough meeting with the professor, the team took necessary time to reflect and discuss how to improve our processes moving forward (with specific action items detailed in our retrospective). Additionally, the heavy technical nature of the indoor navigation tasks required a slight learning curve. However, once the team aligned and overcame these initial hurdles, we established steady progress starting March 14. This momentum continued to build, culminating in a steep, successful burndown that closed out all remaining tasks by the end of the sprint on March 22.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9b4ff9a4-750b-40a6-a7e3-ff6b948c676e" alt="image" width="900" />
</p>

