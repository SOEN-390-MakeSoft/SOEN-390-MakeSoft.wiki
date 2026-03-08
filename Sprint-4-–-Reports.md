# Defect Tracking Report – Sprint 4

This report summarizes all defects identified and resolved during Sprint 4. Bugs were tracked using GitHub Issues and labeled with `bug`. Only issues associated with the **Sprint 4 milestone** are included. A review of the milestone shows **1 closed bug issue**, marked as completed.

All Sprint 4 bug reports can be accessed using the following GitHub query link:

🔗 **Sprint 4 Closed Bugs**  
https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Abug%20milestone%3A%22Sprint%204%22

During Sprint 4, the defect identified related to **mobile keyboard behavior during Google Calendar URL input**, surfacing during integration testing of the new Google Calendar onboarding flow. The resolved bug includes the keyboard blocking the URL input field and app menu when pasting a calendar URL (BUG-232), discovered and fixed by @ammarranko during PR review.

The defect appeared during **feature integration and PR review**, as the Google Calendar authentication and setup flow became interactive with real device input. Issues were tracked using GitHub with milestone and label metadata, ensuring traceability from discovery to resolution and providing transparency throughout the sprint.

---

# Sprint 4 – Refactoring Report

| # | Issue | Refactoring Type | Reason |
|---|-------|-----------------|--------|
| 1 | [#228](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/228) | Extract Component | The next-class view panel logic was written directly inside `MapScreen`, violating the project's component architecture. Extracted it into a dedicated component and imported it into `MapScreen` for a more modular and maintainable design. |
| 2 | [#230](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/230) | Remove Code Duplication | SonarQube Cloud reported 10.0% duplication on new code in ES-3 test files (threshold: ≤ 3%), causing the quality gate to fail. Deduplicated the repeated test setup/assertion patterns across the affected test files to restore compliance. |
| 3 | [#251](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/251) | Reduce Complexity / Fix Async Issues | SonarQube flagged 6 high-severity issues: 4 related to code complexity and 2 related to improper asynchronous function patterns, along with several medium/low severity issues. Addressed by simplifying complex functions and correcting async/await usage. *(In Progress)* |