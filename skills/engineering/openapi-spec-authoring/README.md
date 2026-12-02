# openapi-spec-authoring

A procedure for adding routes and schemas to an OpenAPI 3.1 spec: when to inline and when to split into `$ref`-ed files, how cross-file refs must be written, and how to validate with Redocly while separating new errors from ones that were already there.

## Example prompts

- "Add the 24 new auth routes (OTP, 2FA enrol, sessions) to `docs/openapi/openstudio.yaml`. Split them into their own file and make sure the spec still bundles."
- "Redocly says `no-unresolved-refs` on `docs/openapi/webhooks.yaml` after I moved the paths out of the main spec. Fix the refs."
- "Document `POST /internal/me/2fa/enroll` in our OpenAPI spec and tell me whether any lint errors are mine."

## Example output

```text
Split: 24 routes, a separate surface, so they go in two new files.
  docs/openapi/auth.yaml          paths (own `openapi: 3.1.0` header)
  docs/openapi/auth-schemas.yaml  schemas

# docs/openapi/openstudio.yaml
tags:
  - name: Auth
paths:
  /auth/otp/verify: { $ref: './auth.yaml#/paths/~1auth~1otp~1verify' }

# docs/openapi/auth.yaml (refs back to the main spec carry the filename)
      responses:
        '400': { $ref: './openstudio.yaml#/components/responses/BadRequest' }

$ npx -y @redocly/cli@latest bundle docs/openapi/openstudio.yaml -o /tmp/bundled.yaml
bundled successfully
$ npx -y @redocly/cli@latest lint docs/openapi/openstudio.yaml --max-problems 500
37 errors, 12 warnings

Baseline before my edits: 37 errors, all legacy `nullable: true` in the main
spec. New errors in files I touched: 0. New nullable fields use
`type: [string, "null"]`. The legacy ones are left for a separate migration PR.
```

*Illustrative sample, not a recorded run.*
