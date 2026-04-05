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

| Commit | Message | Description of Changes |
|---|---|---|
| [`d4f025c`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/d4f025c3ce4cca1fc1eea97d5ce8f2f06d47779e) | chore: normalize inspect_geo script | Updated script to use node:fs, Number.parseInt, and optional chaining. |
| [`a0f7a70`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/a0f7a707356b0023d939013d60f204a4be7fe0bd) | chore: update scripts and app config | Restructured functions in extractLoyola.js, added optional chaining in extract.js, fixed node:fs module imports in reset-project.js. |
| [`ba06eca`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/ba06eca0546ef5cf2768ce83b885105f273d6d1c) | refactor: update string and map utils | Replaced replace() with replaceAll(), match() with RegExp.exec(), and added safe array length/null checks. |
| [`705922d`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/705922d6d09637659c5f1e9ba227f8cc17f93bac) | refactor: tidy outdoor POI service and tests | Replaced global with globalThis in tests, stripped zero-fractions in numbers, and swapped replace() for replaceAll() in POI string formatting. |
| [`ea4b2a0`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/ea4b2a07903e1ee3f5d32a5ba9909f0c29138754) | refactor: improve calendar modal and hooks | Removed unused handleCopy assignment and Alert imports, updated RegExp.exec() for regex calendar URL matching, and streamlined JSX rendering logic. |
| [`d3dc30d`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/d3dc30d86a239a9febd0b98f371ac6ebf05b76ab) | refactor: make small component props readonly | Updated functional component props interfaces to be Readonly (e.g. CampusSwitch, LocationButton, POIMarker). |
| [`7637c9d`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/7637c9d4e5bd6cc96c5730253c5bdc19228b58bc) | refactor: simplify map and quick pick UI | Substantially reduced cognitive complexity in MapScreen by breaking out parseHoursMinutes. Cleaned up nested ternaries in NavigationScreen and simplified QuickPickPanel. |
| [`9fff5bd`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/9fff5bde5f2dcf691c397dcb2bb99b7efe66b1de) | refactor: clean up next class modal | Extracted UI rendering logic out of nested ternaries, converted regex calls to RegExp.exec(), and removed redundant React assignment in test. |
| [`0237152`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/02371520a9d80081f23c33f1f4e6286f13995f82) | refactor: simplify indoor services | Split complex loops inside IndoorGraph, geojsonParser, and pathfinder into focused helper methods to eliminate critical cognitive complexity issues. Adopted .at(-1). |
| [`77c7c05`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/77c7c0525c503fe0fac4b9d34ebb7805a6a95abe) | chore: tidy tests and e2e | Purged unused imports in test suites. Migrated fs and path to node:fs/node:path. Replaced global with globalThis in E2E setup. |
| [`012b862`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/012b862ee4bb916dbc7976b937304b9553af142c) | fix: handle indoor navigation errors | Handled exceptions properly inside useIndoorNavigation.ts instead of ignoring the catch block payload. |
| [`2fbc60e`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/2fbc60e490f70e15b26f5211a1d64d40ec30287c) | test: stabilize calendar validation and modal tests | Added setup/teardown logic for environment variables to test suites and resolved the pending TODO item in CalendarModal.tsx. |
| [`63b262b`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/63b262bc512404168ba73c145ad180e6fd1a2a5c) | test: avoid loading .env in test profile | Modified application.yml logic in the backend to cleanly bypass .env imports during test profile execution. |
| [`6e5dd9e`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/6e5dd9e77762071e418a877d2e0cfba4eb75f864) | Fix system tests to use H2 datasource | Bound proper embedded H2 @TestPropertySource settings into backend system test classes. |
| [`b6f7751`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/b6f77515d472eabc176dd2e98e5f96db2beb4324) | Add local SonarQube scanner config | Added sonar-project.properties locally for standardizing local checks. |
| [`880fd8a`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/880fd8aaf3627f39e47345e838d5e9f8b2020e37) | update | Removed local sonar-project.properties. |
| [`4786711`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/47867114f4762aae79636ec63afaf8db6ad779d4) | Fix SonarCloud findings in mobile app | Addressed remaining replaceAll patterns containing regex literals, extracted building functions in extractLoyola.js, and continued reducing geojsonParser.ts complexity. |
| [`230e7e2`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/230e7e27aa891b557314fb34ba071cd3ede98050) | Reduce geojson parser complexity | Abstracted isPointRoom and applyCentroidMatches helpers to finalize pushing cognitive complexity below threshold in geojsonParser.ts. |
| [`228f4a8`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/228f4a8cd98c00ad0fe7a8b2675244017a84d0db) | Avoid regex backtracking in MapScreen | Rewrote room query cleaning with stripTrailingPunctuation to completely avoid using computationally heavy regex replacements for trailing commas/punctuation. |
| [`783d2bc`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/783d2bc1a4ca61dfd2f72d4d26cb1748c22fd1f5) | Avoid regex backtracking in location parsing | Wrote manual tokenizeWhitespace and stripRoomPrefix string splitting in stringUtils.ts to evade regex backtracking warnings for location strings. |
| [`24d24d0`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/24d24d0acb53db5d52131b84c2b846a6b5ef2fbd) | Avoid regex backtracking in resolve rows | Modified buildResolveRows string parsers to use manual indexOf and lastIndexOf rather than nested regex capturing groups. |
| [`3810539`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/38105399fecffd4b0d7529baafe205e223376eb3) | Replace regex code check in resolve rows | Completely removed regex matching for alphabetic strings, switching to .toUpperCase() and length boundaries. |