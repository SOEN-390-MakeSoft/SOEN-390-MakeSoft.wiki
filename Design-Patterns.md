# Overview
This page documents the design patterns used in the implementation of the Campus Guide project. The goal of this section is to explain recurring design-level solutions applied within the codebase, focusing on how specific problems are solved at the class and interaction level. Each pattern is described in terms of its intent, benefits, and how it is used in this project.

# Backend Design Patterns

## 1. Repository Pattern

### 1.1 What the pattern entails and how it was implemented in this codebase
The Repository pattern provides an abstraction over data access operations. Instead of interacting directly with persistence frameworks (e.g., JPA), the application depends on repository interfaces that expose domain-oriented operations.

In this project, this abstraction is defined by `BuildingRepository` (application layer interface) which exposes operations such as `Optional<Building> findById(BuildingId buildingId)`. 

More specifically, in this codebase, the repository abstraction is used by `GetBuildingInfoService`.

#### Design Context and Clarification
Our use of the Repository pattern follows a port-and-adapter structure, where:
- the application layer defines the repository interface (port)
- the infrastructure layer provides the implementation (adapter)

This structure is partially aligned with how modern backend frameworks are organized. Therefore, while the pattern is present, it is not a fully custom or novel implementation, but rather a deliberate use of a well-established architectural approach.

### 1.2. Why this pattern was used vs having no pattern
Despite being framework-aligned, repositories still provide value in our design by:

* Decouples domain/application logic from persistence technology: the rest of the code does not depend on JPA, SQL queries, table names, or ORM annotations.

* Improves testability: repository interfaces can be mocked or replaced with in-memory implementations in unit tests without requiring a database.

* Centralizes data access logic: data retrieval/persistence rules live in one place rather than being scattered across services.

* Supports maintainability and evolution: changes to schemas, query strategies, caching, or data sources are localized to the repository implementation.

### 1.3. Which files serve which role in the pattern

Our backend stores and serves campus data (buildings, accessibility info, etc.) via an API. This data could be accessed across multiple endpoints and services, so we needed a consistent and maintainable way to retrieve it. Below are links to files that use or benefit from the repository pattern:

Definition of the repository pattern (`BuildingRepository.java`):
- [backend-api/src/main/java/com/makesoft/app/application/port/BuildingRepository.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/application/port/BuildingRepository.java): Repository interface for Building model

Reception of the BuildingRepository interface through constructor injection (`GetBuildingInfoService.java`):
- [backend-api/src/main/java/com/makesoft/app/application/service/building/GetBuildingInfoService.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/application/service/building/GetBuildingInfoService.java): the service class that actually uses the repository. This service class can now use the repository without knowing anything about JpaRepository, database tables, JPA entities or SQL.

Easy mocking of the repository in unit testing (`GetBuildingInfoServiceTest.java`):
- [backend-api/src/test/java/com/makesoft/app/application/service/building/GetBuildingInfoServiceTest.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/test/java/com/makesoft/app/application/service/building/GetBuildingInfoServiceTest.java): Example of the repository pattern allowing for easy mocking during unit testing instead of depending on a real database.

### 1.4. Extension mechanisms we will use as the software evolves

Repository interfaces allow us to extend functionality by:

* adding new query operations (for ex: “find buildings near X”, “find accessible buildings”) without changing service contracts elsewhere,

* switching implementation strategies (caching, read-optimized queries, pagination) while keeping the same interface,

* supporting additional data sources (for ex: remote campus data API) behind the same repository contract.


## 2. Adapter Pattern

### 2.1. What the pattern entails and how it was implemented in this codebase
The Adapter pattern is used to translate between two incompatible interfaces so that one component can be used by another without exposing its internal details.

In this project, the Adapter pattern is applied at the persistence boundary to connect the application-layer abstraction (`BuildingRepository`) and the Spring Data JPA persistence implementation (`BuildingJPARepository`).

This is implemented through `BuildingRepositoryAdapter`, which implements the `BuildingRepository` interface and internally delegates to JPA components.

Our use of the Adapter pattern is relatively straightforward. It primarily wraps a framework-provided persistence component and exposes it through an application-defined interface. While this is a valid application of the pattern, it does not involve complex variations (multiple interchangeable adapters or dynamic adaptation strategies). Instead, it serves as a structural boundary within a port-and-adapter architecture.

### 2.2. Why this pattern was used vs having no pattern

Without an adapter layer, the application service would directly depend on:
- JpaRepository
- JPA entities (`BuildingEntity`)
- persistence-specific APIs

This would tightly couple business logic to the persistence framework.

By introducing the adapter:
- the application layer depends only on `BuildingRepository`
- persistence details remain confined to the infrastructure layer
- domain logic is not influenced by database structure or ORM constraints

Even though Spring encourages repository abstractions, the adapter adds an additional level of isolation by ensuring that framework-specific types and APIs do not propagate beyond the infrastructure boundary.

### 2.3 Which files serve which role in the pattern
Target interface (`BuildingRepository`):
- [backend-api/src/main/java/com/makesoft/app/application/port/BuildingRepository.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/application/port/BuildingRepository.java): Defines the interface expected by the application layer

Adapter (`BuildingRepositoryAdapter`):
- [backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/adapter/BuildingRepositoryAdapter.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/adapter/BuildingRepositoryAdapter.java): Implements `BuildingRepository` and translates calls and delegates to persistence layer

Adaptee (`BuildingJpaRepository`):
- [backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/springdata/BuildingJpaRepository.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/springdata/BuildingJpaRepository.java): Handles actual database access

In our codebase, a class like `BuildingRepositoryAdapter` implements `BuildingRepository` and delegates to Spring Data / persistence components while handling any necessary mapping. By combining the Repository and Adapter patterns, the system ensures that high-level application logic depends on abstractions instead of concrete persistence details, thus enforcing the Dependency Inversion Principle.

### 2.4. Extension mechanisms we will use as the software evolves
The adapter provides a controlled boundary where future changes can be introduced without impacting the application layer.

Potential extensions include:

- replacing the persistence mechanism (different database or external API)
- introducing additional behavior (caching, logging, fallback logic)
- adding alternative implementations of BuildingRepository (in-memory for testing or offline mode)

## 3. Data Mapper Pattern

### 3.1. What the pattern entails and how it was implemented in this codebase
The Data Mapper pattern is used to translate data between different object models while keeping those models independent of each other.

In this project, it is applied across two architectural boundaries:
- persistence → domain
- domain → API DTO

The primary implementation is:
- `BuildingMapper` (persistence → domain)
- `BuildingResponseMapper` (domain → DTO)

The most representative example is the persistence-side mapper (`BuildingMapper`), which separates:

* `BuildingEntity` (database model)
* `Building` (domain model)

This mapper performs transformations, including:

* converting primitive identifiers (Long) into domain types (BuildingId)
* renaming fields (longName → name, shortCode → code)
* grouping multiple persistence fields into domain structures (BuildingFeatures)

This implementation uses MapStruct to centralize and standardize the mapping logic.

Overall, this is a standard but intentional use of the Data Mapper pattern, ensuring that domain objects remain independent of persistence concerns.

### 3.2. Why this pattern was used vs having no pattern

Without a data mapper, the system would likely:

* expose JPA entities (BuildingEntity) directly to the application layer
* mix persistence annotations and database concerns into domain objects
* duplicate transformation logic across services and controllers

By introducing a dedicated mapper layer:

* the domain model remains clean and independent
* persistence structure does not influence business logic
* transformation logic is centralized and reusable

This is particularly important in this project because the persistence and domain models are intentionally different, rather than simple one-to-one representations.

### 3.3. Which files serve which role in the pattern

#### Classes that require mapping
* Persistence Model (`BuildingEntity`):
   * [backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/entity/BuildingEntity.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/entity/BuildingEntity.java): represents database structure

* Domain Model (`Building`):
   * [backend-api/src/main/java/com/makesoft/app/domain/model/building/Building.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/domain/model/building/Building.java): used by application services and independent of persistence concerns

* Response DTO Object ('BuildingResponseDTO`):
   * [backend-api/src/main/java/com/makesoft/app/api/dto/BuildingResponseDTO.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/api/dto/BuildingResponseDTO.java): Data-Transfer-Object that acts as the response to an API call.

#### Core Data Mappers:
* [backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/mapper/BuildingMapper.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/mapper/BuildingMapper.java): converts `BuildingEntity` → `Building`
* [backend-api/src/main/java/com/makesoft/app/api/mapper/BuildingResponseMapper.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/api/mapper/BuildingResponseMapper.java): converts `Building` → `BuildingResponseDTO`

#### Usage of mappers:
* [backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/adapter/BuildingRepositoryAdapter.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/adapter/BuildingRepositoryAdapter.java): retrieves persistence entities and invokes `BuildingMapper` before returning domain objects to the caller
* [backend-api/src/main/java/com/makesoft/app/api/controller/BuildingController.java](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/backend-api/src/main/java/com/makesoft/app/api/controller/BuildingController.java): invokes `BuildingResponseMapper` to convert `Building` to `BuildingResponseDTO` before sending API response


### 3.4 Extension mechanisms we will use as the software evolves
Mappers let us evolve models independently by:

* changing API response formats (DTOs) without touching persistence entities,

* changing persistence schemas/entities without rewriting domain logic,

* adding computed fields or aggregations in DTOs without polluting the domain model.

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
