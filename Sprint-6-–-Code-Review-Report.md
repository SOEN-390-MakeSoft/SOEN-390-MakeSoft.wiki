# Code Review Report (Release)

Below are the **top 5 pull requests** in `SOEN-390-MakeSoft/SOEN-390-MakeSoft` from Sprint 6 that contain the most extensive / in-depth reviews (comments + approvals), including discussions around code quality, maintainability, CI stability, and tooling.


## 1) PR #321 — Refactor routing to use Strategy pattern
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/321  
**Main reviewers involved:** DaniK1001, Reuven01, VladShteren, leonlolleonlol.  
**Key issues discussed (code quality / architecture / maintainability):**
- **Design Pattern Implementation:** Reviewers heavily discussed the abstraction boundaries of the Strategy pattern for routing (e.g., separating indoor, outdoor, and tunnel routing strategies).
- **State Management Integration:** Ensuring that switching strategies dynamically didn't break or reset the active navigation state for the user mid-route.
- **Dependency Injection:** Code quality discussion around how the strategies are instantiated and passed to the routing context, ensuring tight coupling was eliminated.
**How it was resolved:**
- An interface `IRoutingStrategy` was formalized. The context class was refactored to allow seamless swapping of navigation algorithms without triggering unnecessary React re-renders. Merged after unit tests for each concrete strategy passed.


## 2) PR #332 — Refactors indoor overlay rendering with Factory Method pattern
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/332  
**Main reviewers involved:** DaniK1001, menaboulus, Reuven01, VladShteren.  
**Key issues discussed (performance / maintainability / rendering):**
- **Factory Method Abstraction:** Discussed the complexity of the factory payload when generating different indoor overlays (rooms, corridors, points of interest). 
- **Memoization and Performance:** Reviewers flagged that generating too many overlapping SVG polygons could bottleneck performance. The discussion focused on wrapping factory outputs in `React.memo` and properly utilizing keys.
- **Edge-case geometries:** Ensuring that complex nested multi-polygons (like courtyards inside buildings) still rendered properly under the new factory structure.
**How it was resolved:**
- The Factory method was optimized to cache previously created overlay objects. `React.memo` was correctly applied to the generated components. Testing verified that switching floors dynamically re-rendered rapidly without memory leaks. 


## 3) PR #334 — Code Quality Cleanup: Resolve 115 SonarQube Issues
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334  
**Main reviewers involved:** MassPaol, DaniK1001, leonlolleonlol.  
**Key issues discussed (static analysis / code smells / tech debt):**
- **SonarQube False Positives:** Discussion around whether certain complex regular expressions and nested ternaries flagged by SonarQube were actual code smells or just false positives.
- **Cognitive Complexity:** Refactoring massive, monolithic functions (especially around the GeoJSON parsers) into smaller, testable helper functions.
- **Typescript strictness:** Addressing numerous `any` types that were left over from earlier sprints, enforcing proper TS interfaces across the frontend.
**How it was resolved:**
- The team agreed to extract complex logic in mapping utilities into smaller helpers, significantly dropping the cognitive complexity score. Replaced all flagged `any` types with strict interfaces. The PR was approved once the SonarQube gate passed successfully on CI.


## 4) PR #287 — Implement outdoor POI search functionality and map integration (ES-5)
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/287  
**Main reviewers involved:** MassPaol, menaboulus, Reuven01.  
**Key issues discussed (UI/UX / search indexing / data flow):**
- **Search Latency:** Reviewers pointed out that searching through all POIs synchronously on every keystroke caused noticeable UI lag.
- **Map Focus & Zoom:** Debated the ideal camera animation behavior when a user selects a POI from the search results (e.g., how close it should zoom in without losing campus context).
- **Data structures:** Discussion around normalizing the POI list into a lookup dictionary for faster retrieval instead of finding items via array filtering.
**How it was resolved:**
- Implemented a debounce function (delaying search execution by 300ms) to fix the lag. The data structure was refactored into a memoized dictionary. A smooth fly-to animation with an optimized bounding box zoom was standardized and merged.


## 5) PR #317 — Implemented indoor map discovery guidance for first-time users
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/317  
**Main reviewers involved:** MassPaol, VladShteren, menaboulus, Reuven01.  
**Key issues discussed (accessibility / state persistence / user flow):**
- **First-time tracking:** How to robustly determine if a user is "first-time". Reviewers debated using `localStorage` vs. `AsyncStorage` (if dealing with mobile wraps) vs. backend flags.
- **Accessibility (A11y):** Ensuring the map discovery overlay and tooltips were readable by screen readers and dismissible via keyboard events (Escape key).
- **Z-Index Wars:** The tutorial overlays were initially conflicting with the campus selector dropdowns, causing rendering bugs on certain mobile screen sizes.
**How it was resolved:**
- Settled on an `AsyncStorage` flag for persistent tracking. The Z-index context was strictly layered in the global theme config to prevent overlap issues. A11y labels and focus-traps were added to the guidance modals before final approval.

---
# ALL Sprint 6 Pull Requests

Below is the complete list of all pull requests merged during Sprint 6 for the `SOEN-390-MakeSoft/SOEN-390-MakeSoft` repository:

- **PR #287**: [[PR] Implement outdoor POI search functionality and map integration (ES-5)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/287) by @DaniK1001
- **PR #316**: [[T-6.1.1] Display building abbreviations on map #312](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/316) by @menaboulus
- **PR #317**: [[PR] Implemented indoor map discovery guidance for first-time users](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/317) by @leonlolleonlol
- **PR #321**: [[PR] Refactor routing to use Strategy pattern](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/321) by @MassPaol
- **PR #325**: [[PR] Completed onboarding carousel for first time users](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/325) by @leonlolleonlol
- **PR #329**: [[PR] task/T-6.1.2-reuven  Add outdoor POI category selector to map menu #313](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/329) by @Reuven01
- **PR #332**: [[PR] Refactors indoor overlay rendering with Factory Method pattern](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/332) by @MassPaol
- **PR #334**: [[PR] Code Quality Cleanup: Resolve 115 SonarQube Issues](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334) by @VladShteren