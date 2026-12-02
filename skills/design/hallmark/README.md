# hallmark

Builds new websites and pages that look designed rather than generated. It deals a theme and a page shape so consecutive builds differ, holds the output to a fixed set of rules (no invented metrics, no eyebrow labels, tokens for every colour and font), and checks the result with its own linter, `sloplint`. It also redesigns or audits an existing page, but only when you name Hallmark.

## Example prompts

- "/hallmark a one-page site for Saltmarsh Swimmers, a sea-swimming club in Whitstable. We meet at the West Beach slipway 20 minutes before high water, every Saturday and Wednesday, and swim for about 30 minutes. First swim free, guest swims £3, £30 a year. Bring a tow float and a bright hat. No photos yet, go ahead."
- "/hallmark redesign `site/index.html`, keep the copy and the booking form wiring."
- "/hallmark audit `apps/web/src/pages/pricing.tsx`"

## Example output

![One-page site for a sea-swimming club in the Sport theme: a condensed capital headline, three prices as full-width rows with the free first swim on a volt green block, a two-day schedule, a dark first-visit band and a closing statement](readme-media/saltmarsh-swimmers.png)

Output of the first prompt above, captured from a real run of the skill.

The run reports its decisions once, in a Picks block:

```markdown
**Hallmark · v2.0.0**

- **Shape** · Index-First, from draw 105369 · genre editorial · job: join, the action in the hero
- **Theme** · Sport, dealt 1/3 (cool concrete paper, blue-black ink, Saira Condensed, one volt fill)
- **Chrome** · nav: floating bar, a wordmark and one action · footer: a statement over the links
- **Hero** · Banner: the head across the width, the prices starting on the first screen
- **Signature** · the three prices as full-width rows, Free the one volt figure
- **Sections** · Hero · Rows (prices) · Schedule (Saturday, Wednesday) · Band (first swim) · Footer
- **Material** · real: the slipway, 20 minutes, 30 minutes, £3, £30 · pictures: none · absent: photos, quotes, the club's email
- **Sweep** · Floor 0 FAIL · Reflex 0 · 1 WARN (accent at 5.5% of the first screen)
```
