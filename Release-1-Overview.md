# Defect Tracking Report – Sprint 2

This report summarizes all defects identified and resolved during Sprint 2. Bugs were tracked using GitHub Issues and labeled with `bug`. Only issues associated with the Sprint 2 milestone are included.

All Sprint 2 bug reports can be accessed using the following GitHub query link:

🔗 Sprint 2 Closed Bugs:  
https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Abug%20milestone%3A%22Sprint%202%22

During Sprint 2, defects primarily related to frontend UI behavior & map interactions. Bugs issues mainly emerged from PRs when code and application review was happening.

This process ensured traceability from defect discovery to resolution, providing transparency and accountability throughout the sprint.


# Code Review Report (Release)

Below are the **top 5 pull requests** in `SOEN-390-MakeSoft/SOEN-390-MakeSoft` that contain the most extensive / in-depth reviews (comments + approvals), including discussions around code quality, maintainability, CI stability, and tooling.


## 1) PR #102 — Integrate Distinguish campus buildings feature  
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/102  
**Main reviewers involved:** Anthony4044, DaniK1001, Lemonada10, menaboulus, MassPaol, RyanCheung03, markantoun0, leonlolleonlol, Reuven01 (requested changes).  
**Key issues discussed (code quality / deliverable readiness):**
- **Documentation asset correctness:** a reviewer requested updating the ERD asset (request to replace `ERD.png`) to ensure the technical documentation matches the current database model.
- **Static analysis feedback:** the PR includes SonarCloud quality gate context and discussion around resolving warnings before final merge.
- **Robustness fixes surfaced during integration:** commits include fixes like improving color handling with a fallback (defensive UI logic) and refactoring based on SonarQube recommendations (removing unused pieces).
**How it was resolved:**
- Updated the ERD image as requested, and addressed SonarQube-driven refactoring and warnings before merge.
- Merged only after multiple approvals and requested changes were handled.


## 2) PR #101 — Implemented Layered Architecture Backend + Building Info Flow  
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/101  
**Main reviewers involved:** DaniK1001, ammarranko (+ Copilot review comments).  
**Key issues discussed (code quality / architecture):**
- **Layered architecture + separation of concerns:** ensured API/Application/Domain/Infrastructure responsibilities are cleanly separated (reducing coupling and improving long-term maintainability).
- **Naming + clarity:** refactors/renames were included for readability and consistency across layers.
- **CI correctness:** the PR temporarily skipped frontend tests in CI due to missing frontend test setup, with a clear note that this should be reverted once tests exist.
- **Testability:** unit tests added for the building information flow to validate core logic.
**How it was resolved:**
- Implemented the refactors + tests, and made the CI change explicit and temporary (documented in the PR description), then merged after approvals.


## 3) PR #99 — User Permission Request + Current Location Map Integration  
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/99  
**Main reviewers involved:** DaniK1001, Lemonada10, MassPaol, RyanCheung03, leonlolleonlol (+ Copilot review comments).  
**Key issues discussed (potential bugs / API usage / test reliability):**
- **Permission handling correctness:** location permission requests + fallback behavior were reviewed to avoid broken flows when permissions are denied or restricted.
- **Testing rigor for async UI:** tests were refactored to use async-safe patterns (e.g., `findByTestId`) to reduce flaky tests.
- **Mocking native modules carefully:** added mocks for map behaviors (e.g., mocking MapView / animation) so unit tests validate logic without relying on native runtime.
- **Consistent test setup:** Jest setup and RN Testing Library matchers configured for better assertions and readability.
**How it was resolved:**
- Strengthened unit tests for permission scenarios + error handling, added proper mocks for map interactions, and merged after multiple approvals.


## 4) PR #113 — Integrate Switch between campuses feature  
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/113  
**Main reviewers involved:** DaniK1001, Lemonada10, markantoun0, ammarranko, Anthony4044 (with additional requested reviewers).  
**Key issues discussed (merge stability / quality gates / regressions):**
- **Branch freshness + merge conflicts:** reviewers flagged issues caused by an outdated branch; conflicts were resolved and re-tested to ensure no hidden regressions.
- **Quality tool warnings:** discussion references resolving SonarQube-related issues on a related branch and carrying the clean solution forward after merges.
- **Test reliability and scope:** unit testing work was merged, reverted (when needed), and then fixed again to stabilize coverage and avoid breaking the pipeline.
**How it was resolved:**
- Conflicts were resolved, SonarQube warnings were addressed to prevent future issues, and the final state was validated by reviewers before merge.


## 5) PR #115 — Integrate full view building information feature  
**Link:** https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/115  
**Main reviewers involved:** DaniK1001, markantoun0 (assignee: VladShteren).  
**Key issues discussed (code quality / correctness / maintainability):**
- **Encapsulation / immutability improvements:** refactors like making fields `final` and removing setters reduce unintended mutation bugs and make the domain model safer.
- **Error handling:** introduced a domain-specific “not found” exception and updated services to use it (clearer failure modes).
- **Input validation:** added validation at controller boundaries to prevent bad inputs from reaching deeper layers.
- **CI pragmatism:** explicitly skipped frontend tests in CI until the frontend test suite is configured (minimizes false-negative pipeline failures while test infra is incomplete).
**How it was resolved:**
- Refactors + exception handling + validation were included as part of the PR commit set, checks passed, and reviewers approved before merge.

## Team involvement confirmation
Across these PRs, reviews and approvals include **multiple distinct team members** (e.g., DaniK1001, Anthony4044, Lemonada10, ammarranko, markantoun0, menaboulus, MassPaol, RyanCheung03, leonlolleonlol, Reuven01), satisfying the requirement that the team participates in code reviews (not just a single reviewer).



---


## Sprint 2 – Refactoring Report

| # | Issue | Refactoring Type | Commit | Reason |
|---|------|------------------|--------|--------|
| 1 | [#105](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/105) | Extract Duplicate Code | [4b7d9be](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/4b7d9beb8d10df3cf094d555f15343118e44c933) | SonarQube detected duplicated code in layout files. Removed unused files and consolidated common patterns to improve maintainability. |
| 2 | [#116](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/116) | Replace Magic Number with Constant | [37cd8de](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/37cd8de7a499772a012eb5c9fb4eed2538528cb7) | Hardcoded values 4 (min polygon points) and 120 (API timeout) in extractLoyola.js lack context. Extracted into named constants for clarity. |
| 3 | [#121](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/121) | Improve Readability / Remove Redundant Logic | [01b0f6f](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122/changes/01b0f6f0b1a217e29ff5b9438e1b6650b9668d21) | Refactored conditional logic and cleaned up redundant code paths to improve readability and reduce cognitive complexity flagged during review. |
| 4 | [#123](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/123) | Cleanup / Remove Dead Code | [d90e0a2](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127/changes/d90e0a218646ae3c546191a6b324490699609665) | Removed unused imports and dead code paths to improve readability and reduce technical debt identified during review. |


