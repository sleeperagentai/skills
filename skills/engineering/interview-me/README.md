# interview-me

Interviews you one question at a time, each with the agent's own guess attached, until it can state what you actually want and you confirm it with an explicit yes. Reach for it before any plan, spec or code exists, when a request is still vague about who it is for, why, or what success looks like.

## Example prompts

- "Build me a dashboard for our metrics. Interview me first so we are sure what I need."
- "Grill me on this: I want to rewrite our billing service in Go. Are we sure?"
- "Before we start on the onboarding redesign, stress-test my thinking about who it is for."

## Example output

```text
HYPOTHESIS: You want a way to answer "how are we doing?" in standup, and
"dashboard" came to mind because that is the conventional answer.
CONFIDENCE: ~30%, missing: who it is for, what "metrics" are, what success looks like

Q:     When you say "how are we doing?", who is asking: you alone, the
       engineering team in standup, or someone up the chain?
GUESS: The engineering team in standup, because "our" usually scopes that way.
       If it is for execs, the metrics and the framing change a lot.

> It's actually for me. I keep losing track of which experiments are running.

Updated read: a personal experiment tracker, not a team dashboard.
Confidence: ~60%, still missing: what done looks like.

  ... (a few more questions, one per turn) ...

Here's what I now think you want:

- Outcome:      One list of every running experiment with its owner and status
- User:         You, checking it a few times a week
- Why now:      Experiments are spread across docs and two were forgotten
- Success:      You can name every live experiment in under a minute
- Constraint:   No new tool to maintain, it lives where you already work
- Out of scope: Charts, team access, pulling results automatically

Yes / no / refine?
```

*Illustrative sample, not a recorded run.*
