# Code Review Report (Release 2 — Sprint 3 & Sprint 4)

Below are the **top 5 pull requests** in `SOEN-390-MakeSoft/SOEN-390-MakeSoft` from **Release 2 (Sprint 3 + Sprint 4)** that contain the most extensive / in-depth reviews (comments + approvals), including discussions around code quality, architecture, CI stability, and testing.


## 1) PR #168 — US-2.3 completed T-2.3.1 and T-2.3.2
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/168  
**Sprint:** Sprint 3 | **Comments:** 16  
**Main reviewers involved:** markantoun0, DaniK1001, ammarranko, menaboulus, leonlolleonlol, Reuven01, Anthony4044.  
**Key issues discussed (code quality / deliverable readiness):**
- **Transport mode correctness:** Reviewers validated that walking and driving modes correctly trigger distinct route renderings (dotted vs. solid polylines) and confirmed ETA accuracy improvements via `departure_time=now`.
- **Merge stability / branch freshness:** The PR was flagged for being behind the base branch, leading to a revert-and-remerge cycle (see PR #171) to cleanly resolve conflicts before final merge.
- **Test coverage for navigation steps:** Reviewers requested dedicated test coverage for the step-by-step directions feature, resulting in a follow-up PR (#164) specifically for those tests.
- **CI config:** Discussion around keeping the `.env.example` files accurate and not leaking secrets into the pipeline.

**How it was resolved:**
- Conflict resolution was handled in a dedicated revert PR (#171), and the clean branch was merged after re-review.
- Follow-up test PR (#164) was created to address coverage gaps raised during review.
- Merged after multiple approvals with all requested changes addressed.


## 2) PR #161 — User story/US-2.1 (navigation utilities + test suite)
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/161  
**Sprint:** Sprint 3 | **Comments:** 13  
**Main reviewers involved:** DaniK1001, ammarranko, markantoun0, Anthony4044, RyanCheung03, Lemonada10, menaboulus.  
**Key issues discussed (code quality / test rigor):**
- **Test isolation and mocking:** Reviewers flagged that some `MapScreen` tests relied on real hook behavior; mock boundaries were tightened to ensure unit tests validated logic independently.
- **Test completeness for utility functions:** Reviewers requested broader coverage for `mapUtils` (centroid, point-in-polygon, distance, coordinate comparison), leading to additions of several test cases.
- **`useNavigationBetweenBuildings` hook coverage:** Error state handling (same origin, missing coordinates) was highlighted as undertested and addressed in follow-up commits.
- **SearchBar test updates:** Updated props and clear-button functionality needed test alignment, which was flagged and fixed during review.

**How it was resolved:**
- Mock boundaries were refined, additional utility tests were added, and the PR was re-reviewed before merge.
- Navigation error handling was also covered by a follow-up PR (#157).


## 3) PR #182 — Integrating Full Outdoor Navigation Feature (ES-2 End of Iteration Merge)
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/182  
**Sprint:** Sprint 3 | **Comments:** 9  
**Main reviewers involved:** DaniK1001, ammarranko, markantoun0, Lemonada10, RyanCheung03, menaboulus, VladShteren.  
**Key issues discussed (integration correctness / completeness):**
- **Cross-campus routing correctness:** Reviewers validated the `isCrossCampusRoute()` bounding-box logic and confirmed that shuttle segment rendering (dashed blue for walking, solid red for shuttle) was consistent across the map.
- **Backend port change (8080 → 8081):** The port change was flagged as needing confirmation that all frontend API calls, `.env.example` files, and CI configurations were updated consistently.
- **Shuttle time API contract:** Reviewers verified that the `GET /api/shuttle/next` endpoint returned the correct shape and handled weekends/edge cases before the iteration merge was approved.
- **Testing breadth:** The large scope of the PR (shuttle, route preview, transport modes, utilities) was reviewed for coverage completeness across all new code paths.

**How it was resolved:**
- Port references and env examples were updated across the codebase, shuttle edge cases were verified via `GetNextShuttleServiceTest`, and the PR was merged after the team confirmed all sub-PRs had been reviewed individually.


## 4) PR #219 — Google Calendar Integration (US-3.1)
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/219  
**Sprint:** Sprint 4 | **Comments:** 6  
**Main reviewers involved:** ammarranko, markantoun0, DaniK1001, Reuven01, menaboulus.  
**Key issues discussed (architecture / auth approach / testability):**
- **OAuth workaround justification:** A key discussion centred on the decision to use the Google Calendar iCal secret URL instead of OAuth 2.0, due to Expo's `exp://` redirect URI being rejected by Google. Reviewers confirmed the TA-approved workaround was documented and understood by the team.
- **Secure storage usage:** The use of `expo-secure-store` for persisting the iCal URL was reviewed for correctness and the `app.json` plugin registration was validated.
- **CalendarModal state management:** Reviewers flagged loading/error/empty state handling in `CalendarModal.tsx` and confirmed all states were covered by the new test suite.
- **SearchBar logo press coupling:** The decision to trigger the calendar modal via the Concordia logo in the search bar was discussed for discoverability and UX consistency.

**How it was resolved:**
- The OAuth limitation was clearly documented in the PR description, the `expo-secure-store` integration was confirmed correct, and comprehensive `CalendarModal` tests were added before merge.


## 5) PR #221 — Live Directions from GPS Location (Task-4.2)
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/221  
**Sprint:** Sprint 4 | **Comments:** 9  
**Main reviewers involved:** DaniK1001, ammarranko, markantoun0, menaboulus, RyanCheung03, Anthony4044.  
**Key issues discussed (correctness / platform / API rate limiting):**
- **Off-route threshold justification:** The 30-metre rerouting threshold was discussed at length — reviewers asked about the rationale relative to GPS jitter (±5–15 m) and pavement width, and the author explained the intentional tolerance to prevent false positives.
- **API rate limiting strategy:** The 15-second cooldown on rerouting requests was reviewed for robustness, with discussion around whether the timestamp ref approach would survive component re-renders.
- **iOS testing gap:** The author disclosed that live GPS simulation was only verified on Android (via emulator), and reviewers were asked to confirm iOS behavior via Xcode — this was flagged and tracked as a known limitation.
- **GPS update frequency:** The 5-metre / 3-second update cadence was reviewed for battery impact and responsiveness tradeoffs.

**How it was resolved:**
- The threshold and cooldown logic were accepted with documented rationale, the iOS gap was acknowledged as a known limitation pending Xcode testing, and the PR was merged after team approval.


## Team involvement confirmation
Across these Release 2 PRs, reviews and approvals include **multiple distinct team members** (DaniK1001, ammarranko, markantoun0, menaboulus, Reuven01, Anthony4044, Lemonada10, RyanCheung03, leonlolleonlol, VladShteren), satisfying the requirement that the team participates actively in code reviews — not just a single reviewer.