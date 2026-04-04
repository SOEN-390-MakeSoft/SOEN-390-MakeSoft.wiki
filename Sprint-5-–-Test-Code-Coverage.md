## Overview
This section presents the test code coverage results for the system.
Coverage is reported separately for the backend and frontend.

The coverage values shown are derived from automated tests, including unit-level tests and higher-level automated tests where applicable. Detailed analysis of coverage levels and explanations for lower coverage areas are provided in the subsections below.

## Backend Coverage Report
### Metrics
The backend coverage report measures:

* Class coverage (percentage of classes executed at least once): **100 %**

* Method coverage (percentage of methods executed by tests): **95.4 %**

* Branch coverage (percentage of conditional branches executed): **86.4 %**

* Line coverage (percentage of executable lines executed): **96.7 %**

The coverage report is generated using JaCoCo during backend test execution.

### Screenshot
<img alt="Backend Coverage" src="https://github.com/user-attachments/assets/3bf08f79-9311-4bb5-83ab-ff7edd2986ea" />

### Lower Coverage Areas and Rationale

No significant missing coverage.

## Frontend Coverage Report
### Metrics
The frontend coverage report measures:

* Statement coverage (percentage of executed statements): **80.25 %**

* Branch coverage (percentage of executed conditional paths): **68.58 %**

* Function coverage (percentage of functions executed): **80.52 %**

* Line coverage (percentage of executed lines): **82.31 %**

The coverage report is generated using Jest and its built-in coverage tooling during frontend test execution.

### Screenshot
<img alt="Frontend Coverage" src="https://github.com/user-attachments/assets/0dbdafa7-b1ec-43e0-acdc-c7db466e6469" />


### Lower Coverage Areas and Rationale
The following sections outline the primary areas of lower test coverage in the frontend codebase and provide a brief rationale for why these areas are not fully covered by unit tests.

* `mobile-app/components/MapScreen.tsx`

  This component has lower coverage due to its role as a high-level orchestration layer combining multiple features such as maps, navigation, calendar integration, and indoor routing. Fully covering all branches would require extensive mocking of asynchronous state, map behavior, and multiple hook interactions. Core user flows are tested, while complex UI state combinations and edge cases are not exhaustively simulated.

* `mobile-app/components/NavigationMenu.tsx`

  Coverage is lower because this component is primarily tested indirectly through NavigationScreen, where it is often mocked. As a result, its internal UI state logic (e.g., search filtering, input state, modal behavior) is not fully exercised through dedicated unit tests.

* `mobile-app/components/indoor/IndoorMapOverlay.tsx`

  This file has lower coverage due to its complexity and reliance on native map rendering, including geometry-based drawing, POI handling, and platform-specific behavior. Many uncovered branches relate to visual rendering and edge-case UI states that are costly to simulate and lower risk compared to core functionality.

* `mobile-app/hooks/usePublicCalendar.ts`

  Coverage is lower in this hook because it depends on asynchronous storage, network requests, and calendar parsing logic. These external integrations require significant mocking and setup in tests, so only the core helper logic is directly tested while lifecycle and integration branches remain partially uncovered.

Overall, the remaining gaps are concentrated in integration-heavy UI components and external-dependent hooks, while the core application logic and primary user workflows are adequately covered.