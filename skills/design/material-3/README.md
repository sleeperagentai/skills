# material-3

Guides implementation of Google's Material Design 3: color, type and shape tokens, 30+ components, adaptive layout and navigation, theming and dynamic color. Jetpack Compose is the primary target, with Flutter and a limited web path (`@material/web` or plain CSS custom properties). It can also audit an existing UI for MD3 compliance.

## Example prompts

- "Build a Material 3 home screen for a trip planner on the web using CSS tokens only: navigation rail with a FAB, top app bar, filter chips and a grid of outlined cards."
- "Set up `MaterialTheme` in my Compose app with dynamic color on Android 12+ and a fallback scheme generated from the seed `#386A20`."
- "/material-3 audit `app/src/main/java/com/acme/ui/` and list hardcoded colors and shapes that should be tokens."

## Example output

![Material 3 trip planner screen with a navigation rail, top app bar, filter chips and three outlined cards in the baseline purple scheme](readme-media/trips-home-screen.png)

Output of the first prompt above, captured from a real run of the skill.

The page is a single HTML file with no component library. Every color, type style and corner comes from an `--md-sys-*` token, as the skill requires:

```css
.md3-rail-item[aria-current] .ind {
  background: var(--md-sys-color-secondary-container);
  color: var(--md-sys-color-on-secondary-container);
}
.md3-card--outlined {
  border: 1px solid var(--md-sys-color-outline-variant);
  border-radius: var(--md-sys-shape-corner-medium);
  background: var(--md-sys-color-surface);
}
.md3-button--filled {
  border-radius: var(--md-sys-shape-corner-full);
  background: var(--md-sys-color-primary);
  color: var(--md-sys-color-on-primary);
  font: var(--md-sys-typescale-label-large);
}
```

Depth comes from tonal surfaces, not shadows, and each fill is used with its matching `on-` color.
