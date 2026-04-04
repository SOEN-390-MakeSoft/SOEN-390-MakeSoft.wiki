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
<img alt="Backend Coverage" src="https://github.com/user-attachments/assets/84660d5c-86d6-4594-b8e3-418b1af8e40a" />

### Lower Coverage Areas and Rationale

No significant missing coverage.

## Frontend Coverage Report
### Metrics
The frontend coverage report measures:

* Statement coverage (percentage of executed statements): **82.41 %**

* Branch coverage (percentage of executed conditional paths): **70.76 %**

* Function coverage (percentage of functions executed): **84.08 %**

* Line coverage (percentage of executed lines): **84.31 %**

The coverage report is generated using Jest and its built-in coverage tooling during frontend test execution.

### Screenshot
<img alt="Frontend Coverage" src="https://github.com/user-attachments/assets/be2b04ff-103f-47fc-96ad-19ad253bec5e" />


### Lower Coverage Areas and Rationale
The following sections outline the primary areas of lower test coverage in the frontend codebase and provide a brief rationale for why these areas are not fully covered by unit tests.

* `mobile-app/components/MapScreen.tsx`

  This component has lower coverage due to its role as a high-level orchestration layer combining multiple features such as maps, navigation, calendar integration, and indoor routing. Fully covering all branches would require extensive mocking of asynchronous state, map behavior, and multiple hook interactions. Core user flows are tested, while complex UI state combinations and edge cases are not exhaustively simulated.

* `mobile-app/components/NavigationMenu.tsx`

  Coverage is lower because this component is primarily tested indirectly through NavigationScreen, where it is often mocked. As a result, its internal UI state logic (e.g., search filtering, input state, modal behavior) is not fully exercised through dedicated unit tests.

* `mobile-app/components/QuickPickPanel.tsx`

  This component has lower coverage due to animation logic, gesture handling, and layout-driven behavior. These UI interactions require more complex setup to simulate in unit tests, so only the main user-visible flows are covered while animation and edge-case states are not exhaustively tested.

* `mobile-app/hooks/usePublicCalendar.ts`

  Coverage is lower in this hook because it depends on asynchronous storage, network requests, and calendar parsing logic. These external integrations require significant mocking and setup in tests, so only the core helper logic is directly tested while lifecycle and integration branches remain partially uncovered.

Overall, the remaining gaps are concentrated in integration-heavy UI components and external-dependent hooks, while the core application logic and primary user workflows are adequately covered.