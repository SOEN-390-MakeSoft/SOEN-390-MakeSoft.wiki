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

**`app/`**
- `_layout.tsx`
- `menu.tsx`
- `index.tsx`
- `google-calendar-instructions.tsx`

**app/(tabs)/**
- `Map.tsx`
- `_layout.tsx`

**components/**
- `AccessibleRouteToggle.tsx`
- `BuildingInfoCard.tsx`
- `CalendarModal.tsx`
- `CampusSwitch.tsx`
- `ClassesCalendarRequired.tsx`
- `DirectionButton.tsx`
- `DirectionsModeScreen.tsx`
- `LocationButton.tsx`
- `MapMenu.tsx`
- `MapScreen.tsx`
- `NavigationInputRow.tsx`
- `NavigationMenu.tsx`
- `NavigationScreen.tsx`
- `NextClassModal.tsx`
- `NextClassPanel.tsx`
- `OutdoorPOIInfoCard.tsx`
- `POIMarker.tsx`
- `QuickPickPanel.tsx`
- `RoutePreviewScreen.tsx`
- `SearchBar.tsx`
- `StepInstructionPanel.tsx`

**components/indoor/**
- `FloorSelector.tsx`
- `IndoorMapOverlay.tsx`
- `IndoorStartPromptModal.tsx`
- `PoiInfoBubble.tsx`
- `RoomInfoBubble.tsx`

**components/indoor/renderers**
- `FeatureRendererFactory.ts`
- `PoiFeatureRenderer.tsx`
- `RoomFeatureRenderer.tsx`
- `StairsFeatureRenderer.tsx`
- `VerticalTransportFeatureRenderer.tsx`
- `colorPalette.ts`
- `defaultIndoorFeatureRenderers.ts`
- `featureBuckets.ts`
- `geometry.ts`
- `markers.tsx`
- `renderingRules.ts`

**hooks/**
- `use-color-scheme.web.ts`
- `use-theme-color.ts`
- `useCampusContext.ts`
- `useIndoorNavigation.ts`
- `useIndoorRoomPicker.ts`
- `useMapUI.ts`
- `useNavigationBetweenBuildings.ts`
- `useOutdoorPOI.ts`
- `usePublicCalendar.ts`
- `useSearch.ts`
- `useSelectedBuilding.ts`
- `useUserLocation.ts`

**services/**
- `api.ts`
- `outdoirPOIService.ts`

**services/indoor/**
- `IndoorGraph.ts`
- `buildingRegistry.ts`
- `geoUtils.ts`
- `geojsonParser.ts`
- `pathfinder.ts`
- `roomResolver.ts`

**services/navigation**
- `RoutePlanner.ts`
- `routeUtils.ts`

**services/navigation/strategies**
- `DrivingRouteStrategy.ts`
- `OutdoorWalkingRouteStrategy.ts`
- `ShuttleRouteStrategy.ts`
- `TunnelWalkingRouteStrategy.ts`

**utils/**
- `calendarValidation.ts`
- `colorUtils.ts`
- `indoorCategoryFilter.ts`
- `indoorDiscovery.ts`
- `mapUtils.ts`
- `navigationStepUtils.ts`
- `navigationStyles.ts`
- `onboarding.ts`
- `stringUtils.ts`

These components are tested for:
- Correct rendering
- State updates
- Conditional logic
- User interactions (button presses, input changes)
- Navigation-related behavior

## Components Excluded from Unit Testing

Some components are intentionally excluded from unit testing due to technical or practical constraints, meanwhile some files are still included in unit testing and are still covered but are expected to have lower overall coverage.

**UI/Animation/Input-Heavy Components**
- `components/NavigationInputRow.tsx`
- `components/NavigationMenu.tsx`
- `components/QuickPickPanel.tsx`
- `components/MapScreen.tsx`
- `components/indoor/IndoorMapOverlay.tsx`
- `hooks/useMapUI.ts`
- `hooks/useIndoorRoomPicker.ts`
- `hooks/userPublicCalendar.ts`
- `hooks/useSelectedBuilding.ts`

These files are not severely under-covered, but they still show lower percentages because they contain many presentational branches and conditional rendering paths. The lowest-coverage hooks are either expensive to exercise end-to-end or are commonly mocked by higher-level screen tests.

**Build-Time Scripts and Configuration**
- `scripts/extract.js`
- `scripts/extractLoyola.js`
- `scripts/reset-project.js`
- `scripts/publish-detox-android.js`
- `plugins/withDetoxAndroid.js`

These are build-time and development utility scripts, not runtime application code. They run outside the app process (Node.js scripts for data extraction, project reset, and Detox configuration) and are not part of the Jest test suite's scope.

## Test Coverage & Reporting

This document provides a **high-level overview** of the unit testing strategy only.

For detailed information about:
- Covered files
- Covered functions
- Line, branch, and statement coverage

👉 Refer to the **Jest test coverage report ([[Sprint 6 – Test Code Coverage#frontend-coverage-report]])**, which serves as the authoritative source for verifying the exact functions and code paths covered by tests.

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

👉 Refer to the **JaCoCo coverage report ([[Sprint 6 – Test Code Coverage#backend-coverage-report]])**, which serves as the authoritative source for backend test coverage.

## Summary

* Backend unit tests focus on business logic and data transformation

* Framework-dependent components are excluded from unit testing

* Detailed coverage information is maintained in the coverage report