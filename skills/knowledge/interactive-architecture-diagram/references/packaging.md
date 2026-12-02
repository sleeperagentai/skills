# Packaging

How the diagram is written and delivered.

Write the diagram as one factory with no globals and no dependencies:

```js
export function createDiagram(container, spec, options = {}) {
  // build svg + controls inside container, start loop
  return { show(step), next(), prev(), play(), pause(), setTheme(t), destroy() };
}
```

- Scope all CSS under one root class and inject it once from the module, or ship it as a sibling stylesheet. No resets, no styles that leak to the host page.
- `destroy()` cancels the animation frame, removes listeners and empties the container. Use a `ResizeObserver` on the container for refits.
- No network requests, no external fonts or icon sets, no storage. Icons and glyphs are inline SVG paths.

**As an artifact**: one self-contained HTML file with the styles, the factory, the spec and a single `createDiagram(...)` call inline. Publish it as an artifact when the session offers that, otherwise deliver the file. Keep state in memory.

**In a codebase**: deliver `diagram.js` (the factory), the spec as its own file, and a short mounting note for the user's environment: call `createDiagram` once the container element exists and call `destroy()` on teardown (for example `onMounted`/`onBeforeUnmount`, `useEffect` with cleanup, `connectedCallback`/`disconnectedCallback`), and render client-side only under SSR. The factory itself stays identical everywhere.
