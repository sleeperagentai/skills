# web-design-guidelines

Reviews UI code against Vercel's Web Interface Guidelines. It fetches the current rule list from the `vercel-labs/web-interface-guidelines` repository before each review, checks the files you name, and reports terse `file:line` findings covering accessibility, focus states, forms, animation, typography, performance and more.

## Example prompts

- "Review `src/components/SignupForm.tsx` against the web interface guidelines."
- "Check accessibility in `app/**/*.tsx` before I open the PR."
- "Audit my site's UI against best practices." (the skill asks which files to review)

## Example output

```text
## src/components/SignupForm.tsx

src/components/SignupForm.tsx:14 - input lacks label
src/components/SignupForm.tsx:14 - email input missing autocomplete and type="email"
src/components/SignupForm.tsx:22 - onPaste with preventDefault blocks paste
src/components/SignupForm.tsx:31 - icon button missing aria-label
src/components/SignupForm.tsx:31 - <div onClick> → <button>
src/components/SignupForm.tsx:38 - outline-none without focus-visible replacement
src/components/SignupForm.tsx:45 - "..." → "…" in loading text
src/components/SignupForm.tsx:52 - transition: all → list properties explicitly
src/components/SignupForm.tsx:60 - error message not announced, add aria-live="polite"
```

*Illustrative sample, not a recorded run.*

The rules are fetched from the network at review time, so the exact checks follow whatever the upstream guidelines say on that day.
