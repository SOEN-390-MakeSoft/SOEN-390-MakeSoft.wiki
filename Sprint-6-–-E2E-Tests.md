## E2E Test — US-5.1 & US-5.2: Outdoor Points of Interest (POIs)

**Test file:** `mobile-app\e2e\outdoor-poi.e2e.js`  
**Video:**  
https://github.com/user-attachments/assets/5da4eef6-719b-4940-bc6d-80b04cc03698

### Steps / Checks
1. Launch the app.
2. Bypass onboarding or tap **Get Started** to open the map.
3. Dismiss any initial secondary screens, such as the calendar or guide.
4. Go to the search bar and type **"restaurants"**. A list of nearby restaurants should appear.
5. Select a restaurant and get directions.
6. Verify that the POI info bottom sheet or overlay is visible.

### Expected
- The user can view a list of nearby restaurants.
- The user can interact with and select a specific outdoor POI.
- The app displays the correct identifying information, such as the name and details, for the selected POI.

**Note:** This is the only user story for which the test video only partially represents the feature. The limitation comes from the E2E test build, not from the application itself. Because of this build issue, the map does not render properly in the recording and the screen appears blank. In the live application, however, the feature works correctly and as intended. It was also validated and approved by the Product Owner during a live demo. See [Issue #296](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/296).