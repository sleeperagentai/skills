# inspecting-hermes-desktop-dom

Reads the live DOM of a running Hermes desktop dev build over the Chrome DevTools Protocol port (`127.0.0.1:9222`): computed styles, geometry, which CSS rule won, console output. Use it to check facts about a UI change in `apps/desktop` instead of guessing from the `.tsx` source. It does not judge whether something looks good.

## Example prompts

- "Links inside assistant messages in the Hermes desktop app are still medium weight after I added `font-normal`. Find out which rule is winning before I edit anything else."
- "I changed `--radius-scalar` in the theme. Check in the running desktop app that the composer actually picked it up."
- "The desktop renderer is logging an error I cannot copy out. Read the console for me without restarting my app."

## Example output

```text
$ curl -s --max-time 3 http://127.0.0.1:9222/json/version
{ "Browser": "Chrome/138.0.7204.100", "webSocketDebuggerUrl": "ws://127.0.0.1:9222/devtools/browser/..." }

$ cd apps/desktop
$ node scripts/eval.mjs "(() => {
    const el = document.querySelector('[data-slot=\"aui_assistant-message-root\"] a')
    const parents = []; let n = el
    while ((n = n.parentElement) && parents.length < 6) parents.push(n.className)
    return JSON.stringify({ ownClasses: el.className, weight: getComputedStyle(el).fontWeight, parents })
  })()"
{"ownClasses":"","weight":"500","parents":["","prose prose-sm max-w-none","aui-md", ...]}

Finding
  The link has no class of its own, so `font-normal` at the call sites never
  reaches it. The weight comes from the `prose` ancestor:
  @tailwindcss/typography sets `prose a { font-weight: 500 }`.

Fix
  Override once on the shared prose class (`prose-a:font-normal`) rather than
  at each usage. After the edit, the same eval returns "weight":"400".

Whether 400 reads well next to the body text is for you to judge by eye.
```

*Illustrative sample, not a recorded run.*
