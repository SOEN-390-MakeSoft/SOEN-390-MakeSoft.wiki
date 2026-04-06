# Sprint 6 Summary

This sprint focused on delivering ES-5: Points of Interest, alongside finalizing the application for release. The team successfully delivered the ability to find nearby outdoor points of interest (POIs) and navigate to them, completing the core outdoor routing experience. In addition to these final features, we focused heavily on user experience improvements driven by our final usability testing (UT-6.1). This led to the implementation of an onboarding guide for first-time users, zoom-in hints for indoor map discovery, a POI category selector for outdoor searches, and displaying building abbreviations directly on the map for better at-a-glance orientation.

Because this was our final sprint, the vast majority of our work was dedicated to finding bugs, addressing technical debt, and extensive refactoring rather than large-scale feature development. We conducted a comprehensive sweep to address all SonarQube code quality issues and vulnerabilities. As the team engaged in final testing and polish, new tasks and bug reports were created gradually throughout the sprint. This meant the team was constantly triaging and resolving newly discovered edge cases, UI inconsistencies, and reactive state issues to ensure a stable, highly maintainable final product.

As a result, this sprint did not follow a strictly traditional planning structure. Only the core deliverables listed below were formally planned and assigned story points, while a significant portion of the team's effort was dedicated to unplanned but necessary work such as bug fixing, edge-case handling, usability-driven UI improvements, and addressing SonarQube issues. These tasks emerged dynamically throughout the sprint as part of the final stabilization phase. Consequently, the burndown chart and planned USP totals reflect only the initially scoped work and do not fully capture the total volume of work completed.

No planned user stories were pushed to the next sprint. All planned work for ES-5, final usability testing, and all critical refactoring tasks were completed successfully, delivering a polished, fully functional Campus Guide application.



| Story ID / Task | Planned USP | Status |
|-----------------|-------------|--------|
| [#47 (US-5.1)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/47) | 5           | DONE   |
| [#48 (US-5.2)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/48) | 3           | DONE   |
| [#288 (UT-6.1)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/288) | 11          | DONE   |
| [#312 (T-6.1.1)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/312) | 5           | DONE   |
| [#313 (T-6.1.2)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/313) | 3           | DONE   |
| [#314 (T-6.1.3)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/314) | 3           | DONE   |
| [#315 (T-6.1.4)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/315) | 3           | DONE   |
| [#333 (SonarQube)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333)| 11           | DONE   |
| **Total**       | **44**      | **44** |

Project velocity for Sprint 6: 41 USPs completed out of 41 planned (100% completion rate for pointed user stories), alongside the successful completion of all final release tasks.### 

---
## Burndown Chart Analysis

The Sprint 6 burndown chart demonstrates a highly successful and efficient sprint execution. The sprint began on March 23rd with 34 outstanding issues. 

- **Initial Phase (March 23 - March 25):** The chart shows a brief plateau at the start of the sprint. This flat line is typical at the beginning of a cycle as developers pick up tasks, begin deep refactoring, and work on implementations that aren't yet ready to be closed.
- **Major Progress Spike (March 26 - March 27):** Starting March 26th, closures began, followed by a massive drop on March 27th where outstanding issues plummeted from around 30 down to 16. This sharp decline crossed significantly below the ideal burndown line (dashed grey), putting the team well ahead of schedule.
- **Steady Completion & Early Finish (March 28 - April 5):** The team maintained excellent momentum for the remainder of the sprint, staying consistently ahead of the ideal trendline. A final major wave of completions occurred on April 1st, bringing the backlog down to a single issue. By April 3rd, the team hit 0 outstanding issues, finishing the sprint's goals two full days before the target end date of April 5th. 

Overall, the chart reflects strong velocity, excellent task management, and successful integration and testing phases that allowed the team to deliver the final product ahead of schedule.
This behavior is expected for a final release sprint, where a large portion of the work emerges dynamically during testing and stabilization rather than during initial planning.
<p align="center">
  <img src="https://github.com/user-attachments/assets/eedf76f2-8b24-493c-ac4c-bf40869ec137" alt="image" width="900" />
</p>
