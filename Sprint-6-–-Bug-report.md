# Defect & Usability Enhancement Report – Sprint 6

## Overview

This report summarizes all defects identified and resolved, as well as critical user experience enhancements implemented during Sprint 6. Issues were tracked using GitHub Issues and associated with the **Sprint 6 milestone**.

## Sprint 6 Closed Bugs & Enhancements

All Sprint 6 bug reports can be accessed using the following GitHub query link:

🔗 **Sprint 6 Closed Bugs**  
[https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Abug+milestone%3A"Sprint+6"+is%3Aclosed](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues?q=label%3Abug+milestone%3A%22Sprint+6%22+is%3Aclosed)

A review of the Sprint 6 milestone indicates that all bug issues and usability tasks linked to this milestone have been successfully addressed and closed.

## Defect Summary & Analysis

During Sprint 6, engineering efforts primarily focused on **accessibility enhancements**, **UI marker behavior**, **React component lifecycle stability**, and **resolving usability friction**. As this was the final polishing sprint, the bugs and tasks addressed were mostly edge cases and UX improvements discovered during final usability testing and rigorous PR reviews.

### Key Bugs Resolved in Sprint 6

- **Map & UI Interactions:** 
  - Fixed a critical UI issue where selecting an outdoor POI category failed to display any corresponding POI markers on the map ([#330](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/330)).
- **Accessibility (A11y) Improvements:** 
  - Resolved an accessibility issue where building label markers were incorrectly treated as interactive buttons by screen readers (like VoiceOver and TalkBack). They are now properly exposed as non-tappable, informational text ([#323](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/323)).
  - Fixed an issue where the `POIMarker` component used a static color and failed to respond when the user toggled the colorblind mode setting ([#307](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/307)).
- **Component Lifecycle & Stability:** 
  - Addressed a missing cleanup routine for asynchronous side-effects (`reverseGeocodeAsync`) in the outdoor POI logic. This prevents a potential memory leak and the "setState on unmounted component" React warning if the component unmounts before the promise resolves ([#310](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/310)).

### Usability Testing Feedback & Enhancements (UT-6.1)

In addition to traditional bug fixes, our final usability testing sessions revealed areas where users experienced friction. To address this feedback, the following enhancement tasks were treated with high priority and successfully implemented:

- **Onboarding & Discovery:** 
  - Created an onboarding guide for first-time users to explain core navigation features immediately upon opening the app ([#315](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/315)).
  - Added a "zoom-in" visual hint to help users organically discover how to trigger the indoor map views ([#314](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/314)).
- **Map Readability & Search:** 
  - Displayed building abbreviations directly on the map markers, allowing users to orient themselves at a glance without having to tap for more info ([#312](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/312)).
  - Implemented a POI category selector for the outdoor search, drastically streamlining how users find specific amenities like parking or food ([#313](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/313)).

### Impact & Discovery
Most defects and enhancements during this sprint were discovered during **final usability testing (UT-6.1)**, **copilot-assisted PR reviews**, and **system stabilization phases**. Because Sprint 6 focused heavily on refactoring and polish, testing revealed subtle interaction issues (like screen reader behaviors and reactive state anomalies) and UX bottlenecks rather than large-scale feature blockers. 

All issues were tracked using GitHub with milestone and label metadata, ensuring full traceability from identification to resolution. Resolving these final bugs and usability concerns ensured a highly stable, accessible, and intuitive application ready for final delivery.