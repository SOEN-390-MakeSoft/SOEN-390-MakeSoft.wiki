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
<img alt="Backend Coverage Report" src="https://github.com/user-attachments/assets/b6ceb575-64a1-42bb-b11b-4cc9d2172fee" />


### Lower Coverage Areas and Rationale

No significant missing coverage.

## Frontend Coverage Report
### Metrics
The frontend coverage report measures:

* Statement coverage (percentage of executed statements): **80.59 %**

* Branch coverage (percentage of executed conditional paths): **69.77 %**

* Function coverage (percentage of functions executed): **79.9 %**

* Line coverage (percentage of executed lines): **82.05 %**

The coverage report is generated using Jest and its built-in coverage tooling during frontend test execution.

### Screenshot
<img alt="Frontend Unit Test Coverage" src="https://github.com/user-attachments/assets/3eda4cfb-4995-4405-bfc3-df5f5402fd73" />

### Lower Coverage Areas and Rationale
Lower coverage in the frontend is primarily driven by a small number of complex hooks that contain asynchronous logic, platform-specific conditions, and defensive branches.

* `mobile-app/hooks/useSearch.ts`

  This hook currently reports very low coverage because it is not tested in isolation using renderHook. Its behavior is indirectly validated through component-level tests that exercise search functionality. Since it primarily manages UI state and simple filtering logic, it does not significantly impact overall application reliability.

* `mobile-app/hooks/useSelectedBuilding.ts`

  Lower coverage in this file is mainly due to asynchronous API calls and error-handling branches inside useEffect. Testing all possible success and failure scenarios would require detailed mocking of service responses and lifecycle behavior. Core building selection logic is covered, while rare error paths and cleanup branches are not exhaustively simulated.

* `mobile-app/hooks/useNavigationBetweenBuildings.ts`

  This file contributes significantly to lower branch coverage due to its complexity and size. It coordinates multiple external services (e.g., directions APIs, shuttle data), includes platform-specific logic (iOS vs Android), and contains multiple defensive error-handling branches. Many uncovered branches correspond to rare failure conditions or OS-level behaviors that require extensive mocking and are better validated through integration or end-to-end testing rather than isolated unit tests.

Overall, lower coverage is concentrated in complex, integration-heavy hooks and defensive safeguards rather than core deterministic business logic. All primary user-facing workflows and critical application behaviors are covered by unit tests.


