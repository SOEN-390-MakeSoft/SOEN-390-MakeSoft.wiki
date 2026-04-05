## Quality Measurements - Release 3

At the end of Sprint 6, we measured and improved the following quality metrics using SonarCloud (main branch) and SonarQube for IDE (feature branches and pull requests).

This sprint started from a Sonar snapshot of 115 open issues and focused on resolving them through targeted refactoring and standards cleanup.

Due to SonarCloud Community Edition limitations (analysis only on the main branch), we adopted a hybrid strategy:

- SonarCloud tracks overall project quality after merges to main
- SonarQube for IDE is used locally during development and PRs
- Major and repeated issue types are fixed before merging
- Improvements are validated once changes reach main

This workflow allowed continuous quality control while respecting tooling constraints.

---

### Metrics

#### Size
- Current SonarCloud size metric (NCLOC): 30,581.
- Sprint work primarily focused on quality remediation and refactoring, not feature-driven size expansion.

Result:
✔ Size remained controlled during quality cleanup

---

#### Duplication
- SonarCloud currently reports 0.2% duplicated lines density.
- Duplicated and redundant logic paths were simplified during cleanup (especially in UI and utility flows).

Addressed in:
- [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333)
- [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334)

Result:
✔ Low duplication level maintained
✔ Improved maintainability

---

#### Documentation / Readability
Improved through:
- Removal of dead code and unused assignments/imports
- Simplified conditional logic and nested branches
- Extraction of helper functions for clearer intent
- Standardized patterns across components, services, tests, and scripts

Addressed in:
- [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333)
- [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334)

Result:
✔ Clearer intent
✔ Easier maintenance and onboarding

---

#### Complexity
Baseline included 10 critical cognitive-complexity findings (rule type typescript:S3776), concentrated in indoor/navigation and map logic.

Actions taken:
- Refactored deeply nested logic
- Split and extracted large function blocks into helpers
- Simplified nested conditionals and ternary-heavy branches

Main complexity hotspots addressed in:
- mobile-app/services/indoor/IndoorGraph.ts
- mobile-app/services/indoor/geojsonParser.ts
- mobile-app/services/indoor/pathfinder.ts
- mobile-app/components/MapScreen.tsx

Addressed in:
- [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333)
- [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334)

Result:
✔ Critical complexity findings resolved
✔ Improved readability and maintainability

---

#### Technical Debt
Sprint baseline snapshot:
- 115 open issues
- 599 minutes estimated debt

Current snapshot:
- 0 open issues
- 0 minutes estimated debt

Addressed in:
- [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333)
- [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334)

Result:
✔ 115 issues resolved
✔ Technical debt reduced from 599 minutes to 0

---

#### Security Vulnerabilities
Current SonarCloud project measures report:
- Vulnerabilities: 0
- Security Hotspots: 0
- Security Rating: A (1.0)

Addressed in:
- [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334)

Result:
✔ No open vulnerabilities
✔ No open security hotspots

---

#### Code Convention Violations
Multiple convention and modernization issue types were corrected, including:
- Prefer globalThis over global in tests
- Prefer replaceAll over replace where applicable
- Prefer RegExp.exec over String.match where applicable
- Prefer node:fs / node:path imports in Node scripts
- Marking component props as Readonly
- Removing unused variables/imports and redundant branches

Addressed in:
- [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333)
- [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334)

Result:
✔ Improved consistency
✔ Better TypeScript/JavaScript standards compliance

---

### Actions Taken to Improve Metrics

| Area | Related Issues / PRs |
|------|----------------------|
| Complexity Reduction | [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333), [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334) |
| Readability / Logic Cleanup | [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333), [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334) |
| Code Convention Modernization | [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333), [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334) |
| Test Consistency Cleanup | [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334) |
| Scripts / Config Cleanup | [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334) |

All refactoring actions are documented in the Sprint 6 SonarQube cleanup pull request.

---

### Metric Tracking Strategy

Because SonarCloud Community only supports analysis on the main branch, metric tracking was handled as follows:

1. Capture SonarCloud baseline snapshot on main (115 open issues)
2. Use SonarQube for IDE during PR development
3. Resolve major/critical and repeated issue types before merge
4. Re-check SonarCloud on main after refactoring merge

SonarCloud status for [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334) reported:

- Quality Gate: Passed
- SonarCloud Code Analysis: Success

Post-cleanup SonarCloud snapshot reports 0 open issues.

---

### Quality Metrics - Sprint 6 (Baseline to Current)

| Metric | Sprint 6 Value | Notes |
|--------|---------------|-------|
| Size | 30,581 NCLOC | SonarCloud latest measure |
| Duplication | 0.2% | Duplicated lines density |
| Documentation / Readability | Improved | Large refactoring cleanup in PR #334 |
| Complexity | Reduced | 10 critical complexity findings resolved |
| Technical Debt | 599 min -> 0 min | Sonar issue debt estimate |
| Vulnerabilities | 0 | SonarCloud latest measure |
| Security Hotspots | 0 | SonarCloud latest measure |
| Code Convention Violations | Resolved in cleanup pass | PR #334 standardization work |
| Open Issues | 115 -> 0 | Sonar issue snapshot comparison |
| Quality Gate | Passed | SonarCloud PR analysis |

---

### Sprint 6 Outcome

✔ 115 open Sonar issues resolved
✔ Technical debt reduced to zero
✔ Critical complexity findings removed
✔ Code conventions and modernization rules enforced
✔ No open vulnerabilities or security hotspots
✔ Overall readability and maintainability improved

These improvements were achieved through structured SonarQube-driven refactoring in [Issue #333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333) and [PR #334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334).

---

### Quick Reference Links

**Issue:**
- [#333](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/333)

**Pull Request:**
- [#334](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/334)

**Key Sonar Cleanup Commits in PR #334:**
- [ba06eca](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/ba06eca)
- [705922d](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/705922d)
- [ea4b2a0](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/ea4b2a0)
- [d3dc30d](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/d3dc30d)
- [7637c9d](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/7637c9d)
- [a0f7a70](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/a0f7a70)
- [d4f025c](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/d4f025c)


---
### Appendix: PR #334 Commits

| SHA | Message | Author | Date | Additions | Deletions | Total Changes |
|-----|---------|--------|------|-----------|-----------|---------------|
| `d4f025c` | chore: normalize inspect_geo script | Vladimir Shterenkiker | 2026-04-02T21:00:20Z | 0 | 0 | 0 |
| `a0f7a70` | chore: update scripts and app config | Vladimir Shterenkiker | 2026-04-02T21:01:13Z | 30 | 48 | 78 |
| `ba06eca` | refactor: update string and map utils | Vladimir Shterenkiker | 2026-04-02T21:01:24Z | 24 | 24 | 48 |
| `705922d` | refactor: tidy outdoor POI service and tests | Vladimir Shterenkiker | 2026-04-02T21:01:41Z | 15 | 15 | 30 |
| `ea4b2a0` | refactor: improve calendar modal and hooks | Vladimir Shterenkiker | 2026-04-02T21:01:53Z | 16 | 16 | 32 |
| `d3dc30d` | refactor: make small component props readonly | Vladimir Shterenkiker | 2026-04-02T21:02:08Z | 12 | 11 | 23 |
| `7637c9d` | refactor: simplify map and quick pick UI | Vladimir Shterenkiker | 2026-04-02T21:02:19Z | 137 | 132 | 269 |
| `9fff5bd` | refactor: clean up next class modal | Vladimir Shterenkiker | 2026-04-02T21:02:29Z | 72 | 73 | 145 |
| `0237152` | refactor: simplify indoor services | Vladimir Shterenkiker | 2026-04-02T21:02:41Z | 546 | 386 | 932 |
| `77c7c05` | chore: tidy tests and e2e | Vladimir Shterenkiker | 2026-04-02T21:02:56Z | 11 | 10 | 21 |
| `012b862` | fix: handle indoor navigation errors | Vladimir Shterenkiker | 2026-04-02T21:04:19Z | 3 | 5 | 8 |
| `2fbc60e` | test: stabilize calendar validation and modal tests | Vladimir Shterenkiker | 2026-04-02T21:11:28Z | 32 | 7 | 39 |
| `63b262b` | test: avoid loading .env in test profile | Vladimir Shterenkiker | 2026-04-02T21:13:41Z | 7 | 3 | 10 |
| `6e5dd9e` | Fix system tests to use H2 datasource | Vladimir Shterenkiker | 2026-04-02T21:20:28Z | 27 | 0 | 27 |
| `b6f7751` | Add local SonarQube scanner config | Vladimir Shterenkiker | 2026-04-02T21:29:17Z | 12 | 0 | 12 |
| `880fd8a` | update | Vladimir Shterenkiker | 2026-04-02T21:39:01Z | 0 | 12 | 12 |
| `4786711` | Fix SonarCloud findings in mobile app | Vladimir Shterenkiker | 2026-04-02T21:44:20Z | 95 | 63 | 158 |
| `230e7e2` | Reduce geojson parser complexity | Vladimir Shterenkiker | 2026-04-02T21:46:58Z | 29 | 13 | 42 |
| `228f4a8` | Avoid regex backtracking in MapScreen | Vladimir Shterenkiker | 2026-04-02T21:50:51Z | 11 | 2 | 13 |
| `783d2bc` | Avoid regex backtracking in location parsing | Vladimir Shterenkiker | 2026-04-02T21:58:59Z | 51 | 6 | 57 |
| `24d24d0` | Avoid regex backtracking in resolve rows | Vladimir Shterenkiker | 2026-04-02T22:05:15Z | 33 | 23 | 56 |
| `3810539` | Replace regex code check in resolve rows | Vladimir Shterenkiker | 2026-04-02T22:05:38Z | 2 | 2 | 4 |
