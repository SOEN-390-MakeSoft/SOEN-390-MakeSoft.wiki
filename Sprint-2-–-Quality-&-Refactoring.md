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
SonarQube for IDE initially reported ~42 issues across multiple files (unused variables, redundant assignments, long functions, outdated imports, unsafe operators).  
All 42 IDE-reported issues were addressed in [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118) before merging.

Additional cleanup was performed in:
- [PR #122](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122)  
- [PR #127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)  

Result:
✔ Significant reduction in code smells  
✔ Cleaner architecture  

---

#### Security Vulnerabilities
One security vulnerability was reported by SonarQube during Sprint 2.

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
- Using nullish coalescing (`??`)  
- Removing unused variables  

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

SonarQube for IDE initially reported 42 issues in PR #118, all of which were fixed before merging.

After merging to `main`, SonarCloud reported 28 remaining issues. These are planned to be addressed in future Sprints as part of continuous technical debt reduction.

SonarCloud PR analysis for [PR #118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118) reported:

- Quality Gate: Passed  
- ~13k new lines analyzed  
- 0.5% duplication in new code  
- 0 security hotspots  
- Code coverage unavailable (Community Edition limitation)

These results reflect the post-refactoring baseline of the codebase.

---

### Quality Metrics – Sprint 2 (Baseline)

| Metric | Sprint 2 Value | Notes |
|--------|---------------|-------|
| Size | ~13k new lines | SonarCloud PR #118 |
| Duplication | 0.5% | New-code duplication |
| Documentation / Readability | Improved | PR #118, #122, #127 |
| Complexity | Reduced | SonarQube fixes |
| Technical Debt | Reduced | 42 IDE issues resolved |
| Security Vulnerabilities | 0 | After PR #118 |
| Code Convention Violations | Reduced | PR #118, #127 |
| Remaining Issues on Main | 28 | Planned for future sprints |
| Quality Gate | Passed | SonarCloud |

---

### Sprint 2 Outcome

✔ Duplicate code removed  
✔ Cognitive complexity reduced  
✔ Technical debt decreased  
✔ Code conventions enforced  
✔ One security vulnerability resolved  
✔ Overall readability improved  

These improvements were achieved through structured SonarQube-driven refactoring and quality-focused pull requests ([#118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118), [#122](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122), [#127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)).

---

### Quick Reference Links

**Issues:**
- [#105](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/105)
- [#116](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/116)
- [#121](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/121)
- [#123](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/123)

**Pull Requests:**
- [#118](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/118)
- [#122](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/122)
- [#127](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/127)

**Commits:**
- [4b7d9be](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/4b7d9beb8d10df3cf094d555f15343118e44c933)
- [f35947f](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/f35947f045d51e3a8d6cde7856b64c9a9a314411)
