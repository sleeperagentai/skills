# webhook-subscriptions

Creates and manages Hermes webhook subscriptions, so an external service (GitHub, GitLab, Stripe, CI, a monitoring tool) can trigger an agent run or a direct chat notification by POSTing an event to a URL. Covers enabling the webhook platform, prompt templates with payload fields, delivery targets and troubleshooting.

## Example prompts

- "Whenever a new issue is opened on my GitHub repo, have Hermes triage it and send the result to my Telegram group."
- "Forward Stripe `payment_intent.payment_failed` events straight to Discord, with no agent run."
- "My GitLab pipeline webhook returns a signature error. Help me debug the subscription."

## Example output

```text
$ hermes webhook list
No subscriptions. Webhook platform is enabled on port 8644.

$ hermes webhook subscribe github-issues \
    --events "issues" \
    --prompt "New GitHub issue #{issue.number}: {issue.title}\n\nAction: {action}\nAuthor: {issue.user.login}\nBody:\n{issue.body}\n\nPlease triage this issue." \
    --deliver telegram \
    --deliver-chat-id "-100123456789"

Created subscription: github-issues
  webhook_url: <URL on your gateway host, port 8644>
  secret:      <generated HMAC secret>

$ hermes webhook test github-issues
Route matched, agent run triggered, response delivered to telegram.

Now add it in GitHub: repo Settings -> Webhooks -> Add webhook
  Payload URL:  the webhook_url above (must be reachable from GitHub;
                use a tunnel such as cloudflared for local development)
  Content type: application/json
  Secret:       the secret above
  Events:       Issues
```

*Illustrative sample, not a recorded run.*
