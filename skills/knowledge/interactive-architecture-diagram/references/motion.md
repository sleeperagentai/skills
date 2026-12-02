# Motion: transitions and packets

How the scene changes between states and how traffic is drawn.

## Transitions

The renderer keeps two copies of the scene: the target (what the spec says now) and the current (what is on screen, mid-tween). On any change it diffs old and new by id; each frame it moves current toward target and redraws what changed.

- **Entering** nodes fade in from slightly above and settle; stagger them in depth order so a group arrives as a wave, not a flash.
- **Leaving** nodes fade and sink. Remove their DOM only after the tween ends.
- **Persisting** nodes tween every numeric value (position, load, status tint, opacity) with an ease-out over 500-700 ms. Cross-fade text that changed, and flash the changed badge or meter once so the eye lands on it.
- **Links** are recomputed from their endpoints' current positions every frame, so they stretch and follow as nodes move.
- Compute geometry in JavaScript from the interpolated values. CSS transitions on individual SVG parts cannot do this, because faces, links and labels all derive from the same moving numbers.
- **Camera**: tween the `viewBox` between the old and new bounds so the view eases outward as the scene grows. The camera refits on every step, so add a fit button only when the user can pan or zoom.
- One `requestAnimationFrame` loop. Stop it when nothing is animating and when the page is hidden.

## Packets

- Each flow spawns packets at its `rate`. A packet holds its route, a progress from 0 to 1, and its kind.
- Join the route's link paths into one path and place the packet at `getPointAtLength(total * progress)`. Draw a small dot or square with a soft glow; `heavy` packets are larger.
- With `returns`, reverse at the end and switch to the response look.
- A packet that arrives at a `down` node turns into a failure mark and fades. A packet on a `cut` link stops at the gap.
- Show a legend entry for every packet kind in use, and none for kinds that never appear.
- Load meters and badge numbers come from the values authored in the spec for each step, not from counting packets. The picture has to agree with the caption every time, and emergent numbers will not.
- Cap packets per flow (about 8 on screen) and in total (about 40). Pause freezes packet time only; replay clears packets and re-runs the current step's entrance.
