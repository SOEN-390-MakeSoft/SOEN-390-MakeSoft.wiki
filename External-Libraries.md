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


## Expo

**Purpose:** Expo is the foundational development platform and toolchain for building the React Native mobile application. It provides a managed workflow with pre-configured native modules, simplifies the build process, and enables rapid development and testing across iOS, Android, and web platforms. **Alternatives Researched:** React Native CLI (bare workflow), Ignite CLI. **Pros:** Significantly reduces native configuration complexity and setup time. Provides a comprehensive suite of pre-built, well-maintained native modules (camera, fonts, constants, haptics, etc.). Enables development without requiring Xcode or Android Studio for most workflows. Over-the-air (OTA) updates capability for faster iteration. Built-in development tools (Expo Go app for testing, Dev Client). Simplified build process with EAS (Expo Application Services). Strong documentation and active community support. Web support out-of-the-box via React Native Web integration. Consistent API across platforms. **Cons / Risks:** Less control over native code compared to bare React Native. Larger initial app bundle size due to included Expo modules. Dependency on Expo's release cycle for React Native version updates. Some third-party native libraries may require custom dev clients or ejection. Potential vendor lock-in, though ejection to bare workflow is possible. **Design Justification:** Chosen to accelerate development velocity and reduce the complexity of managing native iOS and Android configurations. The managed workflow allows the team to focus on feature development rather than native tooling. Expo’s comprehensive module ecosystem (vector icons, fonts, haptics, image optimization, linking, splash screens, etc.) provides production-ready functionality that would otherwise require significant integration effort. The ability to test on physical devices via Expo Go without builds, combined with TypeScript support and hot reloading, makes it ideal for rapid prototyping and iteration in an academic capstone environment.

---

## ESLint (with eslint-config-expo)

**Purpose:** JavaScript and TypeScript linting tool used to enforce code quality standards, catch potential bugs, and maintain consistent coding style across the frontend codebase. **Alternatives Researched:** JSHint, StandardJS, Biome. **Pros:** Industry standard for JavaScript/TypeScript linting. Highly configurable with extensive rule sets. Integrates seamlessly with TypeScript and React Native. Expo’s configuration preset provides sensible defaults for React Native development. Catches common errors and anti-patterns during development. Enforces consistent code style across team members. IDE integration provides real-time feedback. Can auto-fix many issues automatically. Supports custom rules for project-specific requirements. **Cons / Risks:** Can be overly strict or noisy without proper configuration. May slow down development if rules are too restrictive. Requires team consensus on rule configuration. Some rules may conflict with prettier or other formatting tools. Can produce false positives that need to be explicitly ignored. **Design Justification:** Chosen as the standard linting solution for the React Native frontend to maintain code quality and consistency, particularly important in a team environment. The `eslint-config-expo` preset provides React Native-specific rules that are already optimized for Expo projects, reducing configuration overhead. ESLint catches common JavaScript/TypeScript errors early in development, reducing bugs and improving code review efficiency. Its wide adoption means team members are likely already familiar with it, and it integrates well with the existing TypeScript and Expo development workflow. While SonarQube provides broader static analysis, ESLint serves as the first line of defense with immediate IDE feedback.

