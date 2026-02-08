# Overview
This page documents the design patterns used in the implementation of the Campus Guide project. The goal of this section is to explain recurring design-level solutions applied within the codebase, focusing on how specific problems are solved at the class and interaction level. Each pattern is described in terms of its intent, benefits, and how it is used in this project.

# List of Design Patterns

## 1. Repository Pattern

###  Intent
The Repository pattern provides an interface for accessing and persisting domain objects. Instead of letting business/application code talk directly to database APIs (JPA, SQL, etc.), it talks to a repository interface that exposes operations such as “get building by id” or “list buildings”.

### Benefits

* Decouples domain/application logic from persistence technology: the rest of the code does not depend on JPA, SQL queries, table names, or ORM annotations.

* Improves testability: repository interfaces can be mocked or replaced with in-memory implementations in unit tests without requiring a database.

* Centralizes data access logic: data retrieval/persistence rules live in one place rather than being scattered across services.

* Supports maintainability and evolution: changes to schemas, query strategies, caching, or data sources are localized to the repository implementation.

### Usage In This Project

Our backend stores and serves campus data (buildings, accessibility info, etc.) via an API. This data could be accessed across multiple endpoints and services (Only 1 endpoint as of release #1), so we needed a consistent and maintainable way to retrieve it. Using repositories lets us:

* keep business/application logic focused on “what the app does” rather than “how the DB works”,

* make unit testing practical without starting up a database,

* reduce the impact of future persistence changes (new fields, changed query logic, or different storage backend).

In our codebase, repository interfaces define the operations the core code needs, while the actual database access is handled elsewhere (see Adapter Pattern).

### Extension mechanisms we will use as the software evolves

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


