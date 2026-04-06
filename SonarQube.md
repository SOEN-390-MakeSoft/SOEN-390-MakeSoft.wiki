### SonarQube Analysis Scope Configuration

To ensure meaningful and fair code quality metrics, certain files and folders were excluded from SonarQube analysis:

- End-to-end test files (`**/e2e/**`) were excluded from full analysis, as they are not representative of production logic and would artificially impact duplication and coverage metrics.
- Test files (`**/__tests__/**`) were excluded from duplication detection to avoid penalizing repeated test patterns.
- Generated and dependency files such as `package-lock.json` were excluded from all analysis scopes.

These exclusions allowed us to focus SonarQube metrics on core application logic, ensuring that duplication, coverage, and code quality indicators reflect the maintainability of the actual production code rather than test scaffolding or generated files.