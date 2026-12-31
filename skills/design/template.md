---
# DESIGN.md (format by Google Labs, draft spec). Tokens the agent applies.
name: <App name>
status: Draft
version: 1
colors:
  light:
    background: "#ffffff"
    foreground: "#0a0a0a"
    primary: "#171717"
    primary-foreground: "#fafafa"
    muted: "#f5f5f5"
    muted-foreground: "#737373"
    border: "#e5e5e5"
    destructive: "#dc2626"
  dark:
    background: "#0a0a0a"
    foreground: "#fafafa"
    primary: "#e5e5e5"
    primary-foreground: "#171717"
    muted: "#262626"
    muted-foreground: "#a3a3a3"
    border: "#ffffff1a"
    destructive: "#f87171"
typography:
  font-sans: "<Google Font>, system-ui, sans-serif"
  scale:
    h1: { size: 30px, line-height: 36px, weight: 700 }
    h2: { size: 24px, line-height: 32px, weight: 600 }
    body: { size: 16px, line-height: 24px, weight: 400 }
    small: { size: 14px, line-height: 20px, weight: 400 }
rounded:
  sm: 6px
  md: 10px
  lg: 16px
spacing:
  base: 4px
  scale: [4px, 8px, 12px, 16px, 24px, 32px, 48px]
components:
  button: { radius: md, height: 40px }
  card: { radius: lg, padding: 24px }
  input: { radius: md, height: 40px }
---

# Overview
<Mood in two or three sentences: who it is for, how it should feel, which references it comes from.>

# Colors
<What each color is for. Contrast notes.>

# Typography
<Font, why, how the scale is used.>

# Layout
<Phone first or desktop first, max width, grid, density.>

# Elevation & Depth
<Shadows or borders, when each is used.>

# Shapes
<Corner radius and where each size is used.>

# Components
<Rules for buttons, inputs, cards, lists, dialogs. Spartan components only.>

# Do's and Don'ts
- Do: <...>
- Don't: <...>
