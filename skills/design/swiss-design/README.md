# swiss-design

Styles web pages in the Swiss International Style with Tailwind CSS: IBM Plex Sans, a stone palette, one accent colour, a 12-column grid, light headings and a lot of whitespace. Reach for it when building a new page in that look or when cleaning up an existing UI that uses too many colours and weights.

## Example prompts

- "Build a landing page for Halde Press, a letterpress studio in Basel, in Swiss style: nav, hero with two buttons, a small facts list and three service cards."
- "Apply the Swiss design system to `src/pages/pricing.tsx`. It uses five greys and bold headings, collapse it to stone plus one cobalt accent."
- "Give me a paste-ready `tailwind.config.js` and a button, card and form field set that follow the Swiss rules, with dark mode."

## Example output

![Light-mode landing page for a letterpress studio: uppercase wordmark and nav, a large light-weight headline, a red primary button and red outline button, a ruled facts list on the right, and three square-cornered service cards](readme-media/letterpress-landing.png)

Output of the first prompt above, captured from a real run of the skill (a single HTML file using the Tailwind CDN, screenshot at 1280 px in light mode).

What the skill enforced in that page:

```text
Grid        grid-cols-12, hero col-span-8 + facts col-span-4, collapses to one column on mobile
Type        IBM Plex Sans, headline font-light tracking-tight leading-none, captions uppercase text-xs
Hierarchy   opacity only: text-stone-900, /70 for body, /40 for captions
Colour      bg-stone-50 page, bg-stone-100 cards, one accent #C8102E (buttons, active nav, card rule)
Shape       no border radius, 1px stone-200 borders
Spacing     8px base unit, py-16 md:py-24 sections, gap-8 between cards
Dark mode   every token has a dark: variant, color-scheme: light dark on <html>
```
