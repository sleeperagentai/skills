# source-driven-development

Makes the agent check official documentation before writing framework-specific code: detect the exact versions from the dependency file, fetch the relevant docs page, implement the documented pattern, and cite the source. Reach for it when correctness depends on the library version and you do not want patterns recalled from stale training data.

## Example prompts

- "Build the order form in `src/components/OrderForm.tsx` the way the current React docs recommend. Check the docs for our version first and cite what you use."
- "Before you add auth to this Django project, verify the approach against the official docs for the version in `pyproject.toml`."
- "Review `src/hooks/useCart.ts` for deprecated React patterns and show me the doc page for each change you propose."

## Example output

```
STACK DETECTED:
- React 19.1.0 (from package.json)
- Vite 6.2.0
→ Fetching react.dev/reference/react/useActionState

CONFLICT DETECTED:
The existing forms use useState for loading state, but React 19 docs
recommend useActionState for this pattern.
(Source: https://react.dev/reference/react/useActionState)

Options:
A) Use the modern pattern (useActionState), consistent with current docs
B) Match existing code (useState), consistent with codebase
→ Which approach do you prefer?

[after you pick A]

// React 19 form handling with useActionState
// Source: https://react.dev/reference/react/useActionState#usage
const [state, formAction, isPending] = useActionState(submitOrder, initialState);

UNVERIFIED: I could not find official documentation for resetting the
form after a failed action. This is based on training data and may be
outdated. Verify before using in production.
```

*Illustrative sample, not a recorded run.*
