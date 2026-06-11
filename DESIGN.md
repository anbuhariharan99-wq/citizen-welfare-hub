---
name: Safety and Welfare System
colors:
  surface: '#f7fafc'
  surface-dim: '#d7dadc'
  surface-bright: '#f7fafc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4f6'
  surface-container: '#ebeef0'
  surface-container-high: '#e5e9eb'
  surface-container-highest: '#e0e3e5'
  on-surface: '#181c1e'
  on-surface-variant: '#434653'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eef1f3'
  outline: '#737784'
  outline-variant: '#c3c6d5'
  surface-tint: '#2559bd'
  primary: '#00327d'
  on-primary: '#ffffff'
  primary-container: '#0047ab'
  on-primary-container: '#a5bdff'
  inverse-primary: '#b1c5ff'
  secondary: '#b6171e'
  on-secondary: '#ffffff'
  secondary-container: '#da3433'
  on-secondary-container: '#fffbff'
  tertiary: '#003f37'
  on-tertiary: '#ffffff'
  tertiary-container: '#00584d'
  on-tertiary-container: '#73cfbe'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b1c5ff'
  on-primary-fixed: '#001946'
  on-primary-fixed-variant: '#00419e'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb3ac'
  on-secondary-fixed: '#410003'
  on-secondary-fixed-variant: '#930010'
  tertiary-fixed: '#97f3e2'
  tertiary-fixed-dim: '#7ad7c6'
  on-tertiary-fixed: '#00201b'
  on-tertiary-fixed-variant: '#005047'
  background: '#f7fafc'
  on-background: '#181c1e'
  surface-variant: '#e0e3e5'
typography:
  headline-lg:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 32px
  headline-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 30px
  body-lg:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  button-text:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 16px
    fontWeight: '700'
    lineHeight: 24px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base-unit: 8px
  touch-target-min: 48px
  margin-mobile: 20px
  gutter-mobile: 16px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 40px
---

## Brand & Style

The core identity of this design system is built upon the pillars of **Trust, Accessibility, and Urgency**. Designed primarily for individuals navigating social welfare services or emergency safety situations, the visual language prioritizes clarity over decoration. 

The style is **Corporate / Modern**, leaning into an institutional yet compassionate aesthetic. It utilizes significant white space to reduce cognitive load during high-stress interactions. Every visual decision is filtered through an accessibility-first lens, ensuring that users of all abilities can navigate the platform with confidence and speed. The emotional response should be one of "calm capability"—a sense that the user is in a secure, professional environment that is ready to assist.

## Colors

The palette is anchored by **Secure Blue** (#0047AB), a deep, stable hue that evokes authority and reliability. This is the primary driver for navigation and core actions. **Alert Red** (#D32F2F) is reserved strictly for emergency features, critical warnings, and SOS triggers, ensuring these elements are immediately distinguishable from standard UI.

**Clean Neutrals** provide a soft, low-glare background to ensure high text contrast. We use a "Light" mode by default to maximize legibility in various lighting conditions, employing a very slight blue-tinted grey for surfaces to maintain the "secure" brand feel without the harshness of pure white.

## Typography

This design system utilizes **Atkinson Hyperlegible Next** across all levels. This typeface was specifically designed to increase legibility for readers with low vision by focusing on the distinction between similar letterforms.

To ensure accessibility, the minimum body text size is set to 16px. We use generous line heights (1.5x for body text) to prevent "crowding" of information. Headlines use a bolder weight to establish a clear information hierarchy, allowing users to scan pages quickly during urgent situations.

## Layout & Spacing

The layout follows a **Fluid Grid** model optimized for mobile devices. On mobile, we utilize a 4-column grid with 20px side margins to ensure content doesn't feel cramped against the edge of the screen.

A strict **8px spacing rhythm** governs the vertical flow. Generous touch targets are a mandatory requirement: no interactive element should be smaller than 48x48px. Spacing between interactive elements (like buttons in a row) should be at least 12px to prevent accidental taps, which is critical for users who may have motor impairments or are in a state of physical distress.

## Elevation & Depth

To maintain a professional and trustworthy feel, this design system uses **Tonal Layers** supplemented by **Ambient Shadows**. 

- **Level 0 (Background):** The primary neutral surface.
- **Level 1 (Cards/Containers):** Raised slightly with a soft, diffused shadow (10% opacity, 4px blur, 2px offset) to indicate interactivity.
- **Level 2 (Overlays/Modals):** Higher elevation with a more pronounced shadow to focus the user’s attention on critical tasks or confirmations.

We avoid heavy gradients or skeuomorphism, favoring flat surfaces with subtle depth cues that guide the eye toward the most important information on the screen.

## Shapes

The shape language uses **Rounded (Level 2)** corners. A standard 8px radius (`0.5rem`) is applied to most UI components, including input fields and cards. This strikes a balance between the clinical precision of sharp corners and the overly casual nature of pill shapes.

Large buttons and emergency triggers may use `rounded-lg` (16px) to appear more inviting and distinct. This subtle rounding humanizes the interface, making the "safety" aspect feel approachable rather than purely bureaucratic.

## Components

### Buttons
Primary buttons use the Secure Blue background with high-contrast white text. The "Emergency SOS" button is a unique component: it is larger, utilizes the Alert Red palette, and often includes a haptic feedback requirement (like a long-press) to prevent accidental activation while remaining highly visible.

### Input Fields
Inputs must have permanent, visible labels (avoiding floating labels that disappear). They feature a 2px border in a medium-neutral shade, which turns Secure Blue upon focus. Validation states (error/success) must use both color and icons to ensure accessibility for colorblind users.

### Cards
Cards are the primary container for welfare information and safety tips. They use a Level 1 elevation and include a generous 16px internal padding. Headings within cards should always be distinct from the body text.

### Chips & Status Indicators
Used for filtering services or showing the status of a request (e.g., "Pending," "Resolved"). These use low-saturation versions of the primary/tertiary colors to ensure they don't compete with the main Call to Action buttons.

### Lists
Lists are high-density but clear, using dividers with 1px thickness and 10% opacity. Each list item must have a minimum height of 56px to provide a comfortable touch area.