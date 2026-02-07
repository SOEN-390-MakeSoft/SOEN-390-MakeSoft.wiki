# Equity and Accessibility

## Overview

Our application is designed with accessibility at its core, ensuring that all users can effectively interact with our platform regardless of their physical abilities or visual perception differences. We have identified key user personas and implemented specific features to accommodate their needs.

## Target Personas

### 1. Users with Hand Disabilities

**Persona (Adam) :**
Users with limited hand dexterity, motor control challenges, or conditions such as arthritis, tremors, or limited mobility may find it difficult to interact with small or closely-spaced interface elements. All to say, encompass a user with difficulty to be precise with his hand gestures.

**Accessibility Solutions:**

#### Large, Easy-to-Click Buttons
- **Button Size:** All interactive elements maintain a reasonable touch target size 
- **Generous Spacing:** Adequate spacing between clickable elements reduces the risk of accidental clicks
- **Clear Visual Boundaries:** Buttons have distinct borders and sufficient contrast to make them easily identifiable
- **Forgiving Click Areas:** Extended clickable regions around buttons to accommodate less precise clicking

**Benefits:**
- Reduced frustration from missed clicks
- Decreased cognitive load when navigating the interface
- Improved task completion rates
- Enhanced overall user experience for all users

---

### 2. Users with Color Vision Deficiency (Colorblindness)

**Persona (Mark) :**
Approximately 8% of men and 0.5% of women have some form of color vision deficiency. The most common types include red-green colorblindness (protanopia and deuteranopia) and blue-yellow colorblindness (tritanopia).

**Accessibility Solutions:**

#### Colorblind-Friendly Mode
Our application includes a dedicated colorblind accessibility option available in the settings menu.

**Default Behavior:**
- Highlighted buildings are displayed in **red** for standard color vision users

**Colorblind Mode:**
- Highlighted buildings change from **red to blue** when colorblind mode is enabled
- This modification is based on extensive accessibility research showing a most effective color switch would be to blue.

**Research-Based Design Decision:**

Based on peer-reviewed studies and accessibility guidelines, **replacing red with blue provides the best overall coverage** for users with color vision deficiencies:

1. **Protanopia & Deuteranopia (Red-Green Colorblindness - ~99% of cases):**
   - Blue is clearly distinguishable for users who cannot differentiate between red and green
   - Blue maintains high contrast against most background colors

2. **Tritanopia (Blue-Yellow Colorblindness - ~1% of cases):**
   - The shift from warm (red) to cool (blue) tones creates a distinguishable change

3. **Universal Design Benefits:**
   - Blue is generally perceived as more neutral and less alarming than red
   - High contrast against common interface backgrounds (white, gray, black)
   - Maintains visual hierarchy and emphasis

**Implementation:**
- Users can toggle colorblind mode in the application settings
- No additional plugins needed

---

## Commitment to Accessibility

We are committed to continuously improving accessibility in our application. These features represent our initial efforts to create an inclusive experience, and we welcome feedback from our users to further enhance accessibility for all.
