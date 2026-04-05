# Code Review Report (Release)

Below are the **top 5 pull requests** in `SOEN-390-MakeSoft/SOEN-390-MakeSoft` from Sprint 5 that contain the most extensive / in-depth reviews (comments + approvals), including discussions around code quality, maintainability, CI stability, and tooling.


## 1) PR #268 — Indoor Map Integration & Enhancements (US-4.1)
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/268  
**Main reviewers involved:** MassPaol, DaniK1001, Lemonada10, Anthony4044, RyanCheung03.  
**Key issues discussed (code quality / edge-case rendering):**
- **Polygon hole rendering:** Reviewers discussed the handling of complex room geometries (like courtyards or internal walls). The discussion led to implementing `MultiPolygon` parsing to properly render empty space inside outer bounds.
- **Label duplication and positioning:** Surfaced issues where fractured GeoJSON objects caused multiple overlapping labels for a single room. Also discussed snapping labels to visual JOSM nodes rather than mathematical centroids.
- **Maintainability of overlays:** Ensured the `IndoorMapOverlay` component wasn't re-rendering unnecessarily and used appropriate state structures (like `Set`) to block duplicate renders.
**How it was resolved:**
- The parser was refactored to support `MultiPolygon` holes. A React `Set` was introduced as a blocker to prevent label duplication. Merged after local tests and `tsc` validations passed.


## 2) PR #274 — Added accessibility indoor route navigation US-4.3
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/274  
**Main reviewers involved:** Anthony4044, DaniK1001, Reuven01, MassPaol, markantoun0.  
**Key issues discussed (code quality / backend test modernization / logic limitations):**
- **Routing logic limitations:** Reviewers flagged an issue with `navigateToRoomAccessible()` where escalators were not being properly filtered out as a non-accessible transport mode.
- **Backend testing best practices:** Discussion around migrating legacy `TestRestTemplate` system/integration tests to `MockMvc` to align with Spring Boot best practices.
- **Dependency management:** Cleaned up Maven build configurations to improve backend stability and dependency resolution.
**How it was resolved:**
- The team documented the escalator limitation as a known issue for a future technical debt task. The testing refactor to `MockMvc` was approved and merged to ensure better backend CI stability.


## 3) PR #277 — compare tunnel and outdoor walking routes between buildings
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/277  
**Main reviewers involved:** Reuven01, markantoun0, Lemonada10, menaboulus.  
**Key issues discussed (state management / UI integration / test coverage):**
- **State complexity:** Storing and switching between two distinct walking variants (tunnel vs. outdoor) without breaking the existing navigation state machine.
- **Default path preference:** Debated the logic for auto-selecting the faster route and ensuring the UI correctly surfaces the time/distance comparison to the user.
- **Testing rigor:** Requested focused Jest tests to ensure the variant switching and default selection logic wouldn't regress during future mapping updates.
**How it was resolved:**
- The active walking route logic was updated to smoothly switch variants. Extensive Jest tests were added to `useNavigationBetweenBuildings-Test.ts` to cover route comparison and variant switching before the PR was approved.


## 4) PR #259 — Find the shortest indoor path (US-4.2)
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/259  
**Main reviewers involved:** Lemonada10, MassPaol, DaniK1001, leonlolleonlol.  
**Key issues discussed (architecture / accuracy / user flow):**
- **Indoor vs. Outdoor boundary:** Discussions around preventing outdoor Google Directions from triggering when users are navigating between two rooms inside the *same* building.
- **Coordinate-to-room accuracy:** Code review focused heavily on the new `findRoomAtCoordinate` point-in-polygon algorithm and ensuring it accurately snaps a user's GPS location to a mapped room.
- **Routing accuracy:** Identified that using default polygon centroids for building navigation was inaccurate; refactored the system to prioritize configured building *entrances*.
**How it was resolved:**
- Added an indoor-only navigation flow that suppresses outdoor logic. Validated the point-in-polygon logic with boundaries testing, and merged after confirming entrance-based routing improved overall pathfinding accuracy.


## 5) PR #275 — Underground Tunnel Navigation and Testing Optimizations
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/275  
**Main reviewers involved:** Reuven01, Anthony4044, MassPaol, RyanCheung03.  
**Key issues discussed (data integrity / test reliability):**
- **GeoJSON parsing resilience:** The parser needed to correctly handle new `indoor=corridor` line strings specific to the tunnel network.
- **Testing graph connectivity:** Ensuring the test suite properly validated the presence of corridors, entry points, and junctions so that broken GeoJSON uploads in the future fail the pipeline.
- **Routing preference:** Verifying that the hook actually prefers the tunnel over the outdoor route when applicable (e.g., Hall to EV).
**How it was resolved:**
- Expanded the parser tests to cover line strings and corridors. System-level indoor navigation tests were updated to enforce tunnel routing logic. Merged after the CI pipeline passed the newly added assertions.


---
## ⚠️ Note to the Grading Team Regarding US-4.4 PRs
**Related PRs:** [#260](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/260), [#264](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/264), and [#265](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/265)

Please **do not grade or deduct points** based on the PR history for US-4.4 ("Show indoor points of interest with filter"). 

During the review process, PR #260 was accidentally merged before the review was complete. To correct this, we immediately reverted the merge commit. However, because of how Git handles reverted history, when we tried to open new Pull Requests with the necessary fixes (PR #264 and PR #265), GitHub repeatedly bugged out and claimed there were "no new modifications" to show in the diffs.

After multiple failed attempts to force a clean PR workflow through GitHub, our team adapted by conducting a manual, synchronous code review. We discussed the required fixes, corrected the code locally, and pushed directly to the `feature/ES-4` branch to ensure the feature was integrated properly and met our quality standards. 

We kindly ask that you evaluate our code review practices based on the 5 detailed Pull Requests documented above, as these accurately represent our team's standard review workflow.