# Release 3 Usability Testing Report 

## Table of Contents

- [Overview of the Situation](#overview-of-the-situation)
- [Usability Testing (Release 3)](#usability-testing-release-3)
  - [Why We Revisited the Tool Choice](#why-we-revisited-the-tool-choice)
  - [Tool Comparison](#tool-comparison)
    - [1) Maze (Prototype Testing)](#1-maze-prototype-testing)
    - [2) Microsoft Clarity](#2-microsoft-clarity)
    - [3) UXCam](#3-uxcam)
    - [4) Smartlook](#4-smartlook)
  - [Final Decision: Smartlook (Quantitative Data) + Google Forms (Qualitative Data)](#final-decision-smartlook-quantitative-data--google-forms-qualitative-data)
  - [Practical Impact for Release 3](#practical-impact-for-release-3)
  - [Tool Links](#tool-links)
  - [Experimentation](#experimentation)
- [Usability Testing Analysis Report](#usability-testing-analysis-report)
  - [1. Executive Summary](#1-executive-summary)
  - [2. Methodology](#2-methodology)
    - [2.1 Test Setup](#21-test-setup)
    - [2.2 Data Sources](#22-data-sources)
    - [2.3 How Metrics Are Calculated](#23-how-metrics-are-calculated)
  - [3. Participant Overview and Raw Testing Results](#3-participant-overview-and-raw-testing-results)
    - [3.1 Smartlook Recordings](#31-smartlook-recordings)
    - [3.2 Google Form Survey Responses](#32-google-form-survey-responses)
  - [4. Tasks & Funnels Overview](#4-tasks--funnels-overview)
  - [5. Quantitative Analysis](#5-quantitative-analysis)
    - [5.1 Task Completion Rates](#51-task-completion-rates)
    - [5.2 Funnel Drop-off Analysis](#52-funnel-drop-off-analysis)
    - [5.3 Session Duration Analysis](#53-session-duration-analysis)
    - [5.4 Per-User Performance Summary](#54-per-user-performance-summary)
- [6. User Behavior Analysis](#6-user-behavior-analysis)
- [7. Qualitative Feedback Analysis](#7-qualitative-feedback-analysis)
  - [7.1 Most Confusing Tasks (Self-Reported)](#71-most-confusing-tasks-self-reported)
  - [7.2 What Users Struggled With](#72-what-users-struggled-with)
  - [7.3 Improvement Suggestions (Summary)](#73-improvement-suggestions-summary)
- [8. Key Findings](#8-key-findings)
- [9. Enhancements and Improvements](#9-enhancements-and-improvements)
- [10. Appendix](#10-appendix)
  - [10.1 Behavioral Indicators](#101-behavioral-indicators)
  - [10.2 UI Before/After Based on Usability Testing Feedback](#102-ui-beforeafter-based-on-usability-testing-feedback)
  - [10.3 Event Definitions](#103-event-definitions)

---

## Overview of the Situation

After the pilot usability testing feedback received by the teacher, it was signaled that the Maze tool we chose was not the most appropriate for this stage of usability testing, since it is more commonly used for early prototype testing. Even though Maze was eventually approved for the usability test, we decided to stay aligned with the initial feedback and go a step further in order to obtain more valuable and realistic results from the test.

This document shows the new platform comparison that was conducted, the attempts made with different tools, and the final choice and combination selected for the test. In addition, it also includes the test results, the analysis, and the improvements identified based on the findings.

---

## Usability Testing (Release 3)

To prepare for full-scale usability testing in Release 3, we re-evaluated our tool choice based on one key requirement:  
we needed to test the **running mobile app** (Expo), not only a prototype.

---

### Why We Revisited the Tool Choice

Our initial testing approach used Maze (Used for pilot testing and revised after the teacher's feedback), which worked well during prototyping.  
However, at this stage we needed runtime behavioral data from real app interactions (maps, search, navigation flows), so we compared multiple tools again.

---

### Tool Comparison

### 1) Maze (Prototype Testing)

**Pros**
- Excellent for early-stage prototype testing.
- Strong task-based metrics (success rate, time on task, misclicks, path analysis).
- Integrates well with design workflows (e.g., Figma).
- Easy to run remote unmoderated studies.

**Cons**
- Primarily focused on **prototype** flows rather than instrumentation of a live Expo mobile app.
- Not ideal for capturing runtime interactions in the implemented product.

**Why we did not use Maze for Release 3**
- Maze is best for prototype validation, but Release 3 required runtime testing in the implemented app.
- Our key usability evidence had to come from real app behavior, especially live map interactions.

---

### 2) Microsoft Clarity

**Pros**
- Useful behavioral analytics and session insights.
- Good for general web interaction analysis.

**Cons**
- Not a good fit for our Expo-based mobile testing context.
- Google Maps content did not display reliably in our testing setup.
- Important UI regions (including search input) were masked, reducing the value of usability evidence.

**Why we did not use Clarity**
- Map visibility and search observability are critical in our campus navigation app.
- Since these areas were limited in Clarity for our setup, it was not suitable for our Release 3 testing goals.

---

### 3) UXCam

**Pros**
- Designed for mobile app analytics and session recording.
- Potentially useful for in-app usability observation.

**Cons**
- Account/project setup required creator-side approval before full access.
- This introduced onboarding delay during our testing timeline.

**Why we did not use UXCam**
- Although UXCam looked promising, we could not proceed in time because we had to wait for account approval by the platform creator team.
- Due to Release 3 schedule constraints, we needed a tool that could be used immediately.

---

### 4) Smartlook 

**Pros**
- Better compatibility with our Expo development build workflow.
- Captures key map-based behavior in the running app.
- Google Maps views are visible in recordings.
- Free plan is sufficient for our current scope.

**Cons**
- Building search bar text is still masked.
- Some input-level detail is unavailable due to masking/privacy behavior.

---

### Final Decision: Smartlook (Quantitative Data) + Google Forms (Qualitative Data)

After investigating and comparing different options, we decided to use **Smartlook** for collecting quantitative usability data and **Google Forms** for collecting qualitative feedback.

We selected **Smartlook** because it offered the best overall trade-off for **Release 3**, for the following reasons:

- It captures the **most important interactions** for our project, such as map navigation, taps, and user flow behavior.
- It worked more reliably in our app-testing environment than **Microsoft Clarity**.
- It was better suited for **runtime usability testing** at this stage than **Maze**, which is stronger for prototype-based testing.
- It was available immediately, unlike **UXCam**, which required an approval waiting period.
- Its **free plan** was sufficient for our planned round of **14 usability tests (14 users)**.

Even with search-bar masking, Smartlook still provides enough actionable behavioral data for this release.

To complement the quantitative data, we also included a **Google Form** that participants could access through a **QR code** included in the testing instructions shared with them. The purpose of this form was to collect **qualitative feedback** in order to better capture users’ feelings, thoughts, frustrations, and overall impressions while using the app.

The Google Form included questions aimed at understanding:

- how easy or difficult each task felt,
- what participants found confusing,
- what features felt intuitive,
- what issues they encountered,
- and what improvements they would suggest.

This combination allowed us to collect both:
- **quantitative behavioral data** from Smartlook, and
- **qualitative user feedback** from Google Forms,

which gave us a more complete understanding of the usability of our application during Release 3.

---

### Practical Impact for Release 3

Using Smartlook allows us to:
- Run realistic remote usability testing on the implemented app.
- Collect evidence from core user journeys.
- Keep testing feasible within academic time and budget constraints.

---

## Tool Links

- Maze: [https://maze.co](https://maze.co)
- Microsoft Clarity: [https://clarity.microsoft.com](https://clarity.microsoft.com)
- UXCam: [https://uxcam.com](https://uxcam.com)
- Smartlook: [https://www.smartlook.com](https://www.smartlook.com)

### Experimentation 

- Clarity testing branch -> https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/usability_testing_clarity
- Smartlook testing branch -> https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/smartlook-docs-update

---

# Usability Testing Analysis Report

**Application:** Concordia Campus Navigation (React Native)  
**Date:** March 27, 2026  
**Participants:** 13  
**Average Session Duration:** 11m 51s  
**Platform:** Android (React Native / Expo)

---

## 1. Executive Summary

Thirteen participants completed a moderated usability test of the Concordia Campus Navigation mobile application. Participants were asked to perform 10 sequential tasks covering core features across five epics: campus maps, outdoor navigation, Google Calendar integration, indoor navigation, and outdoor points of interest.

**Key Findings:**
- **Outdoor navigation tasks (walking directions, transport modes, shuttle) achieved near-perfect completion rates (100%)**, indicating the core navigation flow is solid.
- **Outdoor POI search was the most problematic feature**, with only 23% completing the full search funnel and 38% never reaching outdoor POI directions at all.
- **Indoor room navigation had high practical completion (92%)** but the formal route preview step was often skipped - users considered the task done once the path appeared on the indoor map.
- **Calendar integration worked for most users (77-100%)** but the flow was non-obvious, with several users attempting to view their next class before connecting their calendar.
- **Accessibility features were universally discovered** but frequently toggled on/off (3-6 times per user), suggesting confusion about whether the feature was active.
- Session durations ranged from **7m 8s to 21m 43s**, with a median of **10m 28s**.

---

## 2. Methodology

### 2.1 Test Setup

Each participant was given a printed task guide with 10 scenario-based tasks to complete in sequence on an Android device running the Concordia Campus Navigation app. A prerequisite step (enabling color-blind mode) was included for participants who chose to test that feature. The simulated date/time was set to March 27 at 8:00 AM to ensure the calendar-based "next class" feature functioned consistently.  

[📄 Download Task Guide](https://github.com/user-attachments/files/26391531/MakeSoft_Usability_Testing_Guide_Final_Version.pdf?raw=1)


### 2.2 Data Sources

| Source | Description |
|--------|-------------|
| **Smartlook Event Logs** (`1.txt`–`13.txt`) | Timestamped logs of every click and custom analytics event for each user session. Custom events (prefixed with `Custom`) represent the task-specific events we instrumented; `Click` events capture raw taps; and `URL` events indicate screen or activity changes. [Smartlook Event Logs.zip](https://github.com/user-attachments/files/26490140/Smartlook.Event.Logs.zip) |
| **Session Recordings** (`recordings.csv`) | Smartlook session recording videos used to track and review participant sessions during the usability test. |
| **Post-Test Survey** (`form-responses.csv`) | Google Form responses collected immediately after each session, capturing participant demographics, color-blind mode usage, the most confusing tasks, difficulties faced, and suggested improvements. [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSdQ7mZmuoHcGEvtWDvOE9lvzucgPyoB76vKzIJCIek3n2F8pg/viewform) · [form-responses.csv](https://github.com/user-attachments/files/26490228/form-responses.csv) |

### 2.3 How Metrics Are Calculated

Smartlook records raw event logs - it does not provide pre-computed task completion rates or per-task durations. All metrics in this report are **derived from the event logs** as follows:

| Metric | How It Is Calculated |
|--------|---------------------|
| **Funnel Completion Rate** | For each task, we defined an ordered sequence of custom events (a "funnel"). A user "completes" the funnel if all events in the sequence appear in their log in the correct order at any point during the session. Completion rate = users who completed / 13. |
| **Step Drop-off Rate** | The percentage of users who triggered step N but did NOT trigger step N+1 afterward. |
| **Practical Completion** | Whether the user achieved the task's real-world goal regardless of the exact funnel event sequence. For example, a user who found an indoor room by browsing instead of searching still practically completed "Find and navigate to an indoor room." |
| **Session Duration** | Taken directly from Smartlook |
| **Confusing Task Frequency** | Count of how many participants selected each task as "most confusing" in the post-test survey. |
| **Rage Clicks** | Detected automatically by Smartlook when a user taps the same area rapidly, indicating frustration. |

---

## 3. Participant Overview and Raw Testing Results

### 3.1 Smartlook Recordings

| UID | Role | Color-Blind Mode | Session Duration | Recording |
|-----|------|------------------|------------------|-----------|
| 1 | Student | No | 10m 28s | [View](https://app.smartlook.com/play/shared/d82841df83ec4c124f88ce9e7310f3e6a0413334?time=0) |
| 2 | Student | Yes | 10m 26s | [View](https://app.smartlook.com/play/shared/bdbbb244d970b11c6b8ad9921932f193e70b4dec?time=0) |
| 3 | Student | No | 9m 54s | [View](https://app.smartlook.com/play/shared/0a0ea54f6e1b035a0d6533c82ac3dc4006f982ac?time=0) |
| 4 | Visitor | Yes | 9m 53s | [View](https://app.smartlook.com/play/shared/df51b16abf656cf728147992595d9ded50deef3e?time=0) |
| 5 | Student | No | 11m 18s | [View](https://app.smartlook.com/play/shared/a6724545b968e3153c002c7f4169da7507d1b8e6?time=0) |
| 6 | Student | No | 17m 20s | [View](https://app.smartlook.com/play/shared/db2b2087a646a4dc63b2a5240ada9516b35bec1d?time=0) |
| 7 | Student | No | 11m 59s | [View](https://app.smartlook.com/play/shared/29fe899bf26ab2be7065dfac89607936528a9e1a?time=0) |
| 8 | Student | No | 14m 27s | [View](https://app.smartlook.com/play/shared/48e58bccf1ccdbe49b986271b46ecbff2a325c9f?time=0) |
| 9 | Student | No | 12m 30s | [View](https://app.smartlook.com/play/shared/22bd850dadb08d251285b2f621791436160c8be1?time=0) |
| 10 | Staff | No | 9m 23s | [View](https://app.smartlook.com/play/shared/eda7b653450f720b6700717749f5e6b901484c16?time=0) |
| 11 | Student | No | 21m 43s | [View](https://app.smartlook.com/play/shared/5efc203d9a5482efa9af956efeec18fb8a47be21?time=0) |
| 12 | Student | No | 7m 8s | [View](https://app.smartlook.com/play/shared/000db92e3238bba396171de31e4a1eac21676675?time=0) |
| 13 | Student | Yes | 7m 38s | [View](https://app.smartlook.com/play/shared/e9249a8b20f284e9f7be927db5349e4fcf35a853?time=0) |

### 3.2 Google Form Survey Responses

| UID | Role | Color-Blind Mode | Most Confusing Task / Moment | Biggest Difficulty Faced | Suggested Improvement |
|-----|------|------------------|------------------------------|--------------------------|----------------------|
| 1 | Student | No | Task 3 - Get walking directions between two buildings; Task 7 - Find an accessible indoor route | It was hard to understand how to choose a starting position, and the accessible indoor route seemed inefficient. | Make the trip planning easier to use. |
| 2 | Student | Yes | Task 5 - Cross-campus shuttle navigation | I did not know I had to click on "cancel" right before navigation; the shuttle bus would not activate unless I clicked "cancel" when it prompted me about the floors. | Fully adapt all buttons to color-blind mode. |
| 3 | Student | No | Task 6 - Find and navigate to an indoor room | Indoor room navigation was difficult. | Make it clearer that room numbers appear when zooming in on a building. |
| 4 | Visitor | Yes | Task 2 - Switch campuses and select a building | As a non-Concordia student, locating and selecting a building was not obvious. | Add more instructions. |
| 5 | Student | No | Task 2 - Switch campuses and select a building; Task 10 - Connect calendar and go to your next class | The application was not intuitive; some buttons were not very obvious. | Make the buttons more intuitive and easier to understand. |
| 6 | Student | No | Task 2 - Switch campuses and select a building; Task 3 - Get walking directions between two buildings; Task 6 - Find and navigate to an indoor room; Task 9 - Search for a nearby outdoor POI; Task 10 - Connect calendar and go to your next class | It was hard to find the correct building when following the guide, and it was also unclear how to connect the Google Calendar schedule. | Label the buildings on the map or add a quick-start guide. |
| 7 | Student | No | Task 9 - Search for a nearby outdoor POI | The instructions for Task 9 were slightly confusing. I was not sure whether “search for a nearby POI” meant using the search bar or the map. | Improve room visibility on the map because the room color blends with the building color. |
| 8 | Student | No | Task 9 - Search for a nearby outdoor POI | I was confused about the outdoor POIs and whether they were clickable because there were not enough instructions. | Add more instructions on how to use the app. |
| 9 | Student | No | Task 3 - Get walking directions between two buildings | I did not know at first that I could zoom in to see building rooms. | Add a message telling users they can navigate inside a building and see the rooms and steps. |
| 10 | Staff | No | Task 3 - Get walking directions between two buildings; Task 6 - Find and navigate to an indoor room | Finding buildings on the map was difficult because I am not familiar with all building locations and shapes, so I had to click multiple buildings before finding the right one. | Show the building name or abbreviation directly on the map. |
| 11 | Student | No | Task 9 - Search for a nearby outdoor POI | The search feature was confusing. Typing “restaurant nearby” did not return the expected POI results; I had to type the exact word “restaurants.” | Improve POI search with a checklist, filter, or button instead of relying on exact search words. |
| 12 | Student | No | Task 3 - Get walking directions between two buildings | It was difficult to locate buildings without searching because the map did not show labels on all buildings. | Make buildings more visible on the map for users unfamiliar with the campuses. |
| 13 | Student | Yes | Task 10 - Connect calendar and go to your next class | The next class feature was not obvious. After opening the class list, it was unclear which button to press to continue. | Make the next class flow more obvious and intuitive. |

**Demographics:** 11 Students (85%), 1 Staff (8%), 1 Visitor (8%), 1 Teacher (8% - note: Teacher is UID 12 per form self-identification). 3 participants (23%) enabled color-blind mode.

---

## 4. Tasks & Funnels Overview

Each task corresponds to one Smartlook funnel. The funnel events are the custom analytics events that must fire in sequence for a task to be considered "completed" from a tracking perspective.

| # | Task (Funnel) | Funnel Events |
|---|---------------|---------------|
| 1 | Start and orient yourself | `get_started_clicked` → `locate_me_clicked` |
| 2 | Switch campuses and select a building | `campus_switched` → `building_selected` |
| 3 | Get walking directions between two buildings | `building_selected` → `building_directions_tapped` → `navigation_opened` → `transport_mode_selected` → `route_preview_opened` |
| 4 | Compare underground vs outdoor walking route | `navigation_opened` → `transport_mode_selected` → `walking_variant_selected` → `route_preview_opened` |
| 5 | Cross-campus shuttle navigation | `navigation_opened` → `transport_mode_selected` → `route_preview_opened` |
| 6 | Find and navigate to an indoor room | `indoor_room_searched` → `indoor_map_activated` → `indoor_room_selected` → `indoor_navigate_tapped` → `route_preview_opened` |
| 7 | Find an accessible indoor route | `accessible_route_toggled` → `indoor_navigate_tapped` → `route_preview_opened` |
| 8 | Find indoor points of interest | `indoor_poi_category_filtered` → `indoor_poi_tapped` |
| 9 | Search for a nearby outdoor POI | `outdoor_poi_searched` → `outdoor_poi_selected` → `outdoor_poi_directions_tapped` |
| 10 | Connect calendar and go to your next class | `calendar_modal_opened` → `calendar_connected` → `next_class_info_clicked` → `next_class_directions_tapped` → `next_class_go_tapped` |

---

## 5. Quantitative Analysis

### 5.1 Task Completion Rates

| # | Task (Funnel) | Funnel Completion | Practical Completion | Notes |
|---|---------------|:-----------------:|:--------------------:|-------|
| 1 | Start and orient yourself | **13/13 (100%)** | 13/13 (100%) | All users tapped "Get Started" and located themselves. |
| 2 | Switch campuses and select a building | **5/13 (38%)** | 13/13 (100%) | `building_selected` only fires when tapping a building polygon for its info card. Most users interacted with buildings through other UI paths (e.g., direct directions), so the funnel under-counts. All 13 users successfully switched campuses and interacted with a building. |
| 3 | Get walking directions between two buildings | **13/13 (100%)** | 13/13 (100%) | All users completed the full navigation flow from building selection through route preview. |
| 4 | Compare underground vs outdoor walking route | **13/13 (100%)** | 13/13 (100%) | All users selected walking mode and explored underground/outdoor variants. |
| 5 | Cross-campus shuttle navigation | **13/13 (100%)** | 13/13 (100%) | All users selected a transport mode and viewed a cross-campus route preview. |
| 6 | Find and navigate to an indoor room | **6/13 (46%)** | 12/13 (92%) | 12 users searched for and navigated to an indoor room, but only 6 triggered `route_preview_opened` afterward - the rest saw the path on the indoor map and considered the task done. U3 found rooms by browsing instead of searching. |
| 7 | Find an accessible indoor route | **3/13 (23%)** | 13/13 (100%) | All 13 users toggled the accessible route option. The strict funnel (toggle → navigate → route preview in that specific order) rarely matched because users toggled accessibility and navigated in separate task contexts. |
| 8 | Find indoor points of interest | **11/13 (85%)** | 13/13 (100%) | U7 and U11 filtered POI categories but did not tap a specific POI after filtering. All 13 users interacted with indoor POIs in some form. |
| 9 | Search for a nearby outdoor POI | **3/13 (23%)** | 8/13 (62%) | Only 7 users used the search bar for outdoor POIs; of those, only 3 completed the full search → select → directions flow. 5 additional users found outdoor POIs by browsing the map. 5 users never got outdoor POI directions at all. |
| 10 | Connect calendar and go to your next class | **10/13 (77%)** | 13/13 (100%) | U3 and U4 had pre-connected calendars (skipping the `calendar_connected` event). U6 completed the goal but in a disorganized order. All 13 users ultimately reached `next_class_go_tapped`. |

### 5.2 Funnel Drop-off Analysis

#### Task 1 - Start and orient yourself (Funnel)

| Step | Event | Users Reaching | Drop-off |
|------|-------|:--------------:|:--------:|
| 1 | `get_started_clicked` | 13 | - |
| 2 | `locate_me_clicked` | 13 | 0% |

No drop-off. All users completed onboarding and located themselves on the map.

#### Task 2 - Switch campuses and select a building (Funnel)

| Step | Event | Users Reaching | Drop-off |
|------|-------|:--------------:|:--------:|
| 1 | `campus_switched` | 13 | - |
| 2 | `building_selected` | 5 | 62% |

The 62% drop-off is a **tracking artifact**, not a usability failure. The `building_selected` event only fires when a user taps a building polygon to open the info card. Most users reached buildings through the search bar or other navigation flows that trigger `building_directions_tapped` directly. All 13 users successfully interacted with buildings after switching campuses.

#### Task 6 - Find and navigate to an indoor room (Funnel)

| Step | Event | Users Reaching | Drop-off |
|------|-------|:--------------:|:--------:|
| 1 | `indoor_room_searched` | 12 | 8% (U3 browsed) |
| 2 | `indoor_map_activated` | 12 | 0% |
| 3 | `indoor_room_selected` | 12 | 0% |
| 4 | `indoor_navigate_tapped` | 12 | 0% |
| 5 | `route_preview_opened` | 6 | **50%** |

The 50% drop-off at the final step reveals a UX insight: after tapping "Navigate" on an indoor room, the path is drawn directly on the indoor map. Half the users considered the task complete at that point and did not proceed to open the formal route preview screen.

#### Task 9 - Search for a nearby outdoor POI (Funnel)

| Step | Event | Users Reaching | Drop-off |
|------|-------|:--------------:|:--------:|
| 1 | `outdoor_poi_searched` | 7 | **46% never searched** |
| 2 | `outdoor_poi_selected` | 4 | 43% |
| 3 | `outdoor_poi_directions_tapped` | 3 | 25% |

This task had the **highest overall drop-off**. 6 users (46%) never used the search bar for outdoor POIs - some found POIs by browsing the map, others could not figure out the search. Of those who searched, many struggled with keyword matching (e.g., typing "restaurant nearby" instead of "restaurants").

#### Task 10 - Connect calendar and go to your next class (Funnel)

| Step | Event | Users Reaching | Drop-off |
|------|-------|:--------------:|:--------:|
| 1 | `calendar_modal_opened` | 13 | - |
| 2 | `calendar_connected` | 11 | 15% (2 pre-connected) |
| 3 | `next_class_info_clicked` | 11 | 0% |
| 4 | `next_class_directions_tapped` | 11 | 0% |
| 5 | `next_class_go_tapped` | 10 | 9% |

The 15% drop at step 2 is because U3 and U4 had pre-connected calendars. U6 completed all steps but in a non-sequential order, causing the strict funnel to not register completion.

### 5.3 Session Duration Analysis

| Metric | Value |
|--------|-------|
| **Mean** | 11m 51s |
| **Median** | 10m 28s |
| **Shortest** | 7m 8s (U12) |
| **Longest** | 21m 43s (U11) |
| **Std. Deviation** | ~4m 5s |

**Distribution:**

| Duration Range | Users | UIDs |
|---------------|:-----:|------|
| Under 8m | 1 | U12 |
| 8m – 10m | 3 | U13, U10, U4 |
| 10m – 12m | 4 | U3, U2, U1, U5 |
| 12m – 15m | 3 | U7, U9, U8 |
| Over 15m | 2 | U6, U11 |

Users who took significantly longer (U6: 17m 20s, U11: 21m 43s) exhibited extensive exploration behavior and struggled with multiple tasks. Users who finished fastest (U12: 7m 8s, U13: 7m 38s) followed a focused, efficient workflow.

### 5.4 Per-User Performance Summary

| UID | Role | CB | Session | T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 | T10 | Rage Clicks | Confusing Tasks (Self-Reported) |
|-----|------|----|---------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:---:|:-----------:|-------------------------------|
| 1 | Student | No | 10m 28s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 0 | T3, T7 |
| 2 | Student | Yes | 10m 26s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 0 | T5 |
| 3 | Student | No | 9m 54s | ✓ | ✓ | ✓ | ✓ | ✓ | ~ | ✓ | ✓ | ~ | ~ | 0 | T6 |
| 4 | Visitor | Yes | 9m 53s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ~ | ~ | 0 | T2 |
| 5 | Student | No | 11m 18s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ~ | ✓ | 0 | T2, T10 |
| 6 | Student | No | 17m 20s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ~ | 0 | T2, T3, T6, T9, T10 |
| 7 | Student | No | 11m 59s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ~ | ✓ | ✓ | 0 | T9 |
| 8 | Student | No | 14m 27s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ~ | ✓ | 0 | T9 |
| 9 | Student | No | 12m 30s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | 0 | T3 |
| 10 | Staff | No | 9m 23s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ~ | ✓ | 1 | T3, T6 |
| 11 | Student | No | 21m 43s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ | 0 | T9 |
| 12 | Student | No | 7m 8s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | 1 | T3 |
| 13 | Student | Yes | 7m 38s | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | 1 | T10 |

**Legend:** ✓ = Completed (goal achieved) | ~ = Partial (attempted but incomplete or used alternative path) | ✗ = Not completed

**Completion totals (practical):**

| Task | Completed (✓) | Partial (~) | Not Completed (✗) | Goal Achievement Rate |
|------|:---------:|:------:|:--------------:|:-----:|
| T1 - Start and orient | 13 | 0 | 0 | **100%** |
| T2 - Switch campus & building | 13 | 0 | 0 | **100%** |
| T3 - Walking directions | 13 | 0 | 0 | **100%** |
| T4 - Underground vs outdoor | 13 | 0 | 0 | **100%** |
| T5 - Shuttle navigation | 13 | 0 | 0 | **100%** |
| T6 - Indoor room navigation | 11 | 2 | 0 | **85%** |
| T7 - Accessible indoor route | 13 | 0 | 0 | **100%** |
| T8 - Indoor POI | 11 | 2 | 0 | **85%** |
| T9 - Outdoor POI | 3 | 5 | 5 | **62%** |
| T10 - Calendar + next class | 11 | 2 | 0 | **85%** |

---

## 6. User Behavior Analysis

This section summarizes each participant's session behavior based on their Smartlook event log. Observations focus on how users approached tasks, where they hesitated or explored, and any signs of frustration.

### User 1 (Student, 10m 28s)
Completed all 10 tasks. Started quickly (26s to orient). Showed careful exploration during walking directions - tried multiple walking variant switches (4+ times) before settling. During indoor navigation, explored many floors (7 floor changes) and toggled the accessible route 5 times, suggesting the toggle feedback was not clear. Outdoor POI search was efficient (search → select → directions in 16s). Calendar task was slightly out of order - tapped "Directions" before "Info" - but self-corrected.

### User 2 (Student, 10m 26s, Color-Blind Mode)
Efficient session with color-blind mode enabled from the start. Completed all tasks without restarts or rage clicks. Compared multiple walking variants. Indoor navigation included accessible route exploration with multiple toggles. Outdoor POI flow was well-executed. Calendar connection was smooth. Self-reported difficulty with the shuttle task (T5), noting confusion about the "cancel" prompt before shuttle activation.

### User 3 (Student, 9m 54s)
Very fast user - oriented in just 4s. Notably did NOT use the search bar for indoor rooms; instead browsed the indoor map, scrolled to the correct floor, and tapped rooms directly. This was efficient for this user but bypassed the search funnel. Similarly found outdoor POIs by browsing rather than searching. Calendar was pre-connected, so the connection step was skipped. Attempted to view next class info before opening the calendar modal, suggesting the expected flow was not intuitive.

### User 4 (Visitor, 9m 53s, Color-Blind Mode)
Non-Concordia visitor who self-reported difficulty identifying buildings. Navigated back to the welcome screen mid-task (get_started at 0:54), suggesting momentary disorientation. Good navigation flow once oriented. Indoor POI exploration was thorough (tapped 5 POIs across multiple categories). No outdoor POI search events - found POIs by browsing. Calendar was pre-connected. Toggled color-blind mode on and off during the session (8:11 and 8:44).

### User 5 (Student, 11m 18s)
Had a rough start - the app appeared unresponsive for the first 2 minutes, leading to 2 app restarts before productive testing began at ~2:15. Once restarted, completed tasks efficiently. Multiple color-blind toggles in quick succession (3 toggles in 18s). Struggled briefly with the campus switch task. Calendar flow required disconnecting and reconnecting. Self-reported T2 and T10 as confusing.

### User 6 (Student, 17m 20s - Longest Session)
This user had the most difficulty overall, self-reporting 5 of 10 tasks as confusing (T2, T3, T6, T9, T10). Spent significant time exploring - 8+ campus switches in the first few minutes. Walking variant comparison involved 4+ rapid variant switches without settling. Indoor room navigation included many extra steps. Outdoor POI: searched and selected a POI but never tapped directions - the only user to reach selection without completing directions. Calendar task was the most disorganized: opened modal, disconnected, reconnected, attempted next class in the wrong order, and repeated steps. Despite difficulties, eventually achieved most task goals.

### User 7 (Student, 11m 59s)
Fast start (30s to orient). Good overall navigation flow. Indoor room search and navigation completed efficiently. Spent considerable time filtering indoor POI categories (8:17–8:48, over 30s of continuous filtering) but **never tapped a POI after filtering**, indicating the filtered results may not have been clear or tappable. Outdoor POI search was successful (two search-select-directions cycles). Calendar required visiting the Google Calendar instructions page first, then completing the connection.

### User 8 (Student, 14m 27s)
Session was split by an unproductive first segment (0:00–7:10) filled with generic clicks and no custom events, followed by an app restart at 7:10 and productive testing from 7:11 onward. Effective testing time was approximately 7 minutes. After restart, completed tasks efficiently. Indoor navigation and POI exploration were smooth. No outdoor POI search - found directions by browsing. Calendar flow was straightforward.

### User 9 (Student, 12m 30s)
Thorough explorer - 6 campus switches in the first 3 minutes while getting oriented. Multiple building direction attempts before settling on a route. Indoor room navigation was successful with floor changes. Outdoor POI was the biggest struggle: searched 3 times but never selected or got directions, indicating the search results were confusing or unhelpful. Calendar was completed with minor repetition (connected twice).

### User 10 (Staff, 9m 23s)
Quick start (7s to orient). As a staff member, self-reported difficulty identifying buildings by their shapes on the map. Had a **rage click** at 5:20 during building/campus exploration - likely frustration finding the correct building. Indoor navigation was thorough with multiple room selections. Indoor POI completed. No outdoor POI search. Calendar completed efficiently. Toggled color-blind mode near the end of the session. Self-reported T3 and T6 as confusing.

### User 11 (Student, 21m 43s - Second Longest)
The longest session by a significant margin. Exhibited extensive exploration: 9+ campus switches in the first 2 minutes, 7+ indoor_map_activated events, and many building direction attempts across different buildings. Indoor room search happened early (3:09) but actual indoor navigation did not occur until 15:20 - a 12-minute gap filled with other exploration. Filtered indoor POI categories at 16:26 but **did not tap any POI**. Outdoor POI: searched twice (19:41, 19:45) but never selected or got directions. Calendar was completed successfully at the 20-minute mark. This user appeared to explore exhaustively before committing to actions.

### User 12 (Student, 7m 8s - Fastest)
Most efficient participant. Oriented in 19s. Completed walking directions, variants, shuttle, indoor room, accessible route, and indoor POI within the first 6 minutes. Had a **rage click** at 6:44 in the calendar area - brief frustration finding the next class button. Calendar was completed efficiently (6:14–6:54). Outdoor POI was the last task attempted (search at 7:05) but the session ended before completing it - the final event in the log.

### User 13 (Student, 7m 38s, Color-Blind Mode)
Second fastest. Enabled color-blind mode immediately (0:46). One of only 5 users who triggered `building_selected` (at 1:09), indicating they tapped a building polygon to view its info card - a complete funnel-2 flow. Efficient navigation. Multiple accessible route toggles (6 in 10s at 4:39–4:49) suggesting confusion about the toggle state. Had a **rage click** at 7:11 near the calendar/next class area. No outdoor POI events - this task was skipped entirely.

---

## 7. Qualitative Feedback Analysis

### 7.1 Most Confusing Tasks (Self-Reported)

| Task | # Users Who Found It Confusing | Percentage |
|------|:-----:|:---------:|
| T3 - Get walking directions | 5 | 38% |
| T9 - Outdoor POI | 4 | 31% |
| T6 - Indoor room navigation | 3 | 23% |
| T10 - Calendar + next class | 3 | 23% |
| T2 - Switch campus & building | 3 | 23% |
| T7 - Accessible indoor route | 1 | 8% |

### 7.2 What Users Struggled With

From the open-ended survey responses, four common challenges stood out:

**1. Finding buildings on the map (6 mentions)**  
Users reported difficulty finding specific buildings because the map does not label most buildings. They had to guess and tap multiple buildings before finding the right one.  
> *"It was hard to find the correct building when following the usability testing guide"* - U6  
> *"I had to click on multiple buildings before finding the right one"* - U10  
> *"I would find a way to make the buildings more visible on the map"* - U12

**2. Unclear buttons and navigation flow (5 mentions)**  
Several users found the app's buttons unclear, especially around the navigation start point selection, the indoor room discovery, and the next class feature.  
> *"The application was not intuitive, some buttons are not very obvious"* - U5  
> *"It was not clear which button I was supposed to click"* - U13  
> *"It was hard to understand how to choose a starting position"* - U1

**3. Outdoor POI search confusion (4 mentions)**  
Users expected natural language search ("restaurant nearby") but the app required exact category keywords ("restaurants"). The distinction between searching via the search bar vs. browsing the map was also unclear.  
> *"When I typed 'restaurant nearby' it did not give me the POI results I was expecting"* - U11  
> *"I wasn't sure if that meant to enter in the search bar or by searching on the map"* - U7  
> *"I was confusing if they were clickable or not"* - U8

**4. Calendar and next class flow (3 mentions)**  
The flow from calendar connection to viewing the next class and getting directions required multiple non-obvious steps. Users were unsure which button to press after seeing the class list.  
> *"Once I clicked on the calendar connection, I could see the list of classes, but when I clicked on my next class, nothing happened"* - U13  
> *"I didn't know I had to click on 'cancel' right before navigation"* - U2

### 7.3 Improvement Suggestions (Summary)

| Suggestion | Frequency |
|------------|:---------:|
| Add building labels/names on the map | 4 |
| Make buttons and actions more intuitive | 3 |
| Improve outdoor POI search (filters/checklist instead of keyword search) | 2 |
| Add a quick-start guide or onboarding tutorial | 2 |
| Improve indoor room visibility (contrast with building color) | 1 |
| Fully adapt all UI elements for color-blind mode | 1 |

---

## 8. Key Findings

### Finding 1: Core navigation is solid, but discovery is hard
Tasks 1, 3, 4, and 5 all achieved 100% completion. Once users found the right building and opened the navigation flow, the direction-generation pipeline (transport mode selection, walking variant comparison, route preview, step-by-step directions) worked reliably. The difficulty lies in **getting to** the navigation flow - identifying and selecting the correct building on the map was the most commonly reported struggle.

### Finding 2: Outdoor POI is the weakest feature
Task 9 had the lowest completion rate across every metric: 23% funnel completion, 62% practical completion, and 31% self-reported confusion. The root causes are: (a) the search bar requires exact category keywords, (b) users expected natural-language or filter-based POI discovery, and (c) the POI markers on the map were not obviously interactive.

### Finding 3: Indoor navigation works but the route preview step is unnecessary for most users
92% of users successfully found and navigated to an indoor room, but only 46% opened the route preview screen afterward. The indoor map already showed the path, which most users found sufficient. The route preview adds an extra step that users don't feel they need for indoor navigation.

### Finding 4: Accessible route toggle lacks clear feedback
All 13 users found and toggled the accessible route option, proving excellent discoverability. However, the average user toggled it **3.5 times**, with some toggling up to 6 times in 10 seconds. This repeated toggling indicates users were unsure whether the feature was active or what changed visually when they toggled it.

### Finding 5: Calendar-to-next-class flow needs stronger guidance
While 100% of users ultimately reached the "Go" button for their next class, the path was often non-sequential. Multiple users tried to view next class info before connecting their calendar, attempted "Directions" before "Go", or needed to disconnect and reconnect their calendar. The 3 rage clicks in this area further confirm frustration.

### Finding 6: Session length strongly correlates with difficulty
The two longest sessions (U6: 17m 20s, U11: 21m 43s) came from users who self-reported the most confusion (5 and 1 confusing tasks respectively) and had the most exploration events (campus switches, building attempts, repeated indoor map activations). The two shortest sessions (U12: 7m 8s, U13: 7m 38s) came from users who followed a focused, sequential workflow.

---

## 9. Enhancements and Improvements

The following four tasks  represent the most impactful improvements identified through this analysis.

### Enhancement 1: [Add building labels or clearer building identification](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/312)

**As a** user trying to navigate on campus, **I want** buildings to be clearly labeled or easier to identify on the map **so that** I can quickly find the correct destination without randomly tapping multiple buildings.

Finding buildings was the most frequently reported challenge in both the survey and the session analysis. Six users explicitly mentioned struggling to locate the correct building, and tasks involving building selection (especially T2 and T3) frequently involved repeated campus switching, map exploration, and trial-and-error tapping. Adding visible building labels, abbreviations, or a clearer selection/highlight state would make the navigation entry flow much easier.

### Enhancement 2: [Replace exact-keyword outdoor POI search with visible filter options](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/313)

**As a** user looking for nearby places, **I want** to choose POI categories from visible options instead of guessing the correct keyword **so that** I can find places like restaurants or cafes more easily.

Outdoor POI (T9) had the lowest completion of any task: only 23% completed the full funnel and 38% of users never reached POI directions at all. The main problem is that the current search bar requires users to type exact category keywords (e.g., "restaurants"), but users naturally typed phrases like "restaurant nearby" and got no results. Many users did not even attempt the search and instead tried to find POIs by browsing the map. Replacing the keyword search with a toggle menu or checklist of supported categories (restaurants, cafes, pharmacies, etc.) would let users see what is available and select with a single tap.

### Enhancement 3: [Make it clear that zooming in reveals indoor details](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/314)

**As a** user exploring buildings, **I want** a visual indicator that I can zoom in to see room numbers and indoor details **so that** I do not miss this feature.

Indoor room navigation (T6) had 92% practical completion, but several users struggled because they did not realize that room numbers and floor details only become visible when zooming into a building. U3 discovered this by accident and found rooms by browsing, while U10 noted they "only noticed labels on EV and Vanier Library." U11 spent over 12 minutes between first searching for a room and actually navigating to it. A tooltip, prompt, or subtle animation encouraging users to zoom in when they tap a building would help users discover the indoor map without confusion.

### Enhancement 4: [Add an onboarding guide to introduce app features](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/315)

**As a** first-time user, **I want** a brief walkthrough of the app's main features when I open it **so that** I understand how to use each functionality before starting.

Several users showed signs of confusion in the first minutes of their session. U5 and U8 both had unproductive starts lasting over 2 minutes before restarting the app. U6, who had the longest session at 17m 20s, self-reported 5 out of 10 tasks as confusing. Multiple users attempted actions in the wrong order (e.g., checking next class before connecting the calendar) because they did not know the expected flow. A short "Get Started" setup screen, shown on first launch, that walks users through the key features (campus switching, navigation, indoor maps, calendar connection, POI search) would reduce initial confusion and help users complete tasks more efficiently from the beginning.

---

## 10. Appendix

### 10.1 Behavioral Indicators

#### Rage Clicks Detected

| UID | Timestamp | Context |
|-----|-----------|---------|
| 10 | 5:20 | During campus/building exploration, frustrated while trying to find the correct building |
| 12 | 6:44 | In the calendar/next class area, frustrated while trying to find the Next Class button |
| 13 | 7:11 | In the calendar/next class area, showed similar frustration with the Next Class flow |


### 10.2 UI Before/After Based on Usability Testing Feedback

The following UI improvements were implemented after Release 3 usability testing:

#### 1. Building labels added on the map
Addressed repeated difficulty identifying buildings during campus exploration and navigation tasks.

<p align="center">
  <img src="https://github.com/user-attachments/assets/875b254f-441e-46ac-9eb1-e06636c77e3c" alt="Building labels added on the map" width="900" />
</p>

#### 2. Outdoor POI keyword search replaced with visible category filters
Addressed confusion caused by exact-keyword matching in outdoor POI search.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1875cd0e-667e-4584-8136-7f18196939fb" alt="Outdoor POI category filters" width="900" />
</p>

#### 3. Zoom-in hint added for indoor room discovery
Addressed the fact that several users did not realize indoor details appear only after zooming in.

<p align="center">
  <img src="https://github.com/user-attachments/assets/64563372-c92a-45b5-a88b-eb537407963b" alt="Zoom-in hint for indoor room discovery" width="900" />
</p>

#### 4. Onboarding guide added for first-time users
Addressed early-session confusion and helped introduce the app’s main features more clearly.

<p align="center">
  <img src="https://github.com/user-attachments/assets/17f3e085-63dd-468c-82a1-6df536fa7e57" alt="Onboarding guide for first-time users" width="900" />
</p>

### 10.3 Event Definitions
| Event Name | Description |
|---|---|
| `get_started_clicked` | The user taps the **"Get Started"** button on the welcome screen to enter the map. |
| `locate_me_clicked` | The user taps the location/GPS button to center the map on their current position. |
| `campus_switched` | The user taps the campus toggle to switch between SGW and Loyola campuses. |
| `building_selected` | The user taps on a building polygon on the map, opening the building info card. |
| `building_directions_tapped` | The user taps the **"Directions"** button on the building info card. |
| `navigation_opened` | The navigation panel opens with start/destination fields and transport options. |
| `transport_mode_selected` | The user taps a transport mode icon: walking, driving, transit, or shuttle. |
| `walking_variant_selected` | The user selects between **"outdoor"** and **"underground tunnel"** walking route options. |
| `route_preview_opened` | The route preview screen opens, showing the route on the map with trip details. |
| `indoor_map_activated` | The indoor map overlay appears when the user zooms into a building. |
| `indoor_room_searched` | The user types a room number in the search bar and a matching indoor room is found. |
| `indoor_room_selected` | The user taps on a specific room on the indoor map or from search results. |
| `indoor_navigate_tapped` | The user taps the **"Navigate"** button on the indoor room info bubble. |
| `accessible_route_toggled` | The user taps the accessibility icon to toggle step-free/accessible routing on or off. |
| `indoor_poi_category_filtered` | The user taps a POI category filter, such as washrooms, elevators, or water fountains, on the indoor map. |
| `indoor_poi_tapped` | The user taps on a specific indoor POI marker on the map. |
| `outdoor_poi_searched` | The user types a POI category keyword, such as **"restaurants"**, in the search bar. |
| `outdoor_poi_selected` | The user taps on a specific outdoor POI from the search results list. |
| `outdoor_poi_directions_tapped` | The user taps the **"Directions"** button on the outdoor POI info card. |
| `calendar_modal_opened` | The user opens the Google Calendar connection modal from the menu or next class panel. |
| `calendar_connected` | The user submits their Google Calendar iCal URL and the calendar is successfully linked. |
| `next_class_info_clicked` | The user taps on the next class card to view class details such as room, time, and building. |
| `next_class_directions_tapped` | The user taps **"Directions"** on the next class card to generate a route to the classroom. |
| `next_class_go_tapped` | The user taps **"Go"** to start navigation to their next class. |