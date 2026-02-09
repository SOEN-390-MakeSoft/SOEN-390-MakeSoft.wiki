# Overview
This page describes the unit testing strategy used in the project for both the frontend and backend components. It outlines the tools used for unit testing, identifies the relevant units under test, and explains which components are intentionally excluded from unit testing and why.

# Frontend Unit Testing Strategy

This section describes the unit testing strategy adopted for the **React Native + Expo** mobile application. It outlines the tools used, the scope of unit testing, intentional exclusions, and where to find detailed coverage information.

## Testing Tools

The following tools are used for frontend unit testing:

- **Jest** — primary test runner and assertion framework  
- **React Native Testing Library** (`@testing-library/react-native`) — component rendering and interaction testing  
- **@testing-library/jest-native** — extended matchers for React Native components  

## Unit Testing Scope

Unit tests focus on components that contain **business logic**, **state management**, and **user interaction handling**.

## Files Covered by Unit Tests

**Navigation & Layout**
- `app/(tabs)/_layout.tsx`
- `app/_layout.tsx`

**Screens**
- `app/(tabs)/Map.tsx`
- `app/menu.tsx`
- `app/index.tsx`

**Interactive Components**
- `components/CampusSwitch.tsx`
- `components/MapScreen.tsx`
- `components/SearchBar.tsx`

These components are tested for:
- Correct rendering
- State updates
- Conditional logic
- User interactions (button presses, input changes)
- Navigation-related behavior

## Components Excluded from Unit Testing

Some components are intentionally excluded from unit testing due to technical or practical constraints.

**Animation-Heavy Components**
- `components/parallax-scroll-view.tsx`  
  - Uses `react-native-reanimated`
  - Better validated through snapshot testing or end-to-end (E2E) testing (e.g., Detox or Maestro)

**Platform-Dependent Features**
- `components/haptic-tab.tsx`  
  - Relies on Expo’s haptics API
  - Requires integration testing on physical devices or emulators

**Simple Presentational Wrappers**
- `themed-text.tsx`
- `themed-view.tsx`  
  - Contain minimal logic and primarily wrap built-in React Native components
  - Excluded to avoid low-value tests

## Test Coverage & Reporting

This document provides a **high-level overview** of the unit testing strategy only.

For detailed information about:
- Covered files
- Covered functions
- Line, branch, and statement coverage

👉 Refer to the **[Jest test coverage report](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/wiki/Sprint-2-%E2%80%93-Test-Code-Coverage#frontend-coverage-report)**, which serves as the authoritative source for verifying the exact functions and code paths covered by tests.

## Summary

- Unit tests prioritize logic-heavy and interactive components
- Animation-based and hardware-dependent features are validated using alternative testing strategies
- Detailed function coverage is documented in the test coverage report

# Backend Unit Testing Strategy
This section describes the unit testing strategy adopted for the backend **Spring Boot** application. It outlines the tools used, the scope of unit testing, intentional exclusions, and where to find detailed coverage information.

## Testing Tools

The following tools are used for backend unit testing:

* **JUnit 5** (Jupiter) — primary test framework

* **Mockito** — mocking dependencies to isolate units under test

* **AssertJ** — fluent assertions for improved readability

These tools allow backend components to be tested in isolation without loading the Spring context.

## Unit Testing Scope

Backend unit tests focus on classes that contain business logic and data transformation logic, and that can be tested independently of the framework and infrastructure.

## Components Covered by Unit Tests

**Domain Layer**

* Domain models and value objects (`Building.java`, `BuildingFeatures.java`)

* Business rules and validation logic

**Application Layer**

* Application services (`GetBuildingInfoService.java`)

* Domain exceptions (`BuildingNotFoundException.java`)

**Mapping Logic**

* Entity -> Domain mappers (`BuildingMapper.java`)

* Domain -> DTO mappers (`BuildingResponseMapper.java`)

These units are tested for:

* Correct business behavior

* Validation and error handling

* Mapping correctness

* Edge cases (null inputs, missing data)

## Components Excluded from Unit Testing

**REST Controllers**

* Controllers depend on Spring MVC features such as request mapping, serialization, and validation.

* Testing these components in isolation would primarily test the framework rather than application logic.

* They are validated through system-level API tests instead.

* Example: `BuildingController.java`, `HealthController.java`

**JPA Repositories**

* Repository interfaces are implemented at runtime by Spring Data JPA.

* Unit testing would only validate framework behavior.

* Repository behavior is validated through integration or system tests.

* Example: `BuildingJpaRepository.java`

**Infrastructure Configuration**

* Configuration classes and application bootstrap code contain no business logic.

* Example: `CorsConfig.java`, `AppApplication.java`

## Test Coverage & Reporting

This page provides a high-level overview of backend unit testing only.

For detailed information about:

* Tested classes and methods

* Line, branch, and method coverage

👉 Refer to the **[JaCoCo coverage report](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/wiki/Sprint-2-%E2%80%93-Test-Code-Coverage#backend-coverage-report)**, which serves as the authoritative source for backend test coverage.

## Summary

* Backend unit tests focus on business logic and data transformation

* Framework-dependent components are excluded from unit testing

* Detailed coverage information is maintained in the coverage report