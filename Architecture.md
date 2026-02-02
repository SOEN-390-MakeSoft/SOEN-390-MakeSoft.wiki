## Architecture Justification – Layered Architecture

The system adopts a **Layered Architecture** to address the complexity, variability, and evolution requirements of the Campus Guide application. The project involves a wide range of features, including outdoor navigation, indoor navigation, calendar integration, and point-of-interest discovery, all of which benefit from a clear separation of concerns.

### Separation of Concerns
The project requirements span multiple domains, such as map visualization, routing logic, indoor pathfinding, Google Calendar integration, and point-of-interest management. A layered architecture allows each of these concerns to be isolated into well-defined layers:

- **Presentation Layer**  
  Handles map rendering and user interactions, such as campus toggling & building information  pop-ups

- **Application Layer**  
  Coordinates communication between the frontend and backend using controllers and Data Transfer Objects (DTOs) to send and receive responses.

- **Service Layer**  
  Encapsulates the core backend services and business logic, including route generation, indoor navigation logic, and data aggregation.

- **Domain Layer**  
  Represents the core concepts of the system, such as buildings, rooms, floors, paths, schedules.

- **Infrastructure Layer**  
  Handles data persistence and external integrations, including database access, Google Maps API, Google Calendar API, and other third-party services. 

Repository implementations isolate data access logic from the domain and service layers, allowing the system to remain flexible if data sources or external services change.


This separation prevents UI logic, routing algorithms, and external API integrations from becoming tightly coupled, which is critical given the breadth and complexity of the required features. It also ensure a clear tracable line of communication among layers for better debuggign. 

---

### Maintainability and Testability
The layered architecture also aligns well with the maintainability and testability requirements of the project. Since the system is developed iteratively across multiple sprints, the architecture supports continuous testing, refactoring, and quality measurement.

- **Testability**  
  Domain and service layers can be unit tested independently of the UI and external APIs, which will result in a better fault detection, and more detaield coverage 

- **Maintainability**  
  Changes in one layer (e.g., modifying indoor routing logic or replacing a mapping API) have minimal impact on other layers.

- **Refactoring Safety**  
  Clear layer boundaries reduce the risk of regressions during iterative development.

This approach directly supports the course’s emphasis on iterative improvement, refactoring, and software quality tracking.

---

### Suitability for a Course Project
Finally, the layered architecture is well known for its **simplicity, clarity, and low implementation cost**, making it particularly suitable for an academic project. It allows the team to focus on delivering required features while maintaining a clean, understandable, and extensible design.

---

