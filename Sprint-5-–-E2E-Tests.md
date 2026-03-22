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

Video: https://github.com/user-attachments/assets/e5b23032-0b41-44bd-86e5-880f876f5483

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

Video: https://github.com/user-attachments/assets/183323ba-de7d-4f77-8de9-183e048f29e6