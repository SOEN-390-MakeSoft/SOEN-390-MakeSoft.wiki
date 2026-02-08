# UI Design Overview

## Overview

This document provides a comprehensive overview of the user interface design and architecture for our React Native mobile application, built using modern cross-platform technologies to deliver a consistent experience across iOS and Android.

---

## Technology Stack

### Core Technologies
- **React Native (Expo ~54.0)** – Cross-platform mobile framework with single codebase for iOS, Android, and web
- **TypeScript (~5.9)** – Type-safe development for improved code quality and maintainability
- **Expo Router (~6.0)** – File-based routing system for intuitive navigation structure
- **React Navigation** – Stack and tab navigation with `@react-navigation/native` and bottom tabs

### UI & Styling
- **React Native Core Components** – Foundation UI elements (`View`, `Text`, `TouchableOpacity`, `StyleSheet`)
- **Expo Vector Icons** – Icon library with Material Icons and SF Symbols support
- **Tamagui ** – Universal UI framework providing optimized cross-platform components and theming
- **@tamagui/config** – Base configuration for Tamagui design system

---

## Theming System

### Tamagui Theme Configuration

Our application uses Tamagui for a powerful, cross-platform theming system with custom color tokens.

**Custom Color Palette:**

**Light Mode:**
- **Concordia Red:** `#912338` – Primary brand color
- **Colorblind Mode 1:** `#B3D4FF` – Inside building color (accessible blue)
- **Colorblind Mode 2:** `#1F4E8C` – Building border color (dark blue)

The Tamagui configuration extends the default v3 config with custom theme tokens optimized for accessibility and brand identity.

### Theme-Aware Components

**ThemedView** – Context-aware View component adapting background colors based on theme

**ThemedText** – Styled Text component with typography variants:
- `default` – Body text (16px, line-height 24)
- `title` – Large headings (32px, bold)
- `subtitle` – Section headers (20px, bold)
- `defaultSemiBold` – Emphasized text (16px, semi-bold)
- `link` – Interactive links (16px, tinted color)

### Typography
- **iOS:** System UI fonts (San Francisco) with serif, rounded, and mono variants
- **Android:** Default system fonts

---

## Custom Components

### ParallaxScrollView
Engaging scroll component creating parallax effects for header images with dynamic animation based on scroll position. Configurable header height (250px default) with theme-aware backgrounds.

**Usage:** Main content screens (Home, Explore)

### Collapsible
Accordion-style component for expandable content sections with animated chevron rotation (0° → 90°), touch feedback, and theme-aware styling.

**Usage:** FAQ sections, settings panels, grouped content

### IconSymbol
Cross-platform icon component using native SF Symbols (iOS) and Material Icons (Android/Web) with automatic platform-specific rendering.

### HapticTab
Enhanced tab button with native haptic feedback for improved user interaction and smooth transitions.

### ExternalLink
Link component opening URLs in an in-app browser (mobile) or standard tab (web) with automatic presentation handling.

---

## Animation & Interactions

### Libraries
- **React Native Reanimated (~4.1)** – High-performance 60fps animations running on UI thread
- **React Native Gesture Handler (~2.28)** – Native gesture recognition
- **React Native Worklets (0.5.1)** – JavaScript functions on separate threads

### Implemented Animations
- Parallax scrolling for dynamic headers
- Collapsible expand/collapse with animated icons
- Tab navigation transitions
- Rotating emoji animations

---

## Screen Architecture

### Navigation Structure
```
Root Layout
├── (tabs)
│   ├── map.tsx (Map)
│   └── _layout.tsx 
└── index.tsx (get started)
└── menu.tsx (settings menu)
```

**Bottom Tab Navigation** – Primary navigation with icon indicators  
**Stack Navigation** – Modal presentations for secondary flows  
**Responsive Design** – Adapts to screen sizes and orientations

---

## Backend Communication

### Planned: Axios Integration
- RESTful API requests to Spring Boot backend
- Request/response interceptors for authentication
- Error handling and retry logic
- Request cancellation support

**Backend:** Spring Boot REST API (Java/Maven)

---

## Map Integration (Planned)

### Google Maps API
- Interactive map views for location-based features
- Custom markers and overlays
- Geolocation and place search
- Route visualization

### OpenStreetMap
- Alternative open-source mapping solution
- Custom tile rendering and offline support
- Geographic data visualization

**Use Cases:** Building location display, campus navigation, points of interest

---

## Accessibility Features

### Touch & Interaction
- **Generous Spacing:** Adequate padding between elements
- **Visual Feedback:** Clear hover/press states

### Visual Design
- **Theme Support:** Full light and dark mode
- **Color Independence:** Information not conveyed by color alone
- **Contrast Ratios:** WCAG AA compliant

---

## Performance Optimizations

### Image Handling
- **Expo Image:** Automatic caching and lazy loading
- **Multi-Resolution:** @2x and @3x assets for different densities
- **Format Support:** WebP with PNG/JPEG fallbacks

### Rendering
- Animations on UI thread for consistent 60fps
- Native gesture processing for responsiveness
- Route-based code splitting with Expo Router
- Tree shaking and minification in production

---

## Design System

### Spacing Scale
**Base Unit:** 8px  
**Values:** 6px, 8px, 16px, 24px, 32px

### Border Radius
**Small:** 6px | **Medium:** 12px | **Large:** 24px

### Animation Timing
**Fast:** 150ms | **Standard:** 300ms | **Slow:** 500ms

---

## Development Workflow

### Platform Testing
```bash
npm run ios      # Launch iOS Simulator
npm run android  # Launch Android Emulator
```

### Features
- Hot reloading with state preservation
- Fast Refresh for React components
- Type-safe navigation

---


## Resources

- [React Native Docs](https://reactnative.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [Expo Router Guide](https://docs.expo.dev/router/introduction/)
- [React Navigation](https://reactnavigation.org/)
- [Reanimated Docs](https://docs.swmansion.com/react-native-reanimated/)
