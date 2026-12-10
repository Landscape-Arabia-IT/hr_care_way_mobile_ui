---
name: "HR Care Way — v4 iOS 26 Liquid Glass"
description: "Final v4 native iOS 26 Liquid Glass & AI-First Enterprise HR Design System — atmospheric mist-blue and deep navy palette, circular attendance ring, Spotlight + Co-Pilot AI, and bilingual English LTR / Arabic RTL + Light/Dark parity."
---

## Overview

**HR Care Way (v4)** unifies Apple's native iOS 26 **Liquid Glass** craft with Mawared HR's enterprise depth. Built on a serene atmospheric mist-blue canvas (Light) and deep midnight slate (Dark), it pairs open Apple-native typography, circular shift rings, inset grouped lists, and a first-class AI Co-Pilot with translucent floating 5-tab Liquid Glass navigation.

- **Personality:** Serene, intelligent, native iOS 26, and unmistakably enterprise HR (never banking-like).
- **Audience:** UAE employees and managers across English LTR and Arabic RTL, Light and Dark appearances.
- **Design Style:** Full-bleed edge-to-edge mobile layout (no artificial phone frames), Concept A native iOS hierarchy + Concept C soft-blue atmospheric depth & contextual AI insights, translucent Liquid Glass floating tab bar with a floating selected-tab glass capsule.

## Colors

The v4 palette centers on **Deep Navy** (`#102B49`) and **Modern Azure Blue** (`#0EA5E9` / `#004C6E` high-contrast text) on a soft mist-blue **Light Surface** (`#F5F7FA`) and deep midnight **Dark Surface** (`#0B1220`). Champagne Gold (`#C7A76B`) is reduced to a subtle micro-accent only.

```yaml
colors:
  primary: "#102B49"
  on-primary: "#FFFFFF"
  champagne-gold: "#C7A76B"
  on-champagne-gold: "#1A1200"
  gold-container: "#FAF3E6"
  on-gold-container: "#544016"
  success: "#10B981"
  on-success: "#002113"
  success-container: "#ECFDF5"
  on-success-container: "#005236"
  warning: "#F59E0B"
  on-warning: "#2A1700"
  warning-container: "#FFFBEB"
  on-warning-container: "#855300"
  error: "#EF4444"
  on-error: "#121212"
  error-container: "#FEF2F2"
  on-error-container: "#991B1B"
  info: "#0EA5E9"
  on-info: "#001E2F"
  info-container: "#F0F9FF"
  on-info-container: "#004C6E"
  light:
    surface: "#F5F7FA"
    on-surface: "#102B49"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#EEF2F6"
    surface-container: "#E2E8F0"
    on-surface-variant: "#526075"
    outline: "#8A96A8"
    outline-variant: "#E2E8F0"
    primary-container: "#E8EFF7"
    on-primary-container: "#102B49"
    glass: "#FFFFFF"
    on-glass: "#102B49"
  dark:
    surface: "#0B1220"
    on-surface: "#F1F5F9"
    surface-container-lowest: "#131C2E"
    surface-container-low: "#19243A"
    surface-container: "#22304C"
    on-surface-variant: "#94A3B8"
    outline: "#64748B"
    outline-variant: "#24324B"
    primary-container: "#1B3B5F"
    on-primary-container: "#E2ECF7"
    glass: "#131C2E"
    on-glass: "#F8FAFC"
```

## Typography

**Inter** (web-hosted SF Pro equivalent) drives all English UI, tight-tracked iOS 26 titles, and `tabular-nums` metrics. **IBM Plex Sans Arabic** drives all Arabic RTL headings and body text.

**Iconography:** Phosphor Icons (`ph ph-*` 1.5px stroke, `ph-fill ph-*` for active tab capsule). Never use emojis as UI icons.

```yaml
typography:
  hero-thin:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 300
    lineHeight: 48px
    letterSpacing: -1.2px
  hero-thin-mobile:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 300
    lineHeight: 36px
    letterSpacing: -0.9px
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.9px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.75px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.6px
  headline-md:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.4px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.25px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 21px
    letterSpacing: -0.1px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: -0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  arabic-title:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  arabic-body:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0px
```

## Layout & Spacing

Full-bleed `390px` mobile layout (no artificial phone bezel), `16px` horizontal padding, `12px–16px` Bento & grouped-list rhythm, and a fixed floating translucent **Liquid Glass 5-tab bar** (`Home | Attendance | Requests | Payroll | More`, or `Team | Approvals | Attend | Analytics | More` for managers) with `pb-28` safe-area clearance.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Shapes

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

```yaml
motion:
  press:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: ease-out
```
