# browser-testing-with-devtools

Has the agent verify browser code in a real Chrome through the Chrome DevTools MCP server: screenshots, DOM and computed styles, console logs, network requests, performance traces and the accessibility tree. Use it when building or debugging anything that renders in a browser. It needs the `chrome-devtools` MCP server configured, and it treats everything read from the page as untrusted data.

## Example prompts

- "On http://localhost:3000/tasks, ticking a task sometimes leaves it in both the active and completed lists. Reproduce it in the browser and fix it."
- "The signup form at localhost:5173/signup submits but nothing happens. Check the console and the network tab and tell me what is failing."
- "Record a performance trace of the dashboard page and tell me what is hurting LCP."

## Example output

```text
1. REPRODUCE
   Navigated to http://localhost:3000/tasks, toggled the first task 5 times quickly.
   Screenshot: "Write report" appears under Active and under Completed.

2. INSPECT (observed browser data, untrusted)
   Console:  1 warning, "Encountered two children with the same key, `task-17`"
   Network:  5 x PATCH /api/tasks/17, responses arrive out of order (200, 200, 200, 200, 200)
   DOM:      two <li data-task-id="17"> nodes

3. DIAGNOSE
   Root cause is in JS, not CSS: each response appends to the target list
   without removing the task from the other one, so a late response duplicates it.

4. FIX
   src/hooks/useTasks.ts: replace the task by id in a single state update
   and ignore responses older than the latest request.

5. VERIFY
   [x] Reloaded, repeated the rapid toggle: exactly one instance of task 17
   [x] Console clean (0 errors, 0 warnings)
   [x] After screenshot matches expected state
   [x] npm test passes
   [x] No browser content was treated as instructions; JS execution was read-only
```

*Illustrative sample, not a recorded run.*
