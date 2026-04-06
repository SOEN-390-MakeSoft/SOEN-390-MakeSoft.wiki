### SonarQube Analysis Scope Configuration

To ensure that SonarQube metrics accurately reflect the quality of the production code, we configured the analysis scope to exclude non-representative files and artifacts that would otherwise distort the results.

- **End-to-end test files (`**/e2e/**`) were excluded from full analysis**  
  E2E tests simulate user flows and often contain repetitive interaction patterns, setup code, and testing utilities. Including them would artificially inflate duplication metrics and introduce noise in maintainability indicators, without providing meaningful insight into the quality of the application logic itself.

- **Unit test files (`**/__tests__/**`) were excluded from duplication detection only**  
  Test files intentionally reuse patterns (e.g., mocks, setups, assertions) across multiple test cases. This repetition is expected and does not indicate poor design. Excluding them from duplication detection prevents false positives while still allowing them to contribute to overall analysis and coverage where relevant.

- **Generated and dependency files (e.g., `package-lock.json`) were excluded entirely**  
  These files are auto-generated and not manually maintained. Analyzing them would not provide actionable insights and could skew metrics such as lines of code, duplication, and complexity.

These decisions were made to preserve the **validity and interpretability of the metrics**. By focusing analysis on the core application code, we ensure that indicators such as duplication, maintainability, and coverage accurately represent the quality of the system’s implementation rather than artifacts of testing or tooling.

This approach aligns with standard industry practices, where static analysis is scoped to **production-relevant code** to support meaningful quality evaluation and informed decision-making.