# Spec format

The one object that drives the diagram, and the vocabulary the renderer understands. Read before writing the spec.

One plain object drives everything. The renderer never contains diagram-specific code; the caller only says what the world looks like now.

```js
const spec = {
  style: 'iso',                       // 'iso' | 'flat'
  background: 'tiles',                // 'tiles' | 'dots' | 'dashed' | 'none' | { width, height, svg } for a custom tile
  nodes: {
    client: { kind: 'device',  at: [0, 4],  label: 'Browser' },
    gw:     { kind: 'service', at: [4, 4],  label: 'API Gateway', tone: 'orange', glyph: 'gateway' },
    orders: { kind: 'service', at: [8, 2],  label: 'Orders', group: 'vpc' },
    db:     { kind: 'store',   at: [12, 2], label: 'Postgres', group: 'vpc' }
  },
  groups: { vpc: { label: 'Private network' } },
  links: {
    in:   { from: 'client', to: 'gw', label: 'HTTPS' },
    call: { from: 'gw', to: 'orders', label: 'gRPC' },
    sql:  { from: 'orders', to: 'db', style: 'dashed' }
  },
  flows: { checkout: { route: ['in', 'call', 'sql'], kind: 'request', rate: 0.9, returns: true } },
  steps: [                            // omit for non-stepped diagrams
    { caption: 'The browser calls the gateway.', show: ['client', 'gw', 'in'], play: [] },
    { caption: 'The gateway forwards to Orders.', show: '+orders,call', play: ['checkout'],
      set: { gw: { load: 0.4 } }, note: { orders: 'validates cart' } }
  ],
  details: { db: 'Primary + 2 read replicas. 40 GB.' }   // shown on hover/click
};
```

Keep ids stable across steps so a node that persists animates in place. Each step resolves to a full state of the scene, so any step can be shown directly.

## Vocabulary

Give the renderer a small fixed vocabulary and add to it only when a diagram needs something new.

**Node kinds**

| Kind | Drawn as | Use for |
|---|---|---|
| `service` | Rounded extruded block with a glyph on top (server, balancer, gateway, globe, cache, function) | Anything that runs code |
| `store` | Cylinder | Databases, object storage, caches that hold data |
| `device` | Laptop or phone | A single client |
| `crowd` | Grid of small people on a slab, with a count label | Many users or clients at once |
| `queue` | Row of slots that fill and drain | Queues, logs, buffers |
| `external` | Block with a dashed outline and muted fill | Third-party systems outside the user's control |
| `panel` | Floating note card with a title and monospace lines | Tallies, formulas, a table of timings |
| `ghost` | Dashed empty outline | Something planned, removed, or about to appear |

Groups are drawn as labelled floor regions under their members. A `ring` layout option places nodes evenly on a circle (hash rings, peer clusters).

**Node state**: `load` (0..1 meter above the node; omit to hide), `status` (`ok`, `hot` tints toward red, `down` greys and sinks the node, `standby` muted until promoted), `badges` (short pills above the node, each with text, a tone and an optional icon), `sub` (second label line), `dim`.

**Link options**: `via` waypoints for elbows (a point, or "x of this node, y of that node"), `heads` (`end`, `both`, `none`), `label` (pill at the midpoint), `style`: `solid`, `dashed` (async or occasional), `off` (exists but inactive, muted), `cut` (broken, with a gap and a mark), `beat` (heartbeat or health-check pulse).

**Flow options**: `route` (links travelled in order), `kind` (sets the packet's colour and shape and its legend entry: request, response, heavy, write, ping, failed), `rate` (packets per second), `returns` (travel back along the route, switching to the response look on the way home).

**Narrow variants**: `atNarrow` on a node and `viaNarrow` on a link describe the portrait arrangement used on narrow containers (see Narrow containers in [rendering.md](rendering.md)). A link that needs no bends there takes `viaNarrow: []`.
