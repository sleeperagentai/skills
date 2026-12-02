# make-interfaces-feel-better

A set of design engineering rules for the small details that make a UI feel finished: concentric border radii, optical alignment, layered shadows, tabular numbers, text wrapping, icon weight and restrained, interruptible motion. Reach for it when building or reviewing frontend code that "feels off", in either a `quick` or `full` review mode.

## Example prompts

- "Build an upload card in plain HTML and CSS (video thumbnail with a play button, a live MB counter, a Share button with an arrow) and show it next to an unpolished version so I can see what the polish changes."
- "Quick review of `src/components/PricingCard.tsx`: the nested corners and the hover animation feel off."
- "Animate the copy-to-clipboard icon swap in `CopyButton.tsx` so the check mark fades and scales in instead of popping."

## Example output

![Two versions of the same upload card side by side, before and after polish, with six short notes naming each change](readme-media/upload-card-before-after.png)

Output of the first prompt above, captured from a real run of the skill.

The differences are small on purpose. In the "After" card the outer radius is the media radius plus the padding (`12px + 8px = 20px`), the tinted border is replaced by three transparent shadow layers, the image has a `1px` pure black outline at 10%, the play triangle is shifted `2px` right, the counter uses `tabular-nums`, and the arrow stroke matches the semibold label.

For review requests the skill returns a report instead of a page: a scope and coverage table, findings grouped by principle with `Severity`, `Location`, `Before`, `After` and `Why` columns, a list of candidates it considered and rejected, and a verdict of `Block`, `Needs changes` or `Approve`.

```markdown
#### Concentric border radius
| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |
| LOW | `src/components/PricingCard.tsx:28` | `rounded-xl` on card and on inner button (`p-2`) | `rounded-2xl` on card, `rounded-lg` on button | Nested corners should be concentric |
```

*Illustrative sample, not a recorded run.*
