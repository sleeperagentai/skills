# emil-design-eng

Applies Emil Kowalski's design engineering rules to UI code: when to animate, which easing and duration to use, how buttons, popovers, toasts and drawers should respond. Reach for it when reviewing or writing component and animation code that works but does not feel right.

## Example prompts

- "Review the animation code in `components/Dropdown.tsx`. It feels sluggish when it opens."
- "Should the command palette animate when I open it with Cmd+K?"
- "Write the enter and exit transitions for a toast stack so swipe to dismiss feels natural."

## Example output

Reviews always come back as one Before / After / Why table, one row per issue:

```markdown
| Before | After | Why |
| --- | --- | --- |
| `transition: all 300ms ease-in` | `transition: transform 180ms var(--ease-out), opacity 180ms var(--ease-out)` | Name the properties; `ease-in` delays the first frames, which is when the user is watching. Dropdowns belong in the 150 to 250ms range |
| `transform: scale(0)` on enter | `transform: scale(0.95); opacity: 0` | Nothing in the real world appears from nothing |
| `transform-origin: center` | `transform-origin: var(--transform-origin)` | A dropdown should grow from its trigger |
| No `:active` state on the trigger | `transform: scale(0.97)` on `:active` | The button should confirm the press |
| Hover highlight on every device | Wrap in `@media (hover: hover) and (pointer: fine)` | Touch devices leave hover states stuck |
| No reduced-motion handling | Keep the opacity fade, drop the transform under `prefers-reduced-motion: reduce` | Reduced motion means less movement, not no feedback |
```

```css
:root { --ease-out: cubic-bezier(0.23, 1, 0.32, 1); }
```

*Illustrative sample, not a recorded run.*
