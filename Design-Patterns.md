# Overview
This page documents the design patterns used in the implementation of the Campus Guide project. The goal of this section is to explain recurring design-level solutions applied within the codebase, focusing on how specific problems are solved at the class and interaction level. Each pattern is described in terms of its intent, benefits, and how it is used in this project.

# Backend Design Patterns

## 1. Repository Pattern

### 1. What the pattern entails and how it was implemented in this codebase
The Repository pattern provides an abstraction over data access operations. Instead of interacting directly with persistence frameworks (e.g., JPA), the application depends on repository interfaces that expose domain-oriented operations.

In this project, this abstraction is defined by `BuildingRepository` (application layer interface) which exposes operations such as `Optional<Building> findById(BuildingId buildingId)`. 

More specifically, in this codebase, the repository abstraction is used by `GetBuildingInfoService`.

#### Design Context and Clarification
Our use of the Repository pattern follows a port-and-adapter structure, where:
- the application layer defines the repository interface (port)
- the infrastructure layer provides the implementation (adapter)

This structure is partially aligned with how modern backend frameworks are organized. Therefore, while the pattern is present, it is not a fully custom or novel implementation, but rather a deliberate use of a well-established architectural approach.

### 2. Why this pattern was used vs having no pattern
Despite being framework-aligned, repositories still provide value in our design by:

* Decouples domain/application logic from persistence technology: the rest of the code does not depend on JPA, SQL queries, table names, or ORM annotations.

* Improves testability: repository interfaces can be mocked or replaced with in-memory implementations in unit tests without requiring a database.

* Centralizes data access logic: data retrieval/persistence rules live in one place rather than being scattered across services.

* Supports maintainability and evolution: changes to schemas, query strategies, caching, or data sources are localized to the repository implementation.

### 3. Which files serve which role in the pattern

Our backend stores and serves campus data (buildings, accessibility info, etc.) via an API. This data could be accessed across multiple endpoints and services, so we needed a consistent and maintainable way to retrieve it. The repository abstraction is used by Below are links to files that use or benefit from the repository pattern:

Definition of the repository pattern (`BuildingRepository.java`):
- [src/main/java/com/makesoft/app/application/port/BuildingRepository.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/application/port/BuildingRepository.java): Repository interface for Building model

Reception of the BuildingRepository interface through constructor injection (`GetBuildingInfoService.java`):
- [backend-api/src/main/java/com/makesoft/app/application/service/building/GetBuildingInfoService.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/application/service/building/GetBuildingInfoService.java): the service class that actually uses the repository. This service class can now use the repository without knowing anything about JpaRepository, database tables, JPA entities or SQL.

Easy mocking of the repository in unit testing (`GetBuildingInfoServiceTest.java`):
- [src/test/java/com/makesoft/app/application/service/building/GetBuildingInfoServiceTest.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/test/java/com/makesoft/app/application/service/building/GetBuildingInfoServiceTest.java): Example of the repository pattern allowing for easy mocking during unit testing instead of depending on a real database.

### 4. Extension mechanisms we will use as the software evolves

Repository interfaces allow us to extend functionality by:

* adding new query operations (for ex: “find buildings near X”, “find accessible buildings”) without changing service contracts elsewhere,

* switching implementation strategies (caching, read-optimized queries, pagination) while keeping the same interface,

* supporting additional data sources (for ex: remote campus data API) behind the same repository contract.


## 2. Adapter Pattern

###  Intent
The Adapter pattern wraps an existing component with a new interface so it can be used by the rest of the system without exposing the wrapped component’s details. In persistence-heavy systems, an adapter often “translates” between:

* the interface the application wants (domain-oriented repository methods), and

* the interface that an external library/framework provides (Spring Data/JPA repositories, entities, query methods).

### Benefits

* Prevents framework leakage: keeps Spring Data/JPA details out of the domain/application logic.

* Enables substitution: you can swap the underlying persistence mechanism (or add caching, logging, fallbacks) without changing the code that depends on the interface.

* Keeps boundaries clean: external concerns (ORM, database, mapping) remain contained in the adapter layer.

### Usage In This Project

We use Spring Boot and persistence libraries that are very convenient, but we don’t want our core code tightly coupled to those APIs. Implementing repository interfaces via adapters allows us to:

* keep the domain model clean (not shaped by JPA entities),

* keep changes localized if we refactor how persistence is done,

* keep unit tests focused on application logic by mocking the repository interface.

In our codebase, a class like `BuildingRepositoryAdapter` implements `BuildingRepository` and delegates to Spring Data / persistence components while handling any necessary mapping. By combining the Repository and Adapter patterns, the system ensures that high-level application logic depends on abstractions instead of concrete persistence details, thus enforcing the Dependency Inversion Principle.

### Extension mechanisms we will use as the software evolves
Adapters provide a controlled point of change where we can:

* replace or augment persistence (move from one DB provider to another, add caching, add logging),

* introduce alternative implementations (in-memory adapter for tests or offline mode),

* change underlying query approaches without forcing changes in services/controllers.


## 3. Data Mapper Pattern

###  Intent
The Mapper pattern encapsulates transformation logic between different object models. In a typical backend, you often have multiple representations of the same conceptual data:

* Persistence entities (optimized for ORM/database concerns),

* Domain models (optimized for business rules and application logic),

* DTOs (optimized for API request/response payloads).

A mapper provides a dedicated place to convert between these representations.

### Benefits

* Protects the domain model: avoids contaminating domain objects with persistence annotations or API-specific fields.

* Reduces duplication and errors: mapping logic is centralized rather than repeated in controllers/services.

* Improves readability: conversions become explicit and predictable.

### Usage In This Project

Our API is consumed by a mobile frontend, while our persistence layer uses database entities. We want to avoid directly exposing entities to the API or embedding persistence concerns into domain logic. Mappers let us:

* maintain a clean separation between stored data and the objects used by the application,

* keep controllers thin (controller receives request → calls service → returns DTO),

* adapt easily when API contracts or database schemas change.

This is reflected in the dedicated mapper package and mapping between entity/domain/DTO types.

### Extension mechanisms we will use as the software evolves
Mappers let us evolve models independently by:

* changing API response formats (DTOs) without touching persistence entities,

* changing persistence schemas/entities without rewriting domain logic,

* adding computed fields or aggregations in DTOs without polluting the domain model.


## 4. Builder Pattern
###  Intent
The Builder pattern constructs objects step-by-step, making it easier to create complex objects with many fields. When primarily used in tests, it’s often called the Test Data Builder pattern and it's uesd tobprovide default values and override only what a specific test cares about.

### Benefits

* Makes tests easier to read: test setup can focus on what matters  instead of long constructor calls.

* Encourages reuse: common object setups are defined once and reused across test cases.

* Improves consistency: test objects follow valid defaults and constraints.

### Usage In This Project
Our unit tests need realistic domain and persistent entity objects. To prevent the use of long constructors with many parameters that become noisy and less maintainable, the builder pattern keeps the test code clean and focused on behavior rather than setup. 

### Extension mechanisms we will use as the software evolves
Builders support test scalability by:

* absorbing future domain-model changes (new fields get defaults in one place),

* enabling reusable “object presets” (accessible building, building with missing fields, edge cases),

* making it easy to add new test scenarios as features grow (directions, amenities, schedules).

# Frontend Design Patterns

## Strategy Pattern

### 1. What the pattern entails and how it was implemented in this codebase
The Strategy pattern defines a family of algorithms behind a common interface so they can be selected and executed interchangeably by a coordinator.

In this codebase, route planning uses Strategy through a shared contract (ModeRouteStrategy) and multiple interchangeable strategy implementations:
- DrivingRouteStrategy computes a driving route.
- OutdoorWalkingRouteStrategy computes an outdoor walking route.
- TunnelWalkingRouteStrategy computes an indoor tunnel walking route.

RoutePlanner acts as the coordinator. It accepts a list of strategies, runs them against the same context, and merges outputs into one PlannedModeRoutes result. It also protects execution by using Promise.allSettled, so one failed strategy does not prevent other route results from being returned.

A second Strategy usage exists in shuttle planning via ShuttleStrategy and DefaultShuttleRouteStrategy, which encapsulate shuttle-specific route logic behind a dedicated strategy interface.

### 2. Why this pattern was used vs having no pattern
Using Strategy here avoids a monolithic route-planning function with many conditionals and mixed responsibilities.

Benefits over no pattern:
- Separation of concerns: each travel mode has its own class and logic.
- Extensibility: adding a new travel mode is mostly adding a new strategy class and wiring it in.
- Fault isolation: one strategy can fail while others still return usable results.
- Better testing: strategies and planner orchestration are testable independently with fake or throwing strategy implementations.

Without Strategy, the planner would likely become a large if/else block that is harder to test, harder to evolve, and easier to break when adding new route modes.

### 3. Which files serve which role in the pattern
Core contract and orchestrator:
- [mobile-app/services/navigation/strategies/ModeRouteStrategy.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/navigation/strategies/ModeRouteStrategy.ts): Strategy interface and shared execution context.
- [mobile-app/services/navigation/RoutePlanner.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/navigation/RoutePlanner.ts): Context/orchestrator that runs strategies and resolves preferred walking variant.

Concrete strategy implementations:
- [mobile-app/services/navigation/strategies/DrivingRouteStrategy.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/navigation/strategies/DrivingRouteStrategy.ts): Concrete strategy for driving.
- [mobile-app/services/navigation/strategies/OutdoorWalkingRouteStrategy.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/navigation/strategies/OutdoorWalkingRouteStrategy.ts): Concrete strategy for outdoor walking.
- [mobile-app/services/navigation/strategies/TunnelWalkingRouteStrategy.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/navigation/strategies/TunnelWalkingRouteStrategy.ts): Concrete strategy for tunnel walking.

Client/composition:
- [mobile-app/hooks/useNavigationBetweenBuildings.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/hooks/useNavigationBetweenBuildings.ts): Instantiates RoutePlanner with the strategy set and uses it in feature flow.

Related Strategy usage (shuttle):
- [mobile-app/services/navigation/strategies/ShuttleStrategy.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/navigation/strategies/ShuttleStrategy.ts): Shuttle strategy interface.
- [mobile-app/services/navigation/strategies/ShuttleRouteStrategy.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/navigation/strategies/ShuttleRouteStrategy.ts): Default shuttle strategy implementation.

Verification and behavior tests:
- [mobile-app/__tests__/RoutePlanner.strategy.test.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/__tests__/RoutePlanner.strategy.test.ts): Validates orchestration, failure handling, duplicate-key guard, and fallback behavior.

---

## Factory Method Pattern

### 1. What the pattern entails and how it was implemented in this codebase
The Factory Method pattern centralizes object creation behind a factory API, so clients request products without directly instantiating concrete classes.

In this codebase, indoor feature renderers are created through FeatureRendererFactory:
- The factory stores key-to-creator registrations.
- Clients ask for create or createMany by renderer key.
- A default registration module wires all standard renderers and order.

IndoorMapOverlay consumes the produced renderer list and iterates over it to render each feature type. This keeps object creation and registration concerns outside the UI composition component.

### 2. Why this pattern was used vs having no pattern
Using Factory Method here avoids hardcoding renderer construction and ordering logic directly inside IndoorMapOverlay.

Benefits over no pattern:
- Centralized creation logic for renderers.
- Cleaner composition component with less coupling to concrete classes.
- Easier extension: add a renderer by registering a creator and updating order.
- Better maintainability and testing of creation behavior (including missing registration errors).

Without the pattern, IndoorMapOverlay would need direct new calls and renderer wiring logic, increasing coupling and making evolution more error-prone.

### 3. Which files serve which role in the pattern
Factory contract and implementation:
- [mobile-app/components/indoor/renderers/FeatureRenderer.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/renderers/FeatureRenderer.ts): Product interface (FeatureRenderer) and shared params contract.
- [mobile-app/components/indoor/renderers/FeatureRendererFactory.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/renderers/FeatureRendererFactory.ts): Factory class and creator registry API.

Factory configuration and default product set:
- [mobile-app/components/indoor/renderers/defaultIndoorFeatureRenderers.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/renderers/defaultIndoorFeatureRenderers.ts): Registers concrete creators and exposes default creation order.

Client/composition:
- [mobile-app/components/indoor/IndoorMapOverlay.tsx](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/IndoorMapOverlay.tsx): Requests default renderers and delegates rendering to each renderer instance.

Concrete products created by factory:
- [mobile-app/components/indoor/renderers/RoomFeatureRenderer.tsx](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/renderers/RoomFeatureRenderer.tsx): Room renderer.
- [mobile-app/components/indoor/renderers/StairsFeatureRenderer.tsx](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/renderers/StairsFeatureRenderer.tsx): Stairs renderer.
- [mobile-app/components/indoor/renderers/VerticalTransportFeatureRenderer.tsx](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/renderers/VerticalTransportFeatureRenderer.tsx): Elevator/escalator renderer.
- [mobile-app/components/indoor/renderers/PoiFeatureRenderer.tsx](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/indoor/renderers/PoiFeatureRenderer.tsx): POI renderer.

Verification and behavior tests:
- [mobile-app/__tests__/FeatureRendererFactory.test.ts](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/__tests__/FeatureRendererFactory.test.ts): Confirms ordered creation and expected error on missing registration.
