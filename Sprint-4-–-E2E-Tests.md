Tool: 
* Detox (Android emulator)

Run:
* npm run detox:build:android
* npm run detox:test:android

---

E2E Test — US‑3.1 Connect Google Calendar

Test file: mobile-app/e2e/us-3.1.google-calendar.e2e.js

Steps / Checks:
1. Launch app and open the Classes Calendar required screen.
2. Tap Connect to open the calendar modal.
3. Paste a valid secret iCal URL and connect.
4. Verify the calendar connects and an event titled “SOEN 390” appears.
5. Disconnect the calendar.
6. Paste a denied calendar URL and connect.
7. Verify the permission‑denied error message is shown.

Expected:
- [x] User can connect Google Calendar using a secret iCal link.
- [x] App can read calendar events.
- [x] User can disconnect their Google Calendar at any time.
- [x] If permission is denied, the app explains limitations.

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
- [x] Calendar connection is saved and reused across sessions.
- [x] Events are visible when a calendar is connected.
- [x] If no events are available, the app shows a clear empty‑state message.

Video: https://github.com/user-attachments/assets/183323ba-de7d-4f77-8de9-183e048f29e6

---

E2E Test — US‑3.3 Identify Next Class Location

Test file: mobile-app/e2e/us-3.3.next-class-location.e2e.js

Steps / Checks:
1. Launch app and open the Classes Calendar required screen.
2. Tap Connect to open the calendar modal.
3. Paste a mock secret iCal URL and connect.
4. Verify an event titled “SOEN 390” appears.
5. Tap “Directions to my next class” and verify the next‑class card appears.
6. Verify the location maps to “Faubourg Building (FG)”.

Expected:
- [x] The next upcoming event is identified.
- [x] Known locations map to known buildings.

Video: https://github.com/user-attachments/assets/692a523d-9576-40e5-a21a-b7a390664b9c

---

E2E Test — US‑3.4 Generate Directions to Next Class

Test file: mobile-app/e2e/us-3.4.next-class-directions.e2e.js

Steps / Checks:
1. Launch the app and dismiss the welcome screen if it appears.
2. On the “Classes Calendar Required” screen, tap Connect.
3. In the calendar modal, paste the shared Classes iCal link and tap Connect Calendar.
4. Close the calendar modal.
5. Tap Directions to my next class.
6. Verify the next‑class card shows SOEN 390.
7. Tap Go on the next‑class card.
8. Verify navigation opens (first step visible) and the destination label is either:
  ◦  FG - Le Faubourg, or
  ◦  Sir George Williams Campus - Faubourg Building (FG) C070.

Expected: 
- [x] The app opens next direction for SOEN 390 at Faubourg (FG).

Video: https://github.com/user-attachments/assets/b23c215d-81b9-4fff-a668-db1653b582e5