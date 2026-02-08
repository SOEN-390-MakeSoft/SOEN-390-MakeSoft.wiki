## Quality Measurements – Sprint 2

At the end of Sprint 2, we measured and improved the following quality metrics using SonarCloud (main branch) and SonarQube for IDE (feature branches and pull requests).

Due to SonarCloud Community Edition limitations (analysis only on the main branch), we adopted a hybrid strategy:

- SonarCloud tracks overall project quality after merges to `main`
- SonarQube for IDE is used locally during development and PRs
- Major issues are fixed before merging
- Improvements are validated once changes reach `main`

This workflow allowed continuous quality control while respecting tooling constraints.

---

### Metrics

#### Size
- Moderate increase due to feature development and test additions.
- Unused files and imports were removed to avoid unnecessary growth.

---

#### Duplication
- SonarQube detected duplicated layout logic.
- Common patterns were consolidated and redundant files removed.

Addressed in:
- [Issue #105](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/105) ([commit `4b7d9be`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/4b7d9beb8d10df3cf094d555f15343118e44c933))

Result:
✔ Reduced duplication  
✔ Improved maintainability  

---

#### Documentation / Readability
Improved through:
- Removal of dead code
- Simplified conditional logic
- Replacing magic numbers with named constants
- Cleanup of redundant code paths

Addressed in:
- [Issue #116](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/116)
- [Issue #121](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/121) ([PR #122](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122))
- [Issue #123](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/123) ([PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127))

Result:
✔ Clearer intent  
✔ Easier onboarding for contributors  

---

#### Complexity
SonarQube for IDE reported high cognitive complexity (notably in `extract.js` and `extractLoyola.js`).

Actions taken:
- Refactored deeply nested logic
- Split large functions
- Simplified ternary expressions

Addressed in:
- [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118)
- [PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)

Result:
✔ Reduced cognitive complexity  
✔ Improved readability  

---

#### Technical Debt
SonarQube for IDE initially reported ~42 issues across ~15 files, mainly:
- unused variables
- redundant assignments
- long functions
- outdated Node imports
- unsafe operators

Technical debt was actively reduced in:
- [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118)
- [PR #122](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122)
- [PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)

Result:
✔ Significant reduction in code smells  
✔ Cleaner architecture  

---

#### Security Vulnerabilities
One security vulnerability was reported by SonarQube during Sprint 2 related to unsafe handling in application logic.

Fixed in:
- [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118) ([commit `f35947f`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/f35947f045d51e3a8d6cde7856b64c9a9a314411))

After this fix:
✔ No remaining security hotspots  
✔ No taint vulnerabilities  

---

#### Code Convention Violations
Multiple violations were corrected, including:
- Prefer `node:fs` over `fs`
- Prefer `replaceAll` over `replace`
- Marking props as readonly
- Using nullish coalescing (`??`) instead of logical OR
- Removing unused variables and assignments

Addressed in:
- [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118)
- [PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)

Result:
✔ Improved consistency  
✔ Better TypeScript compliance  

---

### Actions Taken to Improve Metrics

| Area | Related Issues / PRs |
|------|----------------------|
| Duplicate Code | [Issue #105](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/105) |
| Magic Numbers | [Issue #116](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/116) |
| Readability / Logic Cleanup | [Issue #121](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/121) ([PR #122](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122)) |
| Dead Code Removal | [Issue #123](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/123) ([PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)) |
| Cognitive Complexity | [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118), [PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127) |
| Security Vulnerability | [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118) ([commit f35947f](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/f35947f045d51e3a8d6cde7856b64c9a9a314411)) |

All refactoring actions are documented in the Sprint 2 Refactoring Report.

---

### Metric Tracking Strategy

Because SonarCloud Community only supports analysis on the main branch, metric tracking was handled as follows:

1. Capture SonarCloud results after merges to `main`
2. Use SonarQube for IDE during PR development
3. Fix major issues before merge
4. Re-check `main` after refactoring PRs

At the end of Sprint 2, SonarQube reported approximately:

- ~15 files affected by quality issues
- ~42 total issues (primarily code smells and convention violations)
- 0 remaining security vulnerabilities after fixes
- Reduced duplicated blocks following [Issue #105](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/105)
- Lower cognitive complexity in utility files after [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118) and [PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)
- Decreased technical debt through removal of dead code and redundant logic
- Improved code convention compliance after [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118) and [PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)


These values provide the basis for future quality evolution charts as more Sprints are completed.

---

### Sprint 2 Outcome

✔ Duplicate code removed  
✔ Cognitive complexity reduced  
✔ Technical debt decreased  
✔ Code conventions enforced  
✔ One security vulnerability resolved  
✔ Overall readability improved  

These improvements were achieved through structured SonarQube-driven refactoring and dedicated quality pull requests ([#118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118), [#122](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122), [#127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)).

---

### Quick Reference Links

**Issues:**
- [#105 - Fix duplicated code in layout files](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/105)
- [#116 - Fix magical number issue](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/116)
- [#121 - Refactor MapScreen test file](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/121)
- [#123 - Apply SonarQube refactoring suggestions](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/123)

**Pull Requests:**
- [#118 - Integrate full Feature 1 (view campus map + show user location)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118)
- [#122 - Enhance System Reliability With Robust Health Checks](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122)
- [#127 - Refactored code based on SONARQUBE report](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)

**Commits:**
- [4b7d9be - Corrected refactoring (Fixing #105)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/4b7d9beb8d10df3cf094d555f15343118e44c933)
- [f35947f - Security fix (http -> https)](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/f35947f045d51e3a8d6cde7856b64c9a9a314411)