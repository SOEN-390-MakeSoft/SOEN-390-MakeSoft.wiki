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
3. Search for room **H-843** and select it
4. Verify indoor view is active and room info is shown
5. Tap **Navigate here** and verify navigation UI opens

Expected:
- [ ] User can seach and select specific room for navigation
- [ ] User can see the indoor view and room info
- [ ] App shows Navigation UI upon user clicking **Navigate here**

Video: https://github.com/user-attachments/assets/e5b23032-0b41-44bd-86e5-880f876f5483

---

E2E Test — US‑3.2 Select Calendar

Test file: mobile-app/e2e/us-3.2.calendar-selection.e2e.js

Steps / Checks:
1. Launch app and open the Classes Calendar required screen.
2. Tap Connect to open the calendar modal.
3. Paste a mock secret iCal URL and connect.
4. Verify the calendar connects and events are shown.
5. Close the modal, relaunch the app, and open the calendar modal again.
6. Verify the connection persists and events are still shown.
7. Disconnect the calendar.
8. Paste a no-calendars URL and connect.
9. Verify the empty‑state message is shown.

Expected:
- [ ] Calendar connection is saved and reused across sessions.
- [ ] Events are visible when a calendar is connected.
- [ ] If no events are available, the app shows a clear empty‑state message.

Video: https://github.com/user-attachments/assets/183323ba-de7d-4f77-8de9-183e048f29e6