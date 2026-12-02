# scandinavian-design

Applies a calm, restrained visual system: black ink on white with alpha-black greys, one sans-serif family, sentence case, left alignment, generous spacing, and color kept inside product imagery. It works in four modes (apply, review, prototype, deep) and only runs when invoked with `/scandinavian-design`; it ships Playwright scripts for checking rules, tints and density on a rendered page.

## Example prompts

- "/scandinavian-design Build the top of a landing page for Holm, a shared notes app for small teams, as one HTML file: nav, hero, one large product view and three feature summaries."
- "/scandinavian-design review `app/(marketing)/pricing/page.tsx`. No edits, just prioritized findings and what to preserve."
- "/scandinavian-design prototype three directions for the product detail page at `/products/[slug]` behind a switcher, without touching production UI."

## Example output

![Monochrome landing page for a notes app: left-aligned two-tone headline, a black Start free button, a large product mockup on a light grey band, and three one-line feature summaries](readme-media/notes-landing-page.png)

Output of the first prompt above, captured from a real run of the skill.

What the skill decided for this page:

```text
Mode        Apply (new surface, so no recon of an existing system)
Type        Inter Variable only, weights 400 to 600, sentence case throughout
Ink         #000, then rgb(0 0 0 / 64%) for supporting text, 10% for borders
Headline    two-tone inline heading: first sentence full ink, continuation at 64%
Chapter     heading, one short explanation, one dominant product view, three summaries
Band        rgb(0 0 0 / 4%) fill behind the product view, no border or shadow
Color       only inside the product mockup, which carries its own token scope
Actions     one filled primary per viewport, 8px radius, same height everywhere
```

In review mode the skill returns findings in priority order (current condition, proposed target, why), a **Preserve** section, and a verdict: already coherent, needs focused refinement, or needs structural redesign.
