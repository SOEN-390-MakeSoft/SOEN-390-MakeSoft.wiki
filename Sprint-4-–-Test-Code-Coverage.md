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
<img alt="Backend Coverage Report" src="https://github.com/user-attachments/assets/5e09e55b-44d3-4562-b633-9a72ae80f75c" />

### Lower Coverage Areas and Rationale

No significant missing coverage.

## Frontend Coverage Report
### Metrics
The frontend coverage report measures:

* Statement coverage (percentage of executed statements): **85.07 %**

* Branch coverage (percentage of executed conditional paths): **75.38 %**

* Function coverage (percentage of functions executed): **83.28 %**

* Line coverage (percentage of executed lines): **86.8 %**

The coverage report is generated using Jest and its built-in coverage tooling during frontend test execution.

### Screenshot
<img alt="Frontend Unit Test Coverage" src="https://github.com/user-attachments/assets/6178238c-0a4b-43bb-9ba1-4870dbb2cdd3" />


### Lower Coverage Areas and Rationale
The following sections outline the primary areas of lower test coverage in the frontend codebase and provide a brief rationale for why these areas are not fully covered by unit tests.

* `mobile-app/components`

  In the components, there exists some files with lower coverage (no less than 60% line coverage), such as `NavigationMenu.tsx`, `NavigationInputRow.tsx`, `StepInstructionPanel.tsx`, `QuickPickPanel.tsx`, `DirectionButton.tsx`. These are primarily presentational components that receive props and render UI. There is no internal state logic or side-effect logic within them that would benefit from unit testing. Their behaviour is indirectly covered through MapScreen and NavigationScreen tests.

* `mobile-app/hooks/useSelectedBuilding.ts`

  Lower coverage in this file is mainly due to asynchronous API calls and error-handling branches inside useEffect. Testing all possible success and failure scenarios would require detailed mocking of service responses and lifecycle behavior. Core building selection logic is covered, while rare error paths and cleanup branches are not exhaustively simulated.

* `mobile-app/hooks/useNavigationBetweenBuildings.ts`

  This file contributes significantly to lower branch coverage due to its complexity and size. It coordinates multiple external services (e.g., directions APIs, shuttle data), includes platform-specific logic (iOS vs Android), and contains multiple defensive error-handling branches. Many uncovered branches correspond to rare failure conditions or OS-level behaviors that require extensive mocking and are better validated through integration or end-to-end testing rather than isolated unit tests.

* `mobile-app/hooks/usePublicCalendar.ts`

  Coverage is lower in this file because parts of the hook rely on asynchronous operations such as persistent storage (`expo-secure-store`) and network requests. These external dependencies require additional mocking and setup in Jest, making the hook harder to test directly. As a result, only the core helper logic is currently tested while some hook-specific branches remain uncovered.

Overall, the uncovered portions are primarily related to UI rendering, asynchronous operations, external services, or platform-specific behavior, while the core application logic remains adequately tested.