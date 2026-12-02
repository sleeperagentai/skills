# refactoring-ui

Applies the concrete rules from Refactoring UI (Wathan and Schoger) when building or fixing an interface: fixed spacing, type, color and shadow scales, hierarchy through weight and color instead of size, and a short list of hard rules. Reach for it when choosing sizes and colors, building design tokens, or when a UI "looks amateur" or "feels cluttered".

## Example prompts

- "Design a team members card for our billing settings page: four people with roles, one pending invite, an invite button and a way to remove someone. Plain HTML and CSS. It should not look like a default admin template."
- "The order summary in `src/components/OrderSummary.tsx` looks off. Every line is `label: value` at the same weight. Fix the hierarchy without changing the layout."
- "Build a color palette for a booking app from the brand blue `hsl(212, 84%, 46%)`: greys, a primary ramp and red, yellow and green accents as CSS custom properties."

## Example output

![Team members card on a grey page: a header with a blue Invite member button, four rows with initials avatars, names, roles and quiet Remove links, and a footer showing seats left](readme-media/team-members-card.png)

Output of the first prompt above, captured from a real run of the skill.

Every value in the card comes from the skill's scales, and hierarchy is carried by weight and color:

```css
/* spacing: 4 8 12 16 24 32 48    type: 12 14 16 18    weights: 400 and 600 */
--grey-600: hsl(211, 12%, 43%);   /* secondary text, still above 4.5:1 */
--grey-900: hsl(209, 28%, 16%);   /* primary text, not true black */
--primary-500: hsl(224, 76%, 48%);/* the one solid button on the page */
--shadow-1: 0 1px 3px hsla(0,0%,0%,.2);   /* button */
--shadow-2: 0 4px 6px hsla(0,0%,0%,.2);   /* card */
```

- One primary action ("Invite member"). "Remove" is destructive but not primary, so it is styled as a quiet link.
- Labels are folded into the data ("2 seats left", "Invite sent 3 days ago") instead of `label: value` pairs.
- Badges pair color with a word, so color is never the only signal.
- More space around each row (16px of padding) than inside it, where name and detail sit directly together.
