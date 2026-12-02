# frontend-design

Guidance for giving a new page or UI a deliberate visual identity: palette, typefaces, layout and copy chosen for the subject rather than taken from the usual generated-page defaults. Reach for it when you are building or reshaping an interface and want it to look designed for this brief.

## Example prompts

- "Design the homepage for Tessel Press, a small press that publishes pocket field guides to city birds. Three guides so far, £9 each."
- "Rework the hero of `landing/index.html` for our rowing club. It looks like every other template right now."
- "Propose a type scale and colour palette for a dashboard used by hospital pharmacists on night shift, then build the medication list screen."

## Example output

![Homepage for a small press: a large question as the headline, a working identification key, and the three guides drawn as book spines on a shelf above a price list](readme-media/tessel-press-homepage.png)

Output of the first prompt above, captured from a real run of the skill.

Before any code, the skill has the agent write a short plan and check it against the brief:

```text
Colour   overcast wash #DCE6EA, page #F8FAF7, pigeon slate #2A3440,
         goldfinch #F0BE2C, kingfisher #1763A6
Type     Bricolage Grotesque, condensed, for display;
         Atkinson Hyperlegible Next for body, as a field guide must be readable outdoors
Layout   question headline and a live identification key on the left,
         the guides as spines on a shelf on the right, then a plain price table
Review   dropped a cream background with a serif headline: that is the default
         for any "small press" page, not a choice made for city birds
```
