Frontend & External Service Technology Decisions
1) React Native Maps (react-native-maps)
Purpose
Used to render interactive maps inside the mobile app. Supports Google Maps visualization, drawing polygons (campus buildings), and adding markers (points of interest).
Pros
Widely used and considered an industry standard for mapping in React Native
Supports Google Maps rendering and typical map features (markers, overlays, polygons)
Good cross-platform support for iOS and Android
Cons / Risks
Requires platform-specific setup and configuration
Depends on Google Maps services → potential quota/cost issues and vendor dependency
Indoor navigation support may require additional custom logic (not “out of the box”)
Design Justification
Chosen for its maturity and proven ability to support the required map interactions (buildings as shapes + POIs + integration with Google Maps).

2) React Navigation
Purpose
Handles navigation between screens and app sections. Planned usage includes:
Stack Navigation (e.g., Map → Building Detail)
Bottom Tabs (e.g., Map / Schedule / Search)
Pros
Considered the “gold standard” for navigation in React Native apps
Supports common navigation patterns (stack, tabs) that match our app’s UX needs
Large community and stable documentation
Cons / Risks
Adds architecture complexity (navigation state, deep links, nested navigators)
Requires consistent screen design patterns to avoid messy flows
Design Justification
Chosen because it cleanly supports the app’s multi-screen flow and tab-based feature separation, improving maintainability as features grow.

3) Axios
Purpose
Performs REST API calls from the mobile app to the Java Spring Boot backend (controllers/endpoints).
Pros
Reliable and widely used HTTP client
Cleaner API than raw fetch for JSON requests, headers, and error handling
Supports interceptors (useful later for auth tokens, logging, retry strategies)
Cons / Risks
Adds dependency when native fetch exists
Requires consistent error-handling patterns to avoid inconsistent user experience
Design Justification
Chosen for reliability and maintainability when integrating with a Spring Boot REST backend.

4) Tamagui (UI Framework)
Purpose
Used for reusable UI components and consistent styling across iOS and Android (e.g., separators and standardized UI elements).
Pros
Helps maintain consistent design system across platforms
Speeds up UI development with reusable components
Encourages consistent spacing, typography, and layout patterns
Cons / Risks
Additional dependency and learning curve
Potential customization constraints depending on component limitations
Design Justification
Chosen to increase UI consistency and development speed, while keeping the front-end more maintainable.

5) SVG Support (e.g., react-native-svg)
Purpose
Used to display and manipulate SVG-based indoor floor plans. SVG layers can be accessed in React Native, enabling interactive indoor mapping.
Pros
Enables scalable, high-quality indoor maps (no pixelation like images)
Layered SVGs allow structured rendering and potential interactivity
Matches our indoor-direction feature goals
Cons / Risks
Current floor plan SVGs contain room IDs rather than room numbers, which creates mapping ambiguity
Indoor routing logic is non-trivial; SVG rendering is only one part of the solution
Might require additional data source/mapping to link IDs → actual room numbers
Design Justification
Chosen because SVG is the most practical format for indoor map rendering and future interactive indoor navigation, even though room labeling remains a project risk.

External APIs
6) Google Maps API (Visualization)
Purpose
Used for map visualization and supporting map-related features through Google services.
Pros
Reliable, accurate, and widely supported mapping platform
Strong ecosystem and tooling support
Cons / Risks
API usage limits and possible costs
Dependency on third-party service availability and terms
Design Justification
Chosen due to reliability and alignment with outdoor map requirements.

7) Google Directions API (Routing)
Purpose
Generates outdoor directions between buildings (route + time + transportation modes). Supports SGW ↔ Loyola travel planning.
Pros
Supports multiple transport modes (walk/car/public transit)
Time-aware routing features
Mature and accurate routing engine
Cons / Risks
Quota/cost limits
Vendor lock-in risk (routing is tightly coupled to Google services)
Requires internet connectivity for routing
Design Justification
Chosen because it meets routing requirements with minimal custom implementation risk.

8) Google Calendar API (Next Class Feature)
Purpose
Fetches the user’s next upcoming class event and extracts its location so the app can generate directions to the next class.
Pros
Real-time schedule syncing (most accurate if students already use Google Calendar)
Time-aware feature support (next upcoming event)
User-centric workflow (works with existing calendars)
Cons / Risks
Requires user permissions (privacy/security considerations)
Depends on consistent event formatting (location must be in event details)
Dependency on Google ecosystem
Design Justification
Chosen because it provides a straightforward, user-friendly way to obtain next-class data without building a full schedule system.
