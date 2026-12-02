# storybook-component-library

A playbook for adding, upgrading or debugging Storybook in a React + Vite or Next.js App Router app. It lists the version traps in Storybook 10 (bundled Vite 5, missing React plugin, ESM config, renamed packages) and how to check that stories really render.

## Example prompts

- "Upgrade Storybook from 8 to 10 in `apps/web`. It uses pnpm and has about forty stories under `components/`."
- "Storybook boots fine but every story shows `ReferenceError: React is not defined`. Fix it."
- "Add Storybook 10 to this Vite app with the a11y and themes addons, and wire our `@/` alias into it."

## Example output

```text
Plan for apps/web (Storybook 8 -> 10)

1. package.json: removed storybook@8, @storybook/react, @storybook/addon-essentials.
   Added storybook@^10, @storybook/react-vite@^10, @storybook/addon-a11y@^10,
   @storybook/addon-themes@^10, @vitejs/plugin-react@^4.
   plugin-react stays on ^4: ^6 needs Vite 6 and Storybook 10 bundles Vite 5.
2. .storybook/main.ts:
   - dropped "@storybook/addon-essentials" (now part of core)
   - added plugins: [react({ jsxRuntime: "automatic" })] in viteFinal
   - replaced __dirname with path.dirname(fileURLToPath(import.meta.url))
3. .storybook/preview.tsx: Preview type now from "@storybook/react-vite".
4. Stories: renamed the import in 41 files
   grep -rl '"@storybook/react"' components/ stories/ \
     | xargs sed -i '' 's|"@storybook/react"|"@storybook/react-vite"|g'
5. Verify:
   curl -s http://localhost:6006/index.json | jq -r '.entries | keys[]' | grep button
     atoms-button--primary
   Opened atoms-button--primary, molecules-usercard--default and
   overlays-dialog--open in a headless browser and read document.body.innerText.
   All three show component text, none show the fallback error panel.
```

*Illustrative sample, not a recorded run.*

The skill checks stories in a headless browser because `curl` gets HTTP 200 for both a working story and Storybook's error page.
