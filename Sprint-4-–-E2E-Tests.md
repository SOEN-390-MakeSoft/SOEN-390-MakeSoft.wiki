### Sprint #4 - E2E Tests

Tool: Detox (Android emulator)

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

Video:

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

Video:

---

E2E Test — US‑3.3 Identify Next Class Location
Test file: mobile-app/e2e/us-3.3.next-class-location.e2e.js

Steps / Checks:
1. Launch app and open the Classes Calendar required screen.
2. Tap Connect to open the calendar modal.
3. Paste a mock secret iCal URL and connect.
4. Verify an event titled “SOEN 390” appears.
5. Tap “Directions to my next class” and verify the next‑class card appears.
6. Verify the location maps to “Hingston Hall (HB)”.
7. Open the calendar modal, disconnect, and reconnect with a mock-unknown URL.
8. Tap “Directions to my next class”, verify “Unknown Building 123”, then tap “Go”.
9. Verify the “Unable to open directions” fallback alert appears.

Expected:
- [x] The next upcoming event is identified.
- [x] Known locations map to known buildings.
- [x] Unknown locations trigger a manual fallback message.

Video:

---

E2E Test — US‑3.4 Generate Directions to Next Class
Test file: mobile-app/e2e/us-3.4.next-class-directions.e2e.js

Steps / Checks:
1. Launch app and open the Classes Calendar required screen.
2. Tap Connect to open the calendar modal.
3. Paste the mock iCal URL and connect.
4. Verify event “SOEN 390” and location “Hingston Hall (HB)” appear.
5. Tap Directions to next class.
6. Verify the next class card shows, then tap Go.
7. Verify navigation steps appear and start is “Your location”.
8. Verify destination is “Hingston Hall (HB)”.
9. Verify arrival banner appears.
10. Close navigation.
11. Open calendar modal, disconnect, then connect with mock‑next URL.
12. Verify event “SOEN 391” and location “Concordia Vanier Library (VL)” appear.
13. Tap Directions to next class, verify card, then tap Go.
14. Verify destination updates to “Concordia Vanier Library (VL)”.

Expected: 
- [x] Directions are generated from current location.
- [x] Arrival is detected when near destination.
- [x] Routes update when the next class changes.
- [x] Next class is derived from Google Calendar events.

Video: