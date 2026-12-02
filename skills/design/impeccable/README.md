# impeccable

A design director for frontend work, with one command per job: `shape`, `critique`, `audit`, `polish`, `bolder`, `quieter`, `distill`, `harden`, `animate`, `typeset`, `layout`, `clarify`, `adapt` and more. Reach for it to design a new interface, or to improve one part of an existing one without disturbing the rest.

## Example prompts

- "/impeccable bolder the pricing section of `site/index.html`. It reads flat next to the hero. Leave the header, hero and FAQ exactly as they are."
- "/impeccable critique the onboarding flow in `src/routes/welcome/`"
- "/impeccable harden the checkout form: long names, failed payments, slow networks, German copy."

## Example output

![Before and after of a sailing school's pricing section: three small identical cards become a dark full-width band with each course on its own row, a signal flag beside it and the price set at headline size](readme-media/bolder-pricing-before-after.png)

Output of the first prompt above, captured from a real run of the skill. The hand-off note for that run:

```text
Scope      .courses section only. Header, hero, FAQ and footer are unchanged.
Why flat   The section opted out of the page's own moves: the wide display face
           at full weight and the signal-flag motif both stopped at the hero.
The move   Prices set in the display face at headline scale, one course per row,
           each with a flag from the hero's set, on the ink colour the footer already uses.
Kept       Course names, durations, prices and the three Book buttons, same labels and links.
Added      No new colour, font or radius.
Next       /impeccable polish for the final pass.
```
