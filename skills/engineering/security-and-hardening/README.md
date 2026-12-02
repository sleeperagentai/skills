# security-and-hardening

Hardens web application code against common vulnerabilities: threat model first (trust boundaries, assets, STRIDE), then concrete controls for input validation, auth and sessions, headers and CORS, SSRF, secrets, dependencies, personal data and LLM features. Reach for it when a feature accepts untrusted input, handles logins or PII, calls third parties, or when you need to triage a dependency audit.

## Example prompts

- "Audit the login and password reset flow in `src/routes/auth.ts` against the OWASP Top Ten and fix what you find."
- "We're adding an import-from-URL feature to the image proxy. Make the server-side fetch safe against SSRF."
- "`pnpm audit` reports 3 high and 1 critical finding. Triage them by reachability and tell me which to fix before Friday's release."

## Example output

```
THREAT MODEL: login + password reset (src/routes/auth.ts)

Trust boundaries: POST /login body, POST /reset body, reset link token (email), session cookie
Assets: password hashes, session tokens, reset tokens, account takeover

Findings
1. [High] Spoofing, A07: no rate limit on POST /login. Unlimited password guessing.
   Fix: 10 attempts per 15 min, backed by Redis (two instances serve traffic, so
   an in-memory counter would allow 2x the limit).
2. [High] Info disclosure, A02: session cookie set without httpOnly or sameSite.
   Fix: httpOnly, secure, sameSite 'lax', maxAge 24h; secret from SESSION_SECRET.
3. [Medium] Info disclosure: /reset returns "no account for that email".
   Fix: same generic response whether or not the account exists.
4. [Medium] Tampering: request body used unvalidated.
   Fix: zod schema at the route boundary, reject with 422 and structured details.
5. [Low] Error handler returns err.stack to the client.
   Fix: generic error body, internals to server logs only.

Ask first (needs your approval before I change it):
- Bumping bcrypt rounds from 10 to 12 changes auth logic and rehashes on next login.

Abuse-case tests added first: 11th login attempt in 15 min gets 429; reset for an
unknown email returns the same body and status as a known one.

Verification: pnpm audit clean of reachable critical/high; no secrets in the diff;
helmet headers present on /login response.
```

*Illustrative sample, not a recorded run.*
