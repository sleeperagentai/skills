# ui-ux-pro-max

A local, searchable database of UI/UX guidance (styles, product palettes, font pairings, UX guidelines, chart types, stack-specific rules) queried with a Python script. Reach for it when starting a new page or product and you need a coherent design system, or when you want a specific rule for an accessibility, layout or form problem.

## Example prompts

- "Design a landing page for Serenity Spa, a beauty and wellness spa. Give me the design system first."
- "Our signup form shows validation errors only in a toast. What should it do instead?"
- "Review `Dashboard.tsx` for UX problems and give me the Next.js-specific fixes."

## Example output

```text
$ python3 scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"

  TARGET: Serenity Spa - RECOMMENDED DESIGN SYSTEM

--- PATTERN ---
  Name: Hero + Testimonials + CTA
     CTA: Hero (sticky) + Post-testimonials
     Sections: 1. Hero  2. Problem statement  3. Solution overview
               4. Testimonials carousel  5. CTA
--- STYLE ---
  Name: Soft UI Evolution
     Mode Support: Light supported | Dark supported, but avoid for this product
--- COLORS ---
     Primary:           #EC4899    (--color-primary)
     Secondary:         #F9A8D4    (--color-secondary)
     Accent/CTA:        #8B5CF6    (--color-accent)
     Background:        #FDF2F8    (--color-background)
     Foreground:        #831843    (--color-foreground)
     Notes: Soft pink + lavender luxury
--- TYPOGRAPHY ---
  Lora / Raleway
     Mood: calm, wellness, health, relaxing, natural, organic
--- KEY EFFECTS ---
     Improved shadows, modern (200-300ms), focus visible, measured contrast targets
--- AVOID ---
     Bright neon colors + Harsh animations + Dark mode
```

Output of the first prompt above, from a real run. Trimmed: the box borders, colour swatches, eleven more colour tokens and the pre-delivery checklist are left out.

The agent then builds the page from this, and runs narrower searches as needed, for example `--domain ux` for a single guideline or `--stack nextjs` for framework rules.
