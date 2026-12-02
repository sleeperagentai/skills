# interactive-architecture-diagram

Builds one interactive, animated diagram of a software or infrastructure architecture in plain JavaScript and SVG, with no framework or dependencies. It first works out what kind of picture the request needs (request path, topology, pipeline, failure and recovery, and so on), confirms that with you, then delivers a self-contained HTML file or a drop-in module.

## Example prompts

- "Show what happens when a shopper clicks Pay in our checkout: browser, API gateway, Orders service, Payments service, Stripe and Postgres. I want to step through it hop by hop."
- "Diagram our production deployment for onboarding: two regions, a VPC in each, the six services in `docs/architecture.md` and what talks to what. Flat boxes and arrows, as a module for our Vue docs site."
- "Animate what happens when the primary Postgres node dies and the replica is promoted, with a button to kill the node."

## Example output

![Animated isometric diagram of a checkout request: a packet travels from the browser through the API gateway to the Orders service, on to Payments and Stripe, into Postgres, and the response returns, while a step timeline and an elapsed-time tally advance](readme-media/checkout-request-path.gif)

Output of the first prompt above, captured from a real run of the skill. The questions the skill asks before building were answered with its recommended options:

```text
Shape        request path (runner-up: topology)
Interaction  step through with Next and Back
Style        isometric blocks
Destination  standalone artifact, one HTML file
Look         follow the system colour mode, default warm paper palette
Background   isometric tiles
Components   6 nodes, 1 group, 5 links, 5 steps
```

The same file in dark mode, on the "Charge card" step:

![Dark-mode view of the same diagram on step 3 of 5: Orders, Payments and Stripe are lit, Postgres is dimmed, and the caption card reads 318 ms elapsed](readme-media/checkout-charge-step-dark.png)

Latency figures in the diagram are illustrative and labelled as such, as the skill requires when real numbers are not supplied.
