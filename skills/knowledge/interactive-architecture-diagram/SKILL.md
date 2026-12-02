---
name: "interactive-architecture-diagram"
description: "Create interactive, animated architecture diagrams in framework-free JS + SVG, delivered as a self-contained artifact or a drop-in module. Use for any request to diagram, visualize or animate a system, service, network, pipeline or infrastructure design."
---

# Interactive architecture diagram

Build one interactive diagram of a software or infrastructure architecture: components, the connections between them, and the things that move or change. The output is plain JavaScript and SVG with no framework and no dependencies, so the same diagram works as a standalone artifact or inside any codebase.

This skill covers the diagram only. It does not build a site, course shell, navigation or lesson system around it.

The work has a fixed order: **find the shape, confirm it with the user, inventory the parts, then build.** Most bad diagrams come from skipping the first two: the right boxes drawn in the wrong kind of picture.

## 1. Determine the subject shape

An architecture can be drawn many ways, and the right one depends on what the viewer should understand afterwards, not on the system itself. Read the request for that outcome and match it to a shape.

| Shape | The viewer should understand | Signals in the request | Layout | What moves |
|---|---|---|---|---|
| **Request path** | What happens, hop by hop, when one thing is asked for | "what happens when", "trace", "lifecycle of a request", latency | Actors along a line or gentle arc, in travel order | One packet travelling out and back; time adding up |
| **Topology** | What exists and what talks to what | "overview", "our architecture", "how is it deployed", onboarding | Tiers or zones; grouped by boundary (region, VPC, team) | Little: hover/click to inspect, optional ambient traffic |
| **Evolution** | Why the design is the way it is | "how to scale", "from one server to", "why do we need X" | Starts small, grows step by step around a stable core | Components appear, load shifts, metrics improve |
| **Pipeline** | How data is transformed from source to sink | ETL, streaming, queues, CI/CD, "flow of data" | Left-to-right stages with buffers between | Items flowing, queues filling, backpressure |
| **Failure and recovery** | What breaks and how the system survives | failover, outage, retries, redundancy, "what if X dies" | Topology with redundant pairs made obvious | A node dies, traffic reroutes, a standby takes over |
| **Protocol exchange** | Who says what to whom, in what order | handshake, consensus, auth flow, saga, 2PC | Few actors, evenly spaced; messages are the subject | Messages in strict order, state labels changing |
| **Comparison** | How two designs differ under the same conditions | "X vs Y", "monolith or microservices", before/after | Two panels sharing one scale and one input | The same load applied to both, outcomes diverging |
| **Drill-down** | How a big system decomposes | very large systems, C4-style levels, "zoom into" | Boundaries containing boundaries | Click a container to open it; breadcrumb back |

How to decide:

- Ask what single sentence the viewer should be able to say afterwards. "Requests go through the gateway, then..." is a request path. "We have three services and two stores" is a topology. "We added a cache because..." is an evolution.
- Verbs point to moving shapes (path, pipeline, failure, protocol); nouns point to structural ones (topology, drill-down).
- A request can blend two shapes (a topology that then plays a failure). Choose one as primary; the other becomes a mode or a later step.
- If the system has more than about 12 components, plan a drill-down or split into several diagrams rather than shrinking everything.
- If nothing in the request reveals the outcome, do not guess silently: that is what step 2 is for.

## 2. Propose the shape and confirm before building

Do not start drawing until the user has agreed to the shape. Put a short proposal in front of them:

1. **The shape you inferred and why**, in one sentence tied to their words. Name the runner-up shape and what it would show instead, so the choice is real.
2. **Questions**, as multiple choice where a question tool is available, with your recommendation first. Ask only what the request did not already answer. When more than four questions remain, ask in two rounds: first what the diagram shows (outcome, interaction, style, destination), then how it looks (mode and palette, background):
   - **Outcome/shape**: "Which of these should the diagram make clear?" with two or three shapes phrased as outcomes, not jargon ("Follow one request through the system" rather than "request path").
   - **Interaction level**: static with hover details / step through with Next and Back / continuous animated traffic / live controls (kill a node, change load).
   - **Visual style**: isometric 3D blocks, or flat boxes and arrows. Isometric is friendlier and suits up to about 10 components; flat is denser and suits large topologies and protocol exchanges.
   - **Destination**: a standalone artifact to view and share, or a module for their codebase (and which framework, if any).
   - **Look and mode**: the colour mode (follow the system setting / light only / dark only / system plus a visible toggle) and the palette (the default warm paper look / match a design system or brand colours they supply / neutral greys). Recommend "follow system" and the default palette. Skip this question when the destination is a codebase that already has design tokens: read the tokens and map them to the diagram's variables instead, and say that you did.
   - **Background**: what sits behind the diagram. Offer isometric tiles (the default for isometric style; a square grid in flat style), dots, dashed grid lines, or plain, and always leave room for a custom answer in the user's own words ("blueprint paper", "circuit traces", "hex mesh", "graph paper"). Build whatever they describe as a repeating pattern. If their description is too loose to draw, propose one concrete reading of it and confirm in a line before building.
3. If the component list is not known, ask for it or for the source (a doc, a repo, a description) in the same round.

Then restate the agreed brief in two or three lines (shape, interaction, style, destination, look and mode, background, component count) and build. If the user is unavailable or said to proceed without questions, pick the most likely shape, state the assumption at the top of the reply, and keep the spec easy to re-shape.

## 3. Inventory

Write the parts down as data before any drawing code:

- **Components**: id, kind, label, group.
- **Groups**: boundaries such as region, network, team or trust zone.
- **Connections**: from, to, direction, protocol or label, sync/async.
- **Flows**: named routes across connections ("checkout request": client -> gateway -> orders -> db).
- **Steps** (if stepped): what is visible and what changed at each, with a one- or two-sentence caption.
- **Numbers** worth showing: latency per hop, load, replica counts. Only real or clearly illustrative figures; label illustrative ones as such.

Use the user's own names for things. Do not invent components to make the picture look fuller.

## 4. Build

The details for each stage are in `references/`. Read a file when you reach its stage, not before, and read only the files the agreed brief needs.

| Stage | Read | When |
|---|---|---|
| Write the spec | [references/spec.md](references/spec.md) | Always, before any drawing code |
| Set up the renderer | [references/rendering.md](references/rendering.md) | Always: layers, projection, spacing, fit, narrow containers, theme |
| Draw the nodes | [references/isometric.md](references/isometric.md) or [references/flat.md](references/flat.md) | Only the file for the style agreed in step 2 |
| Animate | [references/motion.md](references/motion.md) | Whenever anything moves: steps, transitions, packets |
| Add controls | [references/interaction.md](references/interaction.md) | Always; use only the parts for the agreed interaction level |
| Package | [references/packaging.md](references/packaging.md) | Always: the factory, and artifact or codebase delivery |
| Check | [references/checklist.md](references/checklist.md) | Always, with the diagram open, before delivering |

Rules that hold at every stage:

- One plain spec object drives everything. The renderer never contains diagram-specific code.
- Build only the style agreed in step 2, and only the controls for the agreed interaction level.
- No framework, no dependencies, no network requests, no external fonts or icon sets, no storage.
- All colours come from CSS custom properties, so the diagram works in light and dark.
- If the checklist shows the one-sentence outcome from step 1 is not obvious, the shape is wrong: go back to step 1 rather than adding annotations.
