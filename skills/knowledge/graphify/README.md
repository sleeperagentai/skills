# graphify

Turns a folder of code, docs, papers, images or video into a persistent knowledge graph, with an interactive HTML view, a `graph.json` and a plain-language `GRAPH_REPORT.md`. Reach for it to map an unfamiliar codebase, then ask questions against the graph instead of re-reading files.

## Example prompts

- "/graphify ./src"
- "How does a checkout request reach the payment gateway?" (answered from the existing graph in `graphify-out/`)
- "/graphify https://github.com/pallets/flask --mode deep"

## Example output

![Interactive graph view on a dark background: about 40 coloured nodes such as Cart, Order, CheckoutService, Database and PaymentGateway joined by edges, with a side panel listing eight named communities](readme-media/shop-graph.png)

Output of the first prompt above, captured from a real run of the skill on a small sample Python shop project (8 files). The image is `graphify-out/graph.html` opened in a browser.

The same run also writes `GRAPH_REPORT.md`. Trimmed excerpt:

```text
## Summary
- 40 nodes · 99 edges · 8 communities (3 shown, 5 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 12 edges (avg confidence: 0.95)
- Token cost: 0 input · 0 output

## God Nodes (most connected - your core abstractions)
1. `Order` - 14 edges
2. `Cart` - 12 edges
3. `CheckoutService` - 11 edges
4. `Database` - 10 edges
5. `PaymentGateway` - 10 edges

## Surprising Connections (you probably didn't know these)
- `CheckoutService` --uses--> `Cart`  [INFERRED]
  shop/checkout.py → shop/cart.py
```

Once the graph exists, questions are answered from it:

```text
$ graphify path "handle_checkout" "PaymentGateway"
Shortest path (2 hops):
  handle_checkout() --calls [EXTRACTED]--> build_service() --calls [EXTRACTED]--> PaymentGateway
```
