# yc-web-design-strategy

A strategy check for websites and landing pages: is the page saying the right thing, to the right audience, in the right order for the company's stage. Use it to review an existing page, write hero copy and CTAs, plan the page structure, or audit for generic "AI slop" patterns before any visual work starts.

## Example prompts

- "Review the landing page in `app/page.tsx` for Relay, our pre-launch webhook debugging tool. Is the messaging right for our stage?"
- "Write hero copy and a CTA for a growth-stage invoicing API aimed at marketplace engineers."
- "Audit `index.html` for AI slop and tell me what to remove."

## Example output

```text
Stage: pre-launch. The page is built like a mature product (pricing
tiers, "Trusted by" logo row, security section). That promises a
completeness you cannot deliver yet. Cut to one page with a waitlist.

Five-Second Filter
  What is it?      FAIL  "The observability layer for modern teams"
                         does not say webhooks anywhere.
  Who is it for?   FAIL  "Teams" is not an audience. Say backend engineers.
  To what end?     PASS  "Replay any failed delivery" is concrete.
  Why care?        WEAK  No comparison with grepping logs today.

Critical
  - Hero headline is a vague slogan. Try: "Webhook debugging for
    backend engineers. Inspect, replay and diff every delivery."
  - Hero has four links (Discord, GitHub, X, Docs) next to the CTA.
    Keep one: "Join the waitlist".

High
  - Purple gradient hero and a 3x2 icon bento grid with no product
    in it. Replace with one stylized screenshot of the replay view.
  - "Book a Demo" asks for 20 minutes with no taste first. Add a
    short clip of a replay instead.

Medium
  - Testimonials Use Title Case and say "Great tool!". Remove until
    you have real names and specific outcomes.
  - Looping meteor background competes with the CTA. Remove it.
```

*Illustrative sample, not a recorded run.*
