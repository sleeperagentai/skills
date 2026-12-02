# idea-refine

Turns a vague idea into a concrete one-pager through a three-phase conversation: expand it into variations, stress-test the best directions and their assumptions, then write up a recommended direction with an MVP scope and a "Not Doing" list. Use it before you commit to a plan.

## Example prompts

- "Help me refine this idea: I want to help small local restaurants compete with the big delivery platforms."
- "Ideate on adding real-time collaboration to our notes app. I am not sure it is worth it."
- "Stress-test my plan to replace our weekly status meeting with an automated digest."

## Example output

The session starts with a "How Might We" restatement, three to five sharpening questions and five to eight variations. After you pick a direction and it has been stress-tested, you get a one-pager, saved to `docs/ideas/` if you agree:

```markdown
# ReOrder: Keep Your Regulars Ordering Direct

## Problem Statement
How might we help independent restaurants keep their repeat customers
ordering direct, instead of paying 25-30% commission on people who already know them?

## Recommended Direction
A reorder and retention tool for a restaurant's existing regulars. No discovery,
no delivery, no marketplace. SMS-based "your usual?" reordering that needs no
effort from the owner.

## Key Assumptions to Validate
- [ ] Regulars will switch channel if reordering is one tap (pilot with 3 restaurants)
- [ ] Owners will share customer contact details (ask 10 owners)
- [ ] Direct orders do not cannibalize dine-in revenue (compare 4 weeks before/after)

## MVP Scope
In: SMS reorder link, pickup only, one payment provider.
Out: delivery, a customer app, dashboards.

## Not Doing (and Why)
- Branded ordering site: commodity, and it would make this another Square Online
- Restaurant co-op marketplace: interesting, too complex for a first test
- New customer acquisition: the bet is on existing regulars

## Open Questions
- How do we get the first order history without access to platform data?
```

*Illustrative sample, not a recorded run.*
