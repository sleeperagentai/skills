# openstudio-riso-rebuild

Project notes for rebuilding OpenStudio's `apps/web` to match the "OpenStudio, Riso" design boards on the `feat/riso-design` branch. Reach for it when building or auditing a screen against the boards: it says where the pixel spec lives, how to extract board content from the HTML bundles, the Storybook 10 quirks, and the stack and UI copy conventions.

## Example prompts

- "Audit `apps/web` on feat/riso-design against the Riso boards and list where the shell and pages drift from the spec."
- "Pull the text and inline styles of every board out of `openstudio-designs/app-screens.html` so we can grep them."
- "Every Storybook story fails with 'React is not defined' after the v10 upgrade. Fix the config."

## Example output

```text
Plan: one audit child per territory, run in parallel (a single child hits the
iteration cap at about 30 files). Each child gets the board paths in its context.
  (a) shell + nav + overlays + styles/tokens.css + components/ui/riso/*
  (b) app/(app)/ pages: home, create, library, videos, series, cast, settings, admin
  (c) marketing + signin + help + error pages + repo-wide copy and colour greps

Source of truth: the boards (inline styles + renderVals() L/D objects).
DESIGN.md was regenerated from the extracted boards before grading.

Merged findings (numbering continues across children)

B1 BLOCKER  apps/web/components/shell/rail.tsx:41
   Observation: rail collapses between 220px and 56px.
   Board: app-screens__03__Home (rail is a fixed 88px in L and D).
   Fix: remove the collapse state, set width to 88px via the rail token.

H1 HIGH     apps/web/app/(app)/create/shape-step.tsx:18
   Observation: step heading reads "Aspect ratio".
   Board: app-motion-graphics-wizard__04__Shape.
   Fix: change UI copy to "Shape". Request body field stays aspectRatio.

M1 MEDIUM   apps/web/components/ui/riso/button.tsx:27
   Observation: hard-coded hex for the primary fill.
   Board: design-system__05__Buttons.
   Fix: read the accent token from styles/tokens.css.

L1 LOW      apps/web/components/shell/nav-item.tsx:12
   Observation: lucide icon at the default stroke width.
   Fix: strokeWidth={1.75}.
```

*Illustrative sample, not a recorded run.*
