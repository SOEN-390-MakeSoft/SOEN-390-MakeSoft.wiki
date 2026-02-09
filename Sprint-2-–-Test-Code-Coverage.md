## Overview
This section presents the test code coverage results for the system.
Coverage is reported separately for the backend and frontend.

The coverage values shown are derived from automated tests, including unit-level tests and higher-level automated tests where applicable. Detailed analysis of coverage levels and explanations for lower coverage areas are provided in the subsections below.

## Backend Coverage Report
### Metrics
The backend coverage report measures:

* Class coverage – percentage of classes executed at least once

* Method coverage – percentage of methods executed by tests

* Branch coverage – percentage of conditional branches executed

* Line coverage – percentage of executable lines executed

The coverage report is generated using JaCoCo during backend test execution.

### Screenshot
<img  alt="Backend coverage report" src="https://github.com/user-attachments/assets/8e520cd5-abfd-4ec4-83dc-b06303cf8132" />

### Lower Coverage Areas and Rationale

The small drop in backend method coverage comes from unused overloads in `BuildingNotFoundException`. Only the primary constructor is currently exercised by the application and tests. The additional constructors (custom message / message + cause) are kept for future extensibility and improved debugging, but are not called in the current code paths, so they appear as uncovered in the coverage report.

## Frontend Coverage Report
### Metrics
The frontend coverage report measures:

* Statement coverage – percentage of executed statements

* Branch coverage – percentage of executed conditional paths

* Function coverage – percentage of functions executed

* Line coverage – percentage of executed lines
The coverage report is generated using Jest and its built-in coverage tooling during frontend test execution.

### Screenshot
<img alt="Frontend Coverage Report" src="https://github.com/user-attachments/assets/b0957e52-a742-43a5-97a4-a5fd78f0e948" />

### Lower Coverage Areas and Rationale
Lower coverage in the frontend is expected and justified due to the nature of certain files and components.

* `mobile-app/components`
  
  All missing coverage in this folder comes from `mobile-app/components/MapScreen.tsx`. A large portion of the untested code is related to disabled search functionality, which will be enabled in a future release and therefore does not require testing yet. The remaining uncovered code consists of animation logic and defensive edge cases that are difficult to trigger reliably in automated tests. All user-facing functionality of the component is covered, while non-critical paths are intentionally not tested.
* `mobile-app/context/`

  Files in this folder (settings.tsx) include defensive error boundaries that throw errors only when hooks are misused by developers. These scenarios are avoided by design, do not represent valid runtime behavior, and therefore are not exercised by tests.

* `mobile-app/hooks/`

  Hooks and platform-specific files include re-exports or web-only implementations that are not executed in the mobile test environment. These files contain little or no application logic and therefore have expected low or zero coverage.

* `mobile-app/data/`, configuration files, and type declaration files

  Static data, configuration, and type declaration files contain no executable logic. These files are validated through usage in tested components or by the TypeScript compiler and are not meaningful targets for unit or system tests.

Overall, the frontend tests focus on user-visible behavior and critical application flows, rather than achieving 100% coverage on configuration, static data, or platform-specific code. This results in lower numeric coverage while maintaining high test quality and practical value.
