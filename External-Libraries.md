# Frontend & External Service Technology Decisions

## React Native Maps (react-native-maps)

**Purpose:** Used to render interactive maps inside the mobile app. Supports Google Maps visualization, drawing polygons (campus buildings), and adding markers (points of interest).  
**Alternatives Researched:** Mapbox, OpenStreetMap-based solutions.  
**Pros:** Widely used and considered an industry standard for mapping in React Native. Supports Google Maps rendering and typical map features (markers, overlays, polygons). Good cross-platform support for iOS and Android. Extensive documentation and community support.  
**Cons / Risks:** Requires platform-specific setup and configuration. Depends on Google Maps services → potential quota/cost issues and vendor dependency. Indoor navigation support may require additional custom logic (not “out of the box”).  
**Design Justification:** Chosen for its maturity, proven ability to support the required map interactions and team familiarity.

---

## React Navigation

**Libraries Used:** `@react-navigation/native`, `@react-navigation/bottom-tabs`, `@react-navigation/elements`, `react-native-screens`, `react-native-safe-area-context`, `react-native-gesture-handler`  
**Purpose:** Handles navigation between screens and app sections.  
**Alternatives Researched:** React Native Navigation (Wix).  
**Pros:** Industry standard. Supports complex navigation patterns. Strong ecosystem and documentation.  
**Cons / Risks:** Adds architectural complexity (nested navigators, deep linking).  
**Design Justification:** Chosen for flexibility, ecosystem maturity, and alignment with multi-screen architecture.

---

## Axios

**Purpose:** Performs REST API calls from the mobile app to the backend.  
**Alternatives Researched:** Native fetch API, React Query.  
**Pros:** Cleaner API than fetch. Supports interceptors and better error handling.  
**Cons / Risks:** Additional dependency.  
**Design Justification:** Chosen for maintainability and ease of API integration.

---

## Tamagui (UI Framework)

**Libraries Used:** `tamagui`, `@tamagui/config`  
**Purpose:** Provides reusable UI components and consistent styling.  
**Alternatives Researched:** React Native Paper, NativeBase.  
**Pros:** High performance, design consistency, cross-platform styling.  
**Cons / Risks:** Learning curve and abstraction overhead.  
**Design Justification:** Improves UI consistency and development speed.

---

## SVG Support (react-native-svg)

**Purpose:** Used to render and manipulate indoor floor plans.  
**Alternatives Researched:** Static images, canvas rendering.  
**Pros:** Scalable, interactive, high-quality rendering.  
**Cons / Risks:** Requires mapping logic for rooms.  
**Design Justification:** Best fit for indoor navigation visualization.

---

## Expo Ecosystem Modules

**Libraries Used:**  
`expo`, `expo-router`, `expo-auth-session`, `expo-constants`, `expo-crypto`, `expo-font`, `expo-haptics`, `expo-image`, `expo-intent-launcher`, `expo-linking`, `expo-location`, `expo-secure-store`, `expo-splash-screen`, `expo-status-bar`, `expo-system-ui`, `expo-web-browser`, `expo-symbols`  

**Purpose:** Provides native APIs and development tooling for cross-platform mobile development.  
**Alternatives Researched:** Bare React Native CLI.  
**Pros:** Rapid development, minimal native setup, rich API ecosystem (location, auth, storage, UI).  
**Cons / Risks:** Limited low-level control, dependency on Expo ecosystem.  
**Design Justification:** Chosen to maximize development speed and reduce native complexity.

---

## Expo Router

**Purpose:** File-based routing system built on top of Expo.  
**Alternatives Researched:** Traditional React Navigation setup.  
**Pros:** Simplifies navigation structure using file-based routing. Reduces boilerplate.  
**Cons / Risks:** Less explicit control compared to manual navigation setup.  
**Design Justification:** Improves developer experience and consistency in navigation structure.

---

## React Native Reanimated & Worklets

**Libraries Used:** `react-native-reanimated`, `react-native-worklets`  
**Purpose:** Enables smooth animations and gesture-driven UI interactions.  
**Alternatives Researched:** Animated API.  
**Pros:** High-performance animations using native thread execution.  
**Cons / Risks:** Complex setup and debugging.  
**Design Justification:** Required for performant UI interactions.

---

## React Native Web

**Library Used:** `react-native-web`  
**Purpose:** Enables running the app in web environments.  
**Alternatives Researched:** Separate web app.  
**Pros:** Code reuse across mobile and web.  
**Cons / Risks:** Platform inconsistencies.  
**Design Justification:** Allows cross-platform support with minimal duplication.

---

## Vector Icons (@expo/vector-icons)

**Purpose:** Provides a wide set of customizable icons for UI components.  
**Alternatives Researched:** Custom SVG icons.  
**Pros:** Easy to use, large icon library, consistent UI integration.  
**Cons / Risks:** Slight increase in bundle size.  
**Design Justification:** Speeds up UI development and ensures visual consistency.

---

## iCal Parsing (ical.js)

**Purpose:** Parses calendar data (ICS format) for class schedule integration.  
**Alternatives Researched:** Manual parsing.  
**Pros:** Lightweight and purpose-built.  
**Cons / Risks:** Limited to ICS format.  
**Design Justification:** Supports Google Calendar integration for the “Next Class” feature.

---

## Authentication & Web Browser Integration

**Libraries Used:** `expo-auth-session`, `expo-web-browser`  
**Purpose:** Handles OAuth authentication (Google Sign-In).  
**Alternatives Researched:** Firebase Auth.  
**Pros:** Secure, easy integration with Expo.  
**Cons / Risks:** Dependency on external providers.  
**Design Justification:** Enables seamless Google authentication.

---

## Location Services (expo-location)

**Purpose:** Retrieves user GPS location for navigation features.  
**Alternatives Researched:** Native APIs.  
**Pros:** Simple API, cross-platform support.  
**Cons / Risks:** Requires permission handling.  
**Design Justification:** Core requirement for navigation and POI features.

---

## Secure Storage (expo-secure-store)

**Purpose:** Stores sensitive data securely on device.  
**Alternatives Researched:** AsyncStorage.  
**Pros:** Encrypted storage.  
**Cons / Risks:** Slight performance overhead.  
**Design Justification:** Required for secure authentication handling.

---

## Gesture Handling (react-native-gesture-handler)

**Purpose:** Enables advanced gesture interactions.  
**Alternatives Researched:** Default touch handling.  
**Pros:** Better performance and flexibility.  
**Cons / Risks:** Setup complexity.  
**Design Justification:** Necessary for interactive UI and navigation gestures.

---

## Testing Libraries (Frontend)

**Libraries Used:**  
`jest`, `jest-expo`, `@testing-library/react-native`, `@testing-library/jest-native`  

**Purpose:** Unit and component testing.  
**Alternatives Researched:** Mocha, Jasmine.  
**Pros:** Fast, widely used, strong ecosystem.  
**Cons / Risks:** Requires mocking native modules.  
**Design Justification:** Standard testing setup for React Native.

---

## Development Tooling

### TypeScript
**Purpose:** Static typing for JavaScript.  
**Pros:** Improved maintainability and error detection.  
**Design Justification:** Essential for large-scale development.

### Prettier
**Purpose:** Code formatting.  
**Pros:** Consistent code style.

### Husky + lint-staged
**Purpose:** Git hooks for enforcing code quality before commits.  
**Pros:** Prevents bad code from entering repository.

### dotenv-cli
**Purpose:** Environment variable management.  
**Pros:** Simplifies configuration.

### ESLint + eslint-plugin-sonarjs
**Purpose:** Code linting and static analysis.  
**Pros:** Detects bugs and enforces best practices.