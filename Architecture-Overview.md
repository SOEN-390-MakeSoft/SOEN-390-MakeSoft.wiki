## Architecture Justification – Layered Architecture

The system adopts a **Layered Architecture** to address the complexity, variability, and evolution requirements of the Campus Guide application. The project involves a wide range of features, including outdoor navigation, indoor navigation, calendar integration, and point-of-interest discovery, all of which benefit from a clear separation of concerns.

### Separation of Concerns
The project requirements span multiple domains, such as map visualization, routing logic, indoor pathfinding, Google Calendar integration, and point-of-interest management. A layered architecture allows each of these concerns to be isolated into well-defined layers:

- **Presentation Layer**  
  Handles map rendering and user interactions, such as campus toggling, building pop-ups, and point-of-interest selection.  
  *Examples:*  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/app/(tabs)/Map.tsx  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/BuildingInfoCard.tsx  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/components/OutdoorPOIInfoCard.tsx  

- **API Layer**  
  Coordinates communication between the frontend and backend using controllers and Data Transfer Objects (DTOs) to send and receive responses.  
  *Examples:*  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/main/backend-api/src/main/java/com/makesoft/app/api/controller  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/main/backend-api/src/main/java/com/makesoft/app/api/dto  

- **Application Layer**  
  Encapsulates the core business logic of the system, including route generation, indoor navigation logic, accessibility-aware routing, and coordination between domain entities.  
  *Examples:*  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/main/backend-api/src/main/java/com/makesoft/app/application/service  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/hooks/useNavigationBetweenBuildings.ts  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/hooks/useIndoorNavigation.ts  

- **Domain Layer**  
  Represents the core concepts of the system, such as buildings, rooms, floors, paths, schedules, and accessibility constraints. This layer is independent of external frameworks and technologies.  
  *Examples:*  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/main/backend-api/src/main/java/com/makesoft/app/domain/model  

- **Infrastructure Layer**  
  Handles data persistence and external integrations, including database access, Google Maps API, Google Calendar API, and other third-party services.  
  *Examples:*  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/main/backend-api/src/main/java/com/makesoft/app/infrastructure  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/outdoorPOIService.ts  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/services/googleCalendar.ts  

This separation prevents UI logic, routing algorithms, and external API concerns from becoming tightly coupled, which is critical given the breadth and complexity of the required features. In addition, it establishes a clear path between frontend and backend through well-defined layer transitions, which significantly simplifies debugging and reasoning about system behavior.

It is important to note that this layering is **strictly enforced in the backend**, where controllers, application services, domain models, and infrastructure adapters are clearly separated. On the frontend, the same principles are followed in a more **pragmatic way**, where hooks encapsulate application logic and services handle external integrations while remaining close to the presentation layer.

---

### Maintainability and Testability
The layered architecture aligns well with the maintainability and testability requirements of the project. Since the system is developed iteratively across multiple sprints, the architecture supports continuous testing, refactoring, and quality measurement.

- **Testability**  
  Domain and service layers can be unit tested independently of the UI, database, and external APIs by mocking repository implementations.  
  *Examples:*  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/__tests__/useNavigationBetweenBuildings.test.ts  
  - https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/blob/main/mobile-app/__tests__/outdoorPOIService.test.ts  

- **Maintainability**  
Changes in one layer (e.g., modifying indoor routing logic or replacing a mapping API) have minimal impact on other layers. Since this is a learning project in which team members may not be fully familiar with certain frameworks, libraries, or their feasibility at the outset, the development process follows a learn-as-you-go approach. As a result, changes may occur during development, and the chosen architecture is designed to accommodate such mid-course adjustments with minimal disruption.

- **Refactoring Safety**  
  Clear boundaries between layers reduce the risk of regressions during iterative development.

This approach directly supports the course’s emphasis on iterative improvement, refactoring, and software quality tracking.

---

### Suitability for a Course Project
Finally, the layered architecture is well known for its **simplicity, clarity, and low implementation cost**, making it particularly suitable for an academic project. The inclusion of a dedicated infrastructure and repository layer further improves modularity while keeping the design understandable and manageable within the scope of a university project.

---

<p align="center">
  <img src="https://github.com/user-attachments/assets/2e9dc1c7-c31c-4982-8739-9685be6f5294" alt="Package diagram drawio" width="900" />
</p>