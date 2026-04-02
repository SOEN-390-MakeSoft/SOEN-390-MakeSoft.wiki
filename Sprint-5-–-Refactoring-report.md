# Refactoring Tracking Report – Sprint 5

## Overview

This report summarizes all refactoring tasks completed during Sprint 5. These tasks focus on improving code maintainability, test coverage, UI accessibility, and separation of concerns.

🔗 **Sprint 5 Refactoring Tasks**  
[https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Arefactoring+milestone%3A"Sprint+5"](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Arefactoring+milestone%3A%22Sprint+5%22+is%3Aclosed)

## Refactoring Summary

| # | Issue | Refactoring Type | Commit | Reason |
| :--- | :--- | :--- | :--- | :--- |
| **283** | [#283 [REFACTOR] Refactor QuickPickPanel to avoid stale PanResponder closure](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/283) | Replace stale closure dependency / stabilize callback logic | [`b1767ee`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/b1767ee0ddc0d17387f17de43fb784c79bfdaa91) | The `PanResponder` was stored in a `useRef` and captured initial state, causing swipe interactions to fail after the first use. Logic was updated to use mutable refs for stable and correct behavior. |
| **278** | [#278 [REFACTOR] Improve toMatchObject check to verify tunnel as well](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/278) | Strengthen Test Assertions / Improve Test Coverage | [`44f033f`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/44f033f61c82e8557a4ac7fdf031a39423e5b839) | The existing `toMatchObject` check only verified the outdoor variant of the route comparison. Symmetric assertions were added to verify tunnel data and catch potential regressions. |
| **273** | [#273 [REFACTOR] Change Room Highlight Color in Color Blind Mode](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/273) | UI Improvement | [`a7d094f`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/a7d094f3ad3d63bb19d00dda16f174a8d137b472) | Poor visibility in color blind mode. The room highlight color was too similar to the building highlight color, making it very difficult to differentiate rooms from the building. |
| **267** | [#267 [REFACTOR] Extract indoor room picker logic into custom hook](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/267) | Extract Hook (Separation of Concerns / Modularization) | [`7a27ef4`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/7a27ef40687459c00b3581d591c42d6f83baba54) | Improved maintainability and readability by removing complex indoor room-picker logic from `MapScreen` and isolating it into a dedicated `useIndoorRoomPicker` hook (following SRP). |
| **266** | [#266 [REFACTOR] Replace magic number with constant for indoor room search limit](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/266) | Replace Magic Number with Constant | [`ff07321`](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/commit/ff0732153dd7713e7683330b9a8c883a5b70f838) | Improved readability by removing a hardcoded limit value (`500`) and replacing it with a clearly named `MAX_ROOM_SEARCH_RESULTS` constant. |