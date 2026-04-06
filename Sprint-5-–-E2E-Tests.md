Tool: 
* Detox (Android emulator)

Run:
* npm run detox:build:android
* npm run detox:test:android

---

E2E Test — US‑4.1 Locate rooms on an indoor map

Test file: mobile-app\e2e\indoor-room.e2e.js

Steps / Checks:
1. Launch app
2. Tap **Get Started** to open the map
3. Search for room **H-822** and select it
4. Verify room info and the **Navigate here** button are visible

Expected:
- [ ] User can search and select specific room for navigation.
- [ ] User can see the room info.
- [ ] App shows Navigation button with label **Navigate here**.

Video: https://github.com/user-attachments/assets/7989fb62-67c2-43ff-8f5e-d66e3d86cac6

---

E2E Test — US‑4.2 Find the shortest indoor path

Test file: mobile-app\e2e\indoor-path.e2e.js

Steps / Checks:
1. Launch app
2. Tap **Get Started** to open the map
3. Set location in **H-811** (current location)
4. Search for room **H-822** and select it
5. Tap **Navigate here** to open indoor navigation
6. Select **Floor 8** and confirm **H-811** if prompted
7. Verify indoor route steps are shown

Expected:
- [ ] User can set their location at a specific room.
- [ ] User can search, select specific room, and click on **Navigate here**.
- [ ] User can select floor number and confirm room number in indoor navigation.
- [ ] User can see indoor route steps.

Video: https://github.com/user-attachments/assets/39337368-5ae4-4f40-bd77-46414b3e5772  

---  

E2E Test — US‑4.3 Use accessible indoor routes

Test file: mobile-app\e2e\indoor-accessible.e2e.js

Steps / Checks:
1. Launch app and open map
2. Set location near Webster Library (LB building)
3. Search for room **H-838** and open indoor navigation
4. Scroll navigation steps
5. Tap **Accessible Route**

Expected:
- [ ] User can set their location near campus buildings to later do indoor navigation.
- [ ] User can search, and select specific room to go to.
- [ ] User can see indoor route steps when selecting a room.
- [ ] User can click on **Accessible Route** and see an accessible route.

Video: https://github.com/user-attachments/assets/998c0ceb-ba01-44c0-a89b-b627c5573eea

---  

E2E Test — US‑4.4 View indoor points of interest

Test file: mobile-app\e2e\indoor-poi.e2e.js

Steps / Checks:
1. Launch app.
2. Tap Get Started to open the map.
3. If the Classes calendar connection prompt appears, connect the calendar and close the modal.
4. Wait until the campus map is visible.
5. Tap the search input and search for H-822.
6. Select the first search result to open indoor mode for H-822.
7. Verify that indoor POI filter chips are displayed.
8. If the room info card appears, close it.
9. Tap the Washrooms filter.
10. Tap the Elevators filter.
11. Tap the Water fountains filter.

Expected:
- [ ] App opens successfully and displays the campus map.
- [ ] User can searching a room as it opens indoor mode.
- [ ] Indoor POI filter chips are visible.
- [ ] User can tap POI filters such as Washrooms, Elevators, and Water fountains.
- [ ] Room details card for the selected room may appear and can be closed.


Video: https://github.com/user-attachments/assets/4d56e91b-cbae-4800-a001-33e8822af4c8  

---  

E2E Test — US‑4.5 Tunnel navigation

Test file: mobile-app\e2e\tunnel-navigation.e2e.js

Steps / Checks:
1. Launch app and open the map
2. Ensure Classes calendar is connected (if prompted)
3. Tap the **Pavillon EV** quick-pick card
4. Open **Directions**
5. Select floor **8** and confirm **Yes** if prompted
6. Select the **Underground** walking option
7. Tap **Directions**

Expected:
- [ ] App opens successfully and displays the campus map.
- [ ] User can click on a quick-pick card and open directions.
- [ ] User can select a floor.
- [ ] User can view and see directions to go to destination from underground.


Video: https://github.com/user-attachments/assets/7821d807-9b62-4449-b290-6d960f4f0d8f

---  

E2E Test — US‑4.6 End-to-end navigation

Test file: e2e/indoor-end-to-end.e2e.js

Steps / Checks
1. Launch the app and open the map.
2. Ensure the **Classes** calendar is connected if prompted.
3. Wait for the campus map to be visible.
4. Search for **MB-S2.210** and select the first result.
5. Verify the room info bubble appears.
6. Tap **Navigate here**.
7. Select **Floor 8** if prompted.
8. Confirm your location by tapping **Yes** if the **Room Detected** prompt appears.
9. Select **Walking** mode if available.
10. Tap **Preview** to open the route preview.
11. Go through all preview steps using **Next**.
12. Finish or close the preview.

Expected
- [ ] App launches successfully and opens the map.
- [ ] Classes calendar can be connected if required.
- [ ] Searching for **MB-S2.210** opens the room details.
- [ ] Tapping **Navigate here** starts the indoor navigation flow.
- [ ] Floor selection and room confirmation are handled if prompted.
- [ ] Walking mode can be selected if available.
- [ ] Route preview opens successfully.
- [ ] User can go through all preview steps and exit the preview.

Video: https://github.com/user-attachments/assets/5336387e-9acd-4141-a96d-f106dc22be11

---
https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/issues/289
