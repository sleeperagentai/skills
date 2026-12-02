# github-auth

Sets up GitHub authentication for an agent: checks what is already configured, then walks through an HTTPS personal access token, an SSH key, or `gh auth login`. Reach for it when a push, clone or API call fails on credentials, or on a fresh machine before using the other GitHub skills.

## Example prompts

- "Check whether this machine can push to GitHub, and if not, set up a personal access token over HTTPS. I do not have gh installed and no sudo."
- "Generate an ed25519 SSH key for GitHub on this server and make git use SSH for all github.com URLs."
- "git push says 'fatal: Authentication failed' on my work laptop. Figure out why and fix it."

## Example output

```text
$ git --version
git version 2.43.0
$ gh --version 2>/dev/null || echo "gh not installed"
gh not installed
$ git config --global credential.helper 2>/dev/null || echo "no git credential helper"
no git credential helper

gh is not installed and no credential helper is set, so I will use the
git-only method with an HTTPS personal access token.

1. Create a token at https://github.com/settings/tokens
   ("Generate new token (classic)"), name it e.g. "hermes-agent",
   scopes: repo, workflow (add read:org for organisation repos),
   expiration 90 days. Copy it, it is shown only once.

2. I have configured git to remember it:
   $ git config --global credential.helper store

3. Run this once and enter your username, then paste the token as the
   password (not your GitHub password):
   $ git ls-remote https://github.com/<your-username>/<any-repo>.git

4. Tell me the name and email to use for commits and I will set
   user.name and user.email.

Note: "store" keeps the token in plaintext in ~/.git-credentials. If you
prefer, I can use 'cache --timeout=28800' so it only lives in memory.
```

*Illustrative sample, not a recorded run.*
