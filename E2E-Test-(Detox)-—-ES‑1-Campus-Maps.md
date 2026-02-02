E2E Test (Detox) — ES‑1 Campus Map Switch
Test file:
mobile-app/e2e/map.campus-switch.e2e.js
Tool: Detox (Android emulator)
Prerequisites:
- JDK 17
- Android SDK (ANDROID_SDK_ROOT set)
- .env.local contains EXPO_PUBLIC_GOOGLE_MAPS_API_KEY_ANDROID

Run:
npm run detox:publish:android
npm run detox:build:android
npm run detox:test:android

Steps / Checks:
1) Launch app
2) Open Map tab
3) Verify map loads within 10 seconds
4) Verify label shows SGW Campus
5) Tap Loyola
6) Verify label updates to Loyola Campus
Expected: Map loads and campus switch recenters/updates the map.
Recording:
Video/GIF: https://github.com/user-attachments/assets/2895f084-51c1-49ea-9fd8-498ce98f51e9

