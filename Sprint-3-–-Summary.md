This sprint focused on delivering **ES-2: Show me outdoor directions from X to Y**, implementing the core navigation and routing features for the Campus Guide application. The team successfully delivered start/destination building selection, using the user’s current building as the start point, outdoor route rendering on the map, transportation mode selection, cross-campus routing (including SGW ↔ Loyola transitions), and Concordia shuttle direction support with shuttle-related backend/frontend integration. We also continued strengthening quality and maintainability through system test updates, E2E coverage work, frontend reorganization, usability testing investigation, and refactoring work (including SonarQube/code duplication improvements).

The sprint started slower than anticipated due to the complexity of integrating multiple dependent navigation features at once (search/autocomplete, route generation, map rendering, UI panels, and shuttle logic), as well as debugging edge cases in state synchronization. However, the pace improved steadily as the team resolved blockers and aligned feature integration across frontend and backend. Several bugs were identified and fixed during the sprint, including trip info not updating after input changes, UI/header overlap issues, iOS selection errors, stale markers after directions usage, and campus availability inconsistencies. This helped improve overall reliability and polish of the navigation experience.

No user stories were pushed to Sprint 4 or removed from the backlog. All tracked Sprint 3 items were completed successfully, and the sprint closed with all planned Sprint 3 issues marked as **Done**.

> **Note:** The backlog export stores most Sprint 3 estimates at the **task level**, so the user-story values below are aggregated from their corresponding Sprint 3 subtasks (e.g., `T-2.x.y`).  
> **Note:** `BUG-10` was completed during the sprint but was **not part of the planned Sprint 3 scope**, so it is excluded from the planned sprint table and total.

| Story ID / Task ID | Planned USP | Status |
|--------------------|-------------|--------|
| US-2.1             | 9           | DONE   |
| US-2.2             | 2           | DONE   |
| US-2.3             | 12          | DONE   |
| US-2.4             | 6           | DONE   |
| US-2.5             | 5           | DONE   |
| US-2.6             | 9           | DONE   |
| ST-2               | 3           | DONE   |
| Task-3.1           | 3           | DONE   |
| UT (Usability Testing Investigation) | 3 | DONE |
| Task-3.2           | 6           | DONE   |
| Task-3.3           | 3           | DONE   |
| Task-3.4           | 3           | DONE   |
| **Total**          | **64**      | **64** |

Project velocity after 3 sprints: **64 USPs completed out of 64 planned (100% completion rate)** for Sprint 3. **Cumulative planned velocity: 170 SPs across three sprints**.

The burndown chart clearly reflects the sprint’s progression. The chart shows a slower decline and a few plateaus during the first half of the sprint (around February 10–13), representing the time spent integrating complex routing logic and resolving feature dependencies. Progress became more consistent in the middle of the sprint, followed by a strong closing push in the final days (especially February 21–22), where the team closed the remaining issues and reached zero outstanding items by the sprint deadline.

<img width="2560" height="1327" alt="image" src="https://github.com/user-attachments/assets/80bdb797-5ebe-4b49-b5cb-15f3a854fd6f" />