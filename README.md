# Mobile_App_Development-Final-Project, Please read final message
This is the repository we'll be working on for the mobile app development Project, Our Mobile app will be a Cinema Seat booking app with an intuitive design that implements everything that we have covered in the past 12 weeks 

# Design Materials and Themes

## Overview

CineBook is a straightforward, student-built Material 3 mobile application for browsing movies, selecting cinema seats, and managing ticket bookings. The visual language prioritizes clarity, generous breathing room, and standard Flutter Material 3 components over decorative flourish. Every surface feels crisp, approachable, and easy to scan in bright environments.

- **Brand Personality:** Clear, dependable, uncluttered.
- **Target Audience:** Everyday moviegoers looking for a fast, distraction-free ticket booking flow.
- **Design Style:** Standard Material 3 light theme with off-white canvas, pure white elevated cards, and a single deep red accent (`#B3261E`) reserved for primary actions and active selections.

## Colors

The palette uses an off-white background (`#FAF9F9`) paired with pure white cards (`#FFFFFF`) and a single deep red primary accent (`#B3261E`) for main buttons, selected chips, selected seats, and active navigation states. Neutral charcoal ink (`#1C1B1F`) and muted slate (`#49454F`) ensure effortless legibility, while booked seats use a muted neutral container (`#E2DDDD`).

- **Primary (`#B3261E`):** Main call-to-action buttons, selected showtime chips, selected seats, and active bottom navigation indicator.
- **Surface & Background:** Off-white page background (`#FAF9F9`) with pure white (`#FFFFFF`) cards and navigation bars.
- **Error (`#BA1A1A`):** Inline form validation messages and error outlines only.

```yaml
colors:
  primary: "#B3261E"
  on-primary: "#FFFFFF"
  primary-container: "#FFDAD5"
  on-primary-container: "#410001"
  secondary: "#625B71"
  on-secondary: "#FFFFFF"
  secondary-container: "#E8DEF8"
  on-secondary-container: "#1D192B"
  background: "#FAF9F9"
  on-background: "#1C1B1F"
  surface: "#FAF9F9"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F5F3F3"
  surface-container: "#EFECEC"
  surface-container-high: "#E9E5E5"
  surface-container-highest: "#E2DDDD"
  on-surface: "#1C1B1F"
  on-surface-variant: "#49454F"
  outline: "#79747E"
  outline-variant: "#CAC4D0"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#410002"
  booked-seat: "#E2DDDD"
  on-booked-seat: "#5E5A62"
```

## Typography

CineBook uses **Inter** across all headings, body copy, and UI labels to deliver a single, clean sans-serif hierarchy that translates directly to Flutter's Material 3 `TextTheme`. Clear weight contrast distinguishes page titles and movie names from secondary metadata such as genre, duration, and ratings.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  title-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.15px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.2px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.25px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
```

## Layout & Spacing

A single-column mobile layout (390px target width) built on an 8px spacing grid with 4px half-steps for tight icon-to-label alignment. Generous 16px–24px page margins and 12px–16px gaps between cards keep every screen airy and readable.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  page-margin: 16px
```

## Elevation & Depth

Surfaces rely on subtle tonal separation (off-white `#FAF9F9` canvas beneath pure white `#FFFFFF` cards) paired with very light shadows (`shadow-sm` / `0 1px 3px rgba(0, 0, 0, 0.06)`) and crisp `1px` `outline-variant` borders where needed. Gradients, glassmorphism (`backdrop-blur`), overlapping elements, and heavy drop shadows are strictly avoided.

## Shapes

Standardized 12px rounded corners (`rounded-md` / `rounded`) unify cards, primary buttons, text fields, and movie poster containers. Small elements such as individual cinema seats use 8px (`rounded-sm`), while pill chips and badges use `rounded-full` where appropriate.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is minimal and strictly limited to quick color and opacity feedback on interactive controls. Complex animations, bouncing transitions, and layout-shifting motion are avoided so the UI remains simple to implement in Flutter.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

- **Tone of Voice:** Concise, direct, and helpful. No marketing fluff or buzzwords.
- **Capitalisation:** Sentence case for headings, buttons, and form labels (e.g., "Log in", "Create account", "Choose seats", "Confirm booking"). App bar titles use title case where specified ("Now Showing", "My Bookings").
- **Currency & Units:** All ticket prices are displayed in Egyptian Pounds (`EGP`, e.g., `180 EGP`, `360 EGP`). Movie durations use compact hours and minutes (`2h 14m`).
- **Do's and Don'ts:**
  - **Do** use only standard Material 3 patterns: `FilledButton`, `OutlinedTextField`, `NavigationBar`, `AppBar`, `FilterChip`, and `Card`.
  - **Don't** use gradients, `backdrop-blur`, glass effects, overlapping elements, or complex animations.
  - **Don't** add payment, maps, food ordering, reviews, social login, or OTP code boxes.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`



# LAST ADDITION
i will send the google stitch link on the bottom here, we will not use it strictly to go by the app but i want every one of you to take inspiration from it and to see how the system is SUPPOSED to look, not copy and paste it because he will know this is AI slop, ahsanloko ta3melooha b 2edeko and then we can refine with AI later because he will be asking alot of questions about the code

link: https://stitch.google.com/projects/13443252917469020304
