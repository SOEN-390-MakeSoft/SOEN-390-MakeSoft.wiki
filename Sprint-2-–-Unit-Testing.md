## Frontend Unit Testing Strategy

This document describes the unit testing strategy adopted for the **React Native + Expo** mobile application. It outlines the tools used, the scope of unit testing, intentional exclusions, and where to find detailed coverage information.

---

### Testing Tools

The following tools are used for frontend unit testing:

- **Jest** — primary test runner and assertion framework  
- **React Native Testing Library** (`@testing-library/react-native`) — component rendering and interaction testing  
- **@testing-library/jest-native** — extended matchers for React Native components  

---

### Unit Testing Scope

Unit tests focus on components that contain **business logic**, **state management**, and **user interaction handling**.

#### Files Covered by Unit Tests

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

---

### Components Excluded from Unit Testing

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

---

### Test Coverage & Reporting

This document provides a **high-level overview** of the unit testing strategy only.

For detailed information about:
- Covered files
- Covered functions
- Line, branch, and statement coverage

👉 Refer to the **Jest test coverage report**, which serves as the authoritative source for verifying the exact functions and code paths covered by tests.

---

### Summary

- Unit tests prioritize logic-heavy and interactive components
- Animation-based and hardware-dependent features are validated using alternative testing strategies
- Detailed function coverage is documented in the test coverage report
