# Frontend & External Service Technology Decisions

## React Native Maps (react-native-maps)

**Purpose:** Used to render interactive maps inside the mobile app. Supports Google Maps visualization, drawing polygons (campus buildings), and adding markers (points of interest). **Alternatives Researched:** Mapbox, OpenStreetMap-based solutions. **Pros:** Widely used and considered an industry standard for mapping in React Native. Supports Google Maps rendering and typical map features (markers, overlays, polygons). Good cross-platform support for iOS and Android. Extensive documentation and community support. **Cons / Risks:** Requires platform-specific setup and configuration. Depends on Google Maps services → potential quota/cost issues and vendor dependency. Indoor navigation support may require additional custom logic (not “out of the box”). **Design Justification:** Chosen for its maturity, proven ability to support the required map interactions (buildings as shapes + POIs + integration with Google Maps), and team familiarity with the library.

## React Navigation

**Purpose:** Handles navigation between screens and app sections. Planned usage includes Stack Navigation (e.g., Map → Building Detail) and Bottom Tabs (e.g., Map / Schedule / Search). **Alternatives Researched:** React Native Navigation (Wix). **Pros:** Considered the “gold standard” for navigation in React Native apps. Supports common navigation patterns (stack, tabs) that match our app’s UX needs. Large community and stable documentation. Easier to set up than native navigation solutions. **Cons / Risks:** Adds architecture complexity (navigation state, deep links, nested navigators). Requires consistent screen design patterns to avoid messy flows. **Design Justification:** Chosen because it cleanly supports the app’s multi-screen flow and tab-based feature separation, improving maintainability as features grow. Its JavaScript-based approach makes it more accessible to the team.

## Axios

**Purpose:** Performs REST API calls from the mobile app to the Java Spring Boot backend (controllers/endpoints). **Alternatives Researched:** Native fetch API, React Query. **Pros:** Reliable and widely used HTTP client. Cleaner API than raw fetch for JSON requests, headers, and error handling. Supports interceptors (useful later for auth tokens, logging, retry strategies). Better error handling and request/response transformation capabilities. **Cons / Risks:** Adds dependency when native fetch exists. Requires consistent error-handling patterns to avoid inconsistent user experience. **Design Justification:** Chosen for reliability, maintainability, and ease of use when integrating with a Spring Boot REST backend. Team familiarity with Axios also reduced development time.

## Tamagui (UI Framework)

**Purpose:** Used for reusable UI components and consistent styling across iOS and Android (e.g., separators and standardized UI elements). **Alternatives Researched:** React Native Paper, NativeBase, styled-components. **Pros:** Helps maintain consistent design system across platforms. Speeds up UI development with reusable components. Encourages consistent spacing, typography, and layout patterns. Performance-optimized for React Native. **Cons / Risks:** Additional dependency and learning curve. Potential customization constraints depending on component limitations. **Design Justification:** Chosen to increase UI consistency and development speed, while keeping the front-end more maintainable. Its modern approach to styling aligned well with the team’s goals.

## SVG Support (react-native-svg)

**Purpose:** Used to display and manipulate SVG-based indoor floor plans. SVG layers can be accessed in React Native, enabling interactive indoor mapping. **Alternatives Researched:** Image-based floor plans, custom canvas rendering. **Pros:** Enables scalable, high-quality indoor maps (no pixelation like images). Layered SVGs allow structured rendering and potential interactivity. Matches indoor-direction feature goals. Vector format allows for dynamic styling and manipulation. **Cons / Risks:** Current floor plan SVGs contain room IDs rather than room numbers, which creates mapping ambiguity. Indoor routing logic is non-trivial; SVG rendering is only one part of the solution. Might require additional data source/mapping to link IDs → actual room numbers. **Design Justification:** Chosen because SVG is the most practical format for indoor map rendering and future interactive indoor navigation, even though room labeling remains a project risk.

---

# External APIs

## Google Maps API (Visualization)

**Purpose:** Used for map visualization and supporting map-related features through Google services. **Alternatives Researched:** Mapbox, OpenStreetMap, Apple Maps. **Pros:** Reliable, accurate, and widely supported mapping platform. Strong ecosystem and tooling support. Familiar to most users. Comprehensive geographic data. **Cons / Risks:** API usage limits and possible costs. Dependency on third-party service availability and terms. **Design Justification:** Chosen due to reliability, accuracy, and alignment with outdoor map requirements. The free tier covers development and expected usage levels.

## Google Directions API (Routing)

**Purpose:** Generates outdoor directions between buildings (route + time + transportation modes). Supports SGW ↔ Loyola travel planning. **Alternatives Researched:** Mapbox Directions API, OpenRouteService. **Pros:** Supports multiple transport modes. Time-aware routing features. Mature and accurate routing engine. Integration with Google Maps ecosystem. **Cons / Risks:** Quota/cost limits. Vendor lock-in risk. Requires internet connectivity. **Design Justification:** Chosen because it meets routing requirements with minimal custom implementation risk and integrates seamlessly with Google Maps API already in use.

## Google Calendar API (Next Class Feature)

**Purpose:** Fetches the user’s next upcoming class event and extracts its location so the app can generate directions. **Alternatives Researched:** Custom schedule management system, iCal parsing. **Pros:** Real-time schedule syncing. Time-aware features. User-centric workflow. OAuth2 security standards. **Cons / Risks:** Requires user permissions. Depends on consistent event formatting. Google ecosystem dependency. **Design Justification:** Chosen because it provides a straightforward way to obtain next-class data without building a full schedule system.

---

# Backend Technology Decisions

## Spring Boot

**Purpose:** Backend framework for REST APIs serving building data and business logic. **Alternatives Researched:** Node.js/Express, Django, .NET Core. **Pros:** Mature Java ecosystem. Dependency injection. Spring Data JPA integration. Team familiarity. **Cons / Risks:** Heavier footprint. Longer build times. **Design Justification:** Chosen for maturity, Java expertise, and scalable REST support.

## PostgreSQL

**Purpose:** Relational database for buildings and rooms. **Alternatives Researched:** MySQL, MongoDB, SQLite. **Pros:** Open-source, geospatial support, ACID compliance. **Cons / Risks:** Requires proper configuration. Steeper learning curve. **Design Justification:** Chosen for reliability and future geospatial needs.

## JUnit & Mockito

**Purpose:** Backend unit testing. **Alternatives Researched:** TestNG, Spock. **Pros:** Industry standard. Spring Boot integration. Powerful mocking. **Cons / Risks:** Verbose mocks. Coverage discipline required. **Design Justification:** Chosen due to tooling maturity and team familiarity.

## Jest & React Native Testing Library

**Purpose:** Frontend unit/component testing. **Alternatives Researched:** Mocha, Jasmine, Enzyme. **Pros:** Default RN framework. Fast execution. Snapshot support. **Cons / Risks:** Native mocking complexity. Async setup. **Design Justification:** Chosen as React Native standard with strong community support.

## Detox

**Purpose:** End-to-end testing. **Alternatives Researched:** Maestro, Appium. **Pros:** Built for React Native. Grey-box testing. Emulator/device support. **Cons / Risks:** Setup complexity. Potential flakiness. **Design Justification:** Chosen for superior RN integration and mature tooling.

## SonarQube

**Purpose:** Static code analysis. **Alternatives Researched:** ESLint only, CodeClimate, Checkmarx. **Pros:** Bug/vulnerability detection. Java + JS support. Free community edition. **Cons / Risks:** Separate server setup. Initial configuration. **Design Justification:** Chosen to enforce code quality across frontend and backend.
