# Overview
This Black-Box System Testing strategy verifies the infrastructure linking the Mobile Frontend and Spring Boot Backend by isolating logic from the UI. The Frontend (Jest) focuses on API Resolution, mocking OS and Device states to ensure correct network configuration without rendering components. The Backend (Spring Boot & JUnit) validates the full stack through direct API calls, using TestRestTemplate and an H2 In-Memory database to ensure data integrity and requirement compliance without affecting production data.

# Frontend
The frontend system testing strategy focuses on the API Resolution Logic, specifically the system's ability to automatically resolve network configurations. By treating the frontend as a "black box," the tests verify how the system interacts with various host environments (OS and Device types) without dependency on the UI. We intentionally avoided testing UI components to maintain a strict boundary between System Logic and UI/Integration testing.

The resulting suite consists of pure system tests that verify the configuration logic (covering Network, OS, and Environment variables) without the overhead of rendering components or a full E2E environment.

The main technology used for this was _Jest_.

- **Jest**: Utilized as the primary testing framework to organize multiple system scenarios into a cohesive suite. Jest’s mocking capabilities were instrumental in fabricating diverse environments (e.g., simulating Android emulators vs. physical iOS devices), allowing for deterministic "expected vs. actual" verification of the system's auto-configuration logic.

# Backend
Backend system testing evaluates the application logic from top to bottom, interfacing exclusively through the API layer. While this mimics user behavior, it is distinct from "End-to-End" (E2E) testing as it bypasses the browser/UI entirely. The backend is treated as a black box: API calls are dispatched, and the resulting status codes and payloads are validated against the core software requirements.

To ensure environmental isolation, the system utilizes a Mock Database Strategy. While the production environment relies on Neon DB via .env configurations, the test suite employs an in-memory database. This prevents interference with production data while ensuring that data integrity and schema requirements are strictly enforced during the test lifecycle.

In the backend the main technologies used were the native _SpringBoot_ testing software, _JUnit_ and _TestRestTemplate_.

- **SpringBoot Native Testing**: Leveraged @SpringBootTest to initialize a full application context on a random port. This enabled the system to spin up an embedded web server automatically during the test phase, providing a realistic environment for request handling.

- **TestRestTemplate**: Used to dispatch HTTP requests to the embedded server, allowing for the verification of response headers and body content against defined specifications.

- **JUnit**: Provided the foundational testing infrastructure. Annotations such as @Test and @BeforeEach were used to manage the test lifecycle, ensuring a clean state for every system scenario and allowing for the construction of complex, multi-stage validation logic.

