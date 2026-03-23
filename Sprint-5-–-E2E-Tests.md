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

Video: https://github.com/user-attachments/assets/39337368-5ae4-4f40-bd77-46414b3e5772  


---  

E2E Test — US‑4.4 View indoor points of interest

Test file: mobile-app\e2e\indoor-accessible.e2e.js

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

