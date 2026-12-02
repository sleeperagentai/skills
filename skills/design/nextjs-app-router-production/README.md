# nextjs-app-router-production

A playbook of standing rules for building and shipping Next.js App Router apps (13+, checked on 15.x): misleading `next build` errors, stale `.next` types, async `params`, client and server boundaries, CORS and cookie proxying to a separate API, and a checklist to run before saying an app "builds".

## Example prompts

- "`pnpm --filter web build` dies prerendering `/404` with `<Html> should not be imported outside of pages/_document`. I only touched one component. Find the cause and fix it."
- "Login against our API on :4000 succeeds but the dashboard on :3001 keeps returning 401. Wire up the proxy in `apps/web/next.config.js` so the session cookie works in dev."
- "After upgrading to Next 15, `app/projects/[id]/page.tsx` passes `tsc` but fails the build with a `PageProps` constraint error. Fix it."

## Example output

```text
$ env | grep NODE_ENV
NODE_ENV=development

$ git stash -u && rm -rf apps/web/.next && pnpm --filter web build
 ⚠ You are using a non-standard "NODE_ENV" value in your environment.
Error occurred prerendering page "/404"
Error: <Html> should not be imported outside of pages/_document.
$ git stash pop

Same error on a clean tree, so it is not your diff. The warning at the top is
the real signal: the shell exports NODE_ENV=development and static generation
of /404 crashes because of it. Nothing imports <Html>.

$ NODE_ENV=production pnpm --filter web build
 ✓ Compiled successfully
 ✓ Generating static pages (9/9)
Route (app)
┌ ○ /
├ ○ /_not-found
├ ƒ /projects/[id]
└ ○ /settings

Checklist
- typecheck: clean
- build: passes, expected routes listed (static ○, dynamic ƒ)
- dev server: /, /settings, /projects/demo all return 200
- dev log: no "Syntax Error"
- dev server stopped on :3001

Keep NODE_ENV=development for `pnpm dev`. For CI, unset NODE_ENV before the build.
```

*Illustrative sample, not a recorded run.*
