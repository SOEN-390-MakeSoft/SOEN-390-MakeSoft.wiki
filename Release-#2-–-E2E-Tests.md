Tool: Detox (Android emulator)

Prerequisites:\
• JDK 17  \
• Android SDK (ANDROID_SDK_ROOT set)  \
• .env.local contains EXPO_PUBLIC_GOOGLE_MAPS_API_KEY_ANDROID  \

Run:  
• npm run detox:build:android  
• npm run detox:test:android  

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