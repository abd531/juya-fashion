---
name: "JUYA Luxury Maison"
description: "Modern minimalist luxury design system for JUYA (جویا), a bilingual Persian (RTL) and English (LTR) international women's fashion house."
---

# JUYA Design System

## Overview

JUYA (جویا) is a contemporary luxury women's fashion house bridging Persian architectural heritage with international minimalist tailoring. The design system is built around gallery-like restraint: expansive ivory white negative space, crisp deep black editorial typography, and measured champagne gold accents that highlight craftsmanship rather than competing with garment photography.

The interface serves discerning women shopping across four signature collections—Premium Office Look, Casual, Formal, and Traditional—with seamless bilingual switching between Persian (`dir="rtl"`) and English (`dir="ltr"`). Every layout prioritizes high-resolution fashion photography, generous breathing room, and effortless scannability.

## Colors

The palette preserves JUYA's three signature brand colors verbatim—**Deep Black** (`#111111`), **Ivory White** (`#F7F4EE`), and **Champagne Gold** (`#C5A46D`)—paired with warm neutral tonal steps for surfaces, borders, and accessible text hierarchy.

- **Deep Black (`deep-black` / `primary`):** Anchors primary CTAs, editorial headers, and high-contrast ink.
- **Ivory White (`ivory-white` / `surface`):** The warm gallery canvas across all pages.
- **Champagne Gold (`champagne-gold`):** Reserved for subtle luxury accents, active collection indicators, monograms, and heritage badges. When used as a fill, pair with `on-champagne-gold` (`#111111`) for WCAG AA contrast; for small gold text on ivory, use `accent-deep` (`#755A2A`).

```yaml
colors:
  deep-black: "#111111"
  ivory-white: "#F7F4EE"
  champagne-gold: "#C5A46D"
  on-champagne-gold: "#111111"
  accent-deep: "#755A2A"
  on-accent-deep: "#FFFFFF"
  primary: "#111111"
  on-primary: "#F7F4EE"
  secondary: "#755A2A"
  on-secondary: "#FFFFFF"
  surface: "#F7F4EE"
  surface-container-low: "#FEFCF9"
  surface-container: "#F3F0EA"
  surface-container-high: "#E5E2DC"
  on-surface: "#111111"
  on-surface-variant: "#474743"
  outline: "#787772"
  outline-variant: "#C9C6C1"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  success: "#2E5A44"
  on-success: "#FFFFFF"
```

## Typography

JUYA pairs **Playfair Display** (Didone editorial serif) for display headlines and collection titles with **Raleway** (refined geometric sans-serif) for navigation, product metadata, and body copy, plus **Spline Sans Mono** for tabular prices, SKUs, and measurements. For Persian (`dir="rtl"`) mode, screens load **Vazirmatn** via Google Fonts and apply it smoothly across RTL text while preserving the exact size, weight, and line-height scale.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair Display"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 62px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Playfair Display"
    fontSize: 44px
    fontWeight: 500
    lineHeight: 50px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Playfair Display"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair Display"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Playfair Display"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 36px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Playfair Display"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Raleway"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0.25px
  title-md:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.5px
  body-lg:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0.15px
  body-md:
    fontFamily: "Raleway"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.15px
  body-sm:
    fontFamily: "Raleway"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.2px
  label-lg:
    fontFamily: "Raleway"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 1.2px
  label-md:
    fontFamily: "Raleway"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 1px
  label-sm:
    fontFamily: "Raleway"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.8px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop layouts use a **12-column Fixed-Max-Width Grid** (`max-w-[1440px]`, `64px` horizontal page padding on desktop, `24px` on mobile) with an **8px** base spacing scale (and `4px` micro-step). Product grids use 4 columns on desktop, 2 on tablet, and 1–2 on mobile with generous vertical rhythm (`64px`–`96px` between editorial sections) so garments breathe.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 48px
```

## Elevation & Depth

JUYA uses **flat tonal layering** and **hairline 1px borders** (`outline-variant` `#C9C6C1`) rather than drop shadows. Depth is communicated through subtle surface shifts (`surface` `#F7F4EE` -> `surface-container-low` `#FEFCF9` -> `surface-container` `#F3F0EA`) and high-fashion photography. Do not use `backdrop-blur` or heavy shadows.

## Shapes

Sharp, tailored architectural edges reflect luxury couture. Cards, product frames, and primary buttons use minimal or zero rounding (`0px`–`2px`), with `full` (`9999px`) reserved strictly for small color swatches or subtle status dots.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 2px
  md: 4px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Motion is poised and deliberate. Interactive states (button fills, border transitions, language switchers) respond in `150ms`, while editorial image zooms and drawer panels decelerate smoothly over `350ms`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 350ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Poised, refined, and international—never salesy or loud. Avoid exclamation marks, "Shop Now!" hype, or discount clutter.
- **Capitalisation:** Editorial uppercase with wide tracking for navigation, category labels, and primary CTAs (`EXPLORE COLLECTION`, `ADD TO BAG`); sentence case for product descriptions and atelier stories.
- **Bilingual parity:** Every navigation item, heading, product title, price, size, and action must have authentic, natural Persian (Farsi) and English translations toggled seamlessly via the header language switcher (`EN / فا`).
- **Numbers & Currency:** Use `tabular-nums` for prices (`$480` / `۴۸۰ دلار` or `۲۸,۵۰۰,۰۰۰ تومان`—keep consistent USD / Toman or clean luxury pricing across all screens).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
