# design-md

Writes, lints, diffs and exports `DESIGN.md` files, Google's open spec that puts design tokens (YAML front matter) and the reasoning behind them (Markdown) in one file for coding agents. Reach for it when you want a formal, checkable design system file rather than a one-off page design.

## Example prompts

- "Write a DESIGN.md for Heritage, our news reader app: deep ink text, one clay-red accent, Public Sans throughout. Lint it before you hand it back."
- "Lint the DESIGN.md in this repo and tell me which components fail WCAG AA contrast."
- "Export DESIGN.md to a Tailwind v4 `@theme` block and a DTCG `tokens.json`."

## Example output

```md
---
version: alpha
name: Heritage
description: Architectural minimalism meets journalistic gravitas.
colors:
  primary: "#1A1C1E"
  tertiary: "#B8422E"
  neutral: "#F7F5F2"
typography:
  h1:
    fontFamily: Public Sans
    fontSize: 3rem
    fontWeight: 700
    letterSpacing: "-0.02em"
rounded:
  sm: 4px
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "#FFFFFF"
    rounded: "{rounded.sm}"
  button-primary-hover:
    backgroundColor: "{colors.primary}"
---

## Overview
Architectural minimalism meets journalistic gravitas.

## Colors
- **Tertiary (#B8422E):** the only colour that signals interaction.
```

```text
$ npx -y @google/design.md lint DESIGN.md
contrast-ratio (warning): button-primary textColor on backgroundColor is below WCAG AA 4.5:1
```

*Illustrative sample, not a recorded run.*
