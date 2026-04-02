# Frontend & External Service Technology Decisions

## React Native Maps (react-native-maps)

**Purpose:** Used to render interactive maps inside the mobile app. Supports Google Maps visualization, drawing polygons (campus buildings), and adding markers (points of interest).  
**Pros:** Widely used and considered an industry standard for mapping in React Native. Supports Google Maps rendering and typical map features (markers, overlays, polygons). Good cross-platform support for iOS and Android. Extensive documentation and community support.  
**Cons / Risks:** Requires platform-specific setup and configuration. Depends on Google Maps services → potential quota/cost issues and vendor dependency. Indoor navigation support may require additional custom logic (not “out of the box”).  
**Design Justification:** Chosen for its maturity, proven ability to support the required map interactions and team familiarity.

---

## React Navigation

**Libraries Used:** `@react-navigation/native`, `@react-navigation/bottom-tabs`, `@react-navigation/elements`, `react-native-screens`, `react-native-safe-area-context`, `react-native-gesture-handler`  
**Purpose:** Handles navigation between screens and app sections.  
**Pros:** Industry standard. Supports complex navigation patterns. Strong ecosystem and documentation.  
**Cons / Risks:** Adds architectural complexity (nested navigators, deep linking).  
**Design Justification:** Chosen for flexibility, ecosystem maturity, and alignment with multi-screen architecture.

---

## Axios

**Purpose:** Performs REST API calls from the mobile app to the backend and external services (e.g., Google APIs).  
**Pros:** Cleaner API than fetch. Supports interceptors and better error handling.  
**Cons / Risks:** Additional dependency.  
**Design Justification:** Chosen for maintainability and ease of API integration.

---

## Tamagui (UI Framework)

**Libraries Used:** `tamagui`, `@tamagui/config`  
**Purpose:** Provides reusable UI components and consistent styling.  
**Pros:** High performance, design consistency, cross-platform styling.  
**Cons / Risks:** Learning curve and abstraction overhead.  
**Design Justification:** Improves UI consistency and development speed.

---

## SVG Support (react-native-svg)

**Purpose:** Used to render and manipulate indoor floor plans.  
**Pros:** Scalable, interactive, high-quality rendering.  
**Cons / Risks:** Requires mapping logic for rooms.  
**Design Justification:** Best fit for indoor navigation visualization.

---

## Expo Ecosystem Modules

**Libraries Used:**  
`expo`, `expo-router`, `expo-constants`, `expo-font`, `expo-haptics`, `expo-image`, `expo-intent-launcher`, `expo-linking`, `expo-location`, `expo-secure-store`, `expo-splash-screen`, `expo-status-bar`, `expo-system-ui`, `expo-web-browser`, `expo-symbols`  

**Purpose:** Provides native APIs and development tooling for cross-platform mobile development.  
**Pros:** Rapid development, minimal native setup, rich API ecosystem (location, storage, UI).  
**Cons / Risks:** Limited low-level control, dependency on Expo ecosystem.  
**Design Justification:** Chosen to maximize development speed and reduce native complexity.

---

## Expo Router

**Purpose:** File-based routing system built on top of Expo.  
**Pros:** Simplifies navigation structure using file-based routing. Reduces boilerplate.  
**Cons / Risks:** Less explicit control compared to manual navigation setup.  
**Design Justification:** Improves developer experience and consistency in navigation structure.

---

## React Native Reanimated & Worklets

**Libraries Used:** `react-native-reanimated`, `react-native-worklets`  
**Purpose:** Enables smooth animations and gesture-driven UI interactions.  
**Pros:** High-performance animations using native thread execution.  
**Cons / Risks:** Complex setup and debugging.  
**Design Justification:** Required for performant UI interactions.

---

## React Native Web

**Library Used:** `react-native-web`  
**Purpose:** Enables running the app in web environments.  
**Pros:** Code reuse across mobile and web.  
**Cons / Risks:** Platform inconsistencies.  
**Design Justification:** Allows cross-platform support with minimal duplication.

---

## Vector Icons (@expo/vector-icons)

**Purpose:** Provides a wide set of customizable icons for UI components.  
**Pros:** Easy to use, large icon library, consistent UI integration.  
**Cons / Risks:** Slight increase in bundle size.  
**Design Justification:** Speeds up UI development and ensures visual consistency.

---

## iCal Parsing (ical.js)

**Purpose:** Parses calendar data (ICS format) for class schedule integration.  
**Pros:** Lightweight and purpose-built.  
**Cons / Risks:** Limited to ICS format.  
**Design Justification:** Supports schedule parsing features within the app.

---

## Location Services (expo-location)

**Purpose:** Retrieves user GPS location for navigation features.  
**Pros:** Simple API, cross-platform support.  
**Cons / Risks:** Requires permission handling.  
**Design Justification:** Core requirement for navigation and POI features.

---

## Secure Storage (expo-secure-store)

**Purpose:** Stores sensitive data securely on device.  
**Pros:** Encrypted storage.  
**Cons / Risks:** Slight performance overhead.  
**Design Justification:** Used for safely storing application data when needed.

---

## Gesture Handling (react-native-gesture-handler)

**Purpose:** Enables advanced gesture interactions.  
**Pros:** Better performance and flexibility.  
**Cons / Risks:** Setup complexity.  
**Design Justification:** Necessary for interactive UI and navigation gestures.

---

## Testing Libraries (Frontend)

**Libraries Used:**  
`jest`, `jest-expo`, `@testing-library/react-native`, `@testing-library/jest-native`  

**Purpose:** Unit and component testing.  
**Pros:** Fast, widely used, strong ecosystem.  
**Cons / Risks:** Requires mocking native modules.  
**Design Justification:** Standard testing setup for React Native.

---

## Detox (End-to-End Testing)

**Purpose:** End-to-end (E2E) testing framework used to simulate real user interactions and validate complete application flows on emulators and devices.  
**Pros:** Specifically designed for React Native. Supports gray-box testing, allowing deeper integration with the app. Enables automated testing of full user journeys (e.g., navigation, routing, feature flows).  
**Cons / Risks:** Setup complexity and potential flakiness in tests. Requires emulator/device configuration.  
**Design Justification:** Chosen to ensure reliability of critical user flows by testing the application end-to-end, beyond unit and component testing.

---

## Development Tooling

### TypeScript
**Purpose:** Static typing for JavaScript.  
**Pros:** Improved maintainability and error detection.  
**Design Justification:** Essential for large-scale development.

### Prettier
**Purpose:** Code formatting.  
**Pros:** Ensures consistent code style across the team.

### Husky + lint-staged
**Purpose:** Git hooks for enforcing code quality before commits.  
**Pros:** Prevents low-quality code from entering the repository.

### dotenv-cli
**Purpose:** Environment variable management.  
**Pros:** Simplifies configuration handling.

### ESLint + eslint-plugin-sonarjs
**Purpose:** Code linting and static analysis.  
**Pros:** Detects bugs and enforces best practices.

---

# External APIs

## Google Maps Platform APIs

**Purpose:** Provides mapping, routing, and place discovery capabilities used throughout the application.  

**APIs Used:**
- **Maps SDK / Map Rendering (via `react-native-maps`)** → Displays the interactive map and building overlays  
- **Directions API / Routes API** → Generates routes between locations (including cross-campus navigation)  
- **Places API** → Retrieves nearby points of interest (restaurants, cafes, etc.)  
- **Geocoding API** → Converts coordinates to readable addresses and vice versa  

**Pros:**  
Highly accurate geographic data. Industry-standard platform. Strong documentation and ecosystem. Supports all required map, routing, and POI features in one unified platform.  

**Cons / Risks:**  
Usage quotas and potential costs. Dependency on external service availability. Requires API key management.  

**Design Justification:**  
Chosen as a complete and reliable solution for all mapping, routing, and POI needs.

---

## Google Calendar API

**Purpose:** Used to fetch and manage user calendar events from the “Classes” calendar. Enables the “Next Class” feature.  
**Pros:** Structured access to events, reliable synchronization, and strong documentation.  
**Cons / Risks:** Requires user permissions and depends on Google service availability.  
**Design Justification:** Enables automatic extraction of class schedules for navigation features.

---

# Backend Technology Decisions

## Java + Spring Boot

**Purpose:** Backend framework for building REST APIs and handling business logic.  
**Pros:** Mature ecosystem, strong dependency injection support, scalable architecture.  
**Cons / Risks:** Heavier footprint compared to lightweight frameworks.  
**Design Justification:** Chosen for reliability, scalability, and team familiarity with Java-based backend development.

---

## PostgreSQL

**Purpose:** Relational database used to store buildings, rooms, and related data.  
**Pros:** Open-source, reliable, supports complex queries and geospatial data.  
**Cons / Risks:** Requires proper configuration and database management.  
**Design Justification:** Chosen for robustness and ability to support future geospatial features.

---

## JUnit & Mockito

**Purpose:** Backend unit testing and mocking.  
**Pros:** Industry standard, integrates well with Spring Boot.  
**Cons / Risks:** Can be verbose when writing mocks.  
**Design Justification:** Provides reliable backend testing infrastructure.

---

## SonarQube

**Purpose:** Static code analysis and quality assurance.  
**Pros:** Detects bugs, vulnerabilities, and code smells across frontend and backend.  
**Cons / Risks:** Requires configuration and maintenance.  
**Design Justification:** Ensures consistent code quality across the project.