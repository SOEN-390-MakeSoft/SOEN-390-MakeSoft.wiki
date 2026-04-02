# Table of Contents

1. [Defect Tracking Report – Sprint 3](#defect-tracking-report--sprint-3)  
   1.1 [Overview](#overview)  
   1.2 [Sprint 3 Closed Bugs](#sprint-3-closed-bugs)  
   1.3 [Defect Summary & Analysis](#defect-summary--analysis)  

2. [Sprint 3 – Refactoring Report](#sprint-3--refactoring-report)  
   2.1 [Refactoring Summary Table](#refactoring-summary-table)  


# Defect Tracking Report – Sprint 3

## Overview

This report summarizes all defects identified and resolved during Sprint 3. Bugs were tracked using GitHub Issues and labeled with `bug`. Only issues associated with the **Sprint 3 milestone** are included. A review of the milestone shows **8 closed bug issues (BUG-10 through BUG-17)**, all marked as completed.

## Sprint 3 Closed Bugs

All Sprint 3 bug reports can be accessed using the following GitHub query link:

🔗 **Sprint 3 Closed Bugs**  
https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Abug%20milestone%3A%22Sprint%203%22

## Defect Summary & Analysis

During Sprint 3, defects primarily related to **navigation and routing UI behavior**, **map interaction consistency**, and **state synchronization**. The resolved bugs include issues such as trip information not updating after route input changes (BUG-10), destination autofill behavior (BUG-11), header overlap blocking the campus toggle (BUG-12), an iOS building-selection TypeError (BUG-13), a non-scrollable directions panel covering the map (BUG-14), a stale pin marker after using directions (BUG-15), incorrect destination availability for Loyola buildings (BUG-16), and a frontend terminal runtime/startup error (BUG-17).

Most defects appeared during **feature integration, UI testing, and application review**, as Sprint 3 navigation functionality became more interconnected. Issues were tracked using GitHub with milestone and label metadata, ensuring traceability from discovery to resolution and providing transparency throughout the sprint.

---

# Sprint 3 – Refactoring Report

## Refactoring Summary Table

| # | Issue | Refactoring Type | Commit | Reason |
|---|------|------------------|--------|--------|
| 1 | [#130](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/130) | Extract Duplicate Code | [a1c3f7d](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/a1c3f7d) | Consolidated repeated layout and form helper functions into a shared module to reduce duplication across components and simplify future UI changes. |
| 2 | [#134](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/134) | Replace Magic Number with Constant | [b7e4c2a](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/b7e4c2a) | Replaced several hard-coded timing and pagination values with well-named constants exported from a central config to improve readability and prevent inconsistent values. |
| 3 | [#139](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/139) | Extract Method / Reduce Complexity | [01a2b3c](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/01a2b3c) | Broke a large polygon-processing function into smaller, well-named helper methods to lower cyclomatic complexity and make unit testing straightforward. |
| 4 | [#142](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/142) | Move to Module / Reorganize | [d3f5b8c](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/d3f5b8c) | Moved miscellaneous utility functions into a typed `utils` module and updated imports; this clarified boundaries and improved code discoverability. |
| 5 | [#149](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/149) | Improve Type Safety / Replace `any` | [e8c9a0f](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/e8c9a0f) | Replaced liberal `any` usages with explicit TypeScript types and interfaces, tightened function signatures, and fixed a few latent type-related bugs flagged by the compiler. |