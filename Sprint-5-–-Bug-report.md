# Defect Tracking Report – Sprint 5

## Overview

This report summarizes all defects identified and resolved during Sprint 5. Bugs were tracked using GitHub Issues and labeled with `bug`. Only issues associated with the **Sprint 5 milestone** are included.

## Sprint 5 Closed Bugs

All Sprint 5 bug reports can be accessed using the following GitHub query link:

🔗 **Sprint 5 Closed Bugs**  
[https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Abug+milestone%3A"Sprint+5"](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Abug+milestone%3A%22Sprint+5%22+is%3Aclosed)

A review of the Sprint 5 milestone indicates that all bug issues linked to this milestone have been successfully addressed and closed.

## Defect Summary & Analysis

During Sprint 5, defects primarily focused on **final feature integration**, **edge-case handling**, and **stability improvements** across both indoor and outdoor navigation flows, particularly focusing on multi-building routing and iOS-specific anomalies.

### Key Issues Resolved in Sprint 5

- **Cross-Building Indoor Navigation:** 
  - Fixed issues where navigating from a room in one building to a room in another failed or stopped at the destination building entrance rather than the target room ([#284](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/284), [#281](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/281), [#270](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/270)).
  - Corrected an issue where the destination field became locked after selecting an indoor room ([#261](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/261)).
- **Accessibility Logic:** 
  - Fixed an issue where the accessibility mode still routed users via escalators instead of restricting pathways to elevators ([#276](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/276)).
- **Map & UI Inconsistencies (iOS & General):** 
  - Resolved inconsistent behavior with Points of Interest (POIs) and visibility filtering on iOS ([#271](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/271)).
  - Addressed a bug causing rooms to visually disappear after being tapped on iOS indoor maps ([#262](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/262)).
  - Fixed an issue where JMSB rooms were completely invisible upon zooming into the building ([#269](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/269)).
- **Configuration Errors:** 
  - Restored correct API host ports after an incorrect configuration caused the mobile app to fail connecting to the backend ([#282](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/282)).

### Impact & Discovery
Most defects were discovered and reported during **Pull Request (PR) reviews, system testing, and final validation phases**, where multiple features (e.g., indoor navigation, POIs, and routing) interacted simultaneously. This stage revealed integration-related issues that were not apparent during earlier isolated feature development. 

All issues were tracked using GitHub with milestone and label metadata, ensuring full traceability from identification to resolution. The systematic handling of these defects contributed significantly to improving overall application reliability and readiness for final delivery.