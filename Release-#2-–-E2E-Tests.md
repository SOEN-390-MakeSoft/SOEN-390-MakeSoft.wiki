Tool: Detox (Android emulator)

Run:  
• npm run detox:build:android  
• npm run detox:test:android  

---

E2E Test — US‑2.1 Select Start and Destination Buildings
Test file: mobile-app/e2e/map.start-destination.e2e.js

Steps / Checks:
1. Launch app and open Map screen.
2. Use map search to find “Hall” and open Directions.
3. Type “EV” in destination input; verify results appear and select one.
4. Tap the map to choose a start building.
5. Verify the directions button becomes available.

Expected:
- [x] Start and destination can be selected by tapping a building on the map.
- [x] Start and destination can be selected by typing a building name.
- [x] Search shows matching buildings and allows selection.

Video: https://github.com/user-attachments/assets/d8135e0d-9f07-40ee-8167-e88376f45363

---

E2E Test — US‑2.2 Use My Location (Start)
Test file: mobile-app/e2e/map.use-location.e2e.js

Steps / Checks:
1. Launch app and open Map screen.
2. Set emulator location to an on‑campus coordinate and grant location permission.
3. Search/select “EV” and open Directions.
4. Tap “Use your location” for the start field.
5. Verify route steps appear.
6. Close navigation to keep the map visible.

Expected:
- [x] “Use my location” is available for the start field when location is available.
- [x] Selecting it sets the start point to the current building and enables routing.

Video: https://github.com/user-attachments/assets/da0e8306-3b5b-43c4-a3bf-d2733e670d9e

---

E2E Test — US‑2.3 Outdoor Directions on Map
Test file: mobile-app/e2e/map.directions.e2e.js

Steps / Checks:
1. Launch app and open Map screen.
2. Search/select “Hall” (Henry F. Hall) and open Directions.
3. Set start to “EV” (Engineering/EV Building).
4. Verify loading state appears (may be brief).
5. Verify route summary (distance + ETA) appears.
6. Verify route is drawn on the map.
7. Verify navigation steps list is visible.

Expected:
- [x] Route is fetched and displayed once start/destination are selected.
- [x] A loading indicator appears while directions are being fetched.

Video: https://github.com/user-attachments/assets/16be70d2-5704-4c49-b05e-c73ee8b85d20

---

E2E Test — US‑2.4 Shuttle Travel Between Campuses
Test file: mobile-app/e2e/map.shuttle.e2e.js

Steps / Checks:
1. Launch app and open Map screen.
2. Select SGW building (Hall) and Loyola building (Vanier) in Directions.
3. Switch to Shuttle mode.
4. Verify shuttle panel and departure hub text.
5. Close navigation, switch campus to Loyola.
6. Select Loyola building (Vanier) and SGW building (Hall).
7. Switch to Shuttle mode.
8. Verify shuttle panel and departure hub text.

Expected:
- [x] Cross‑campus routes (SGW ↔ Loyola) are supported.
- [x] Shuttle mode displays a panel indicating where to board the shuttle.
- [x] Shuttle schedule info appears when available (or weekend notice is shown).

Video: https://github.com/user-attachments/assets/9619a713-e800-47f8-bb6f-9a1ec614b84b



---

E2E Test — US‑2.5 Transportation Mode Selector  
Test file: mobile-app/e2e/transportation-mode.e2e.js  

Steps / Checks:  
1. Launch app and open Map screen.  
2. Search/select “Henry F Hall” and open Directions.
3. Verify transportation mode selector (Walk/Car/Transit) is visible.
4. Select start building (“Hingston Hall”).
5. Verify trip summary/ETA appears.
6. Switch mode (Car → Walk).
7. Verify trip summary/ETA updates.

Expected:  
- [x] Mode selector is visible.  
- [x] Changing the mode refreshes the route and ETA.  

Video: https://github.com/user-attachments/assets/0cfe205a-31c1-4718-933b-8194c65c0f75
