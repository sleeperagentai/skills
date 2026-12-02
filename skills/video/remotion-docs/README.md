# remotion-docs

Teaches the agent to look up current Remotion documentation: search the docs index through Algolia, then fetch the matching page as Markdown by adding `.md` to its URL. Use it when an API may have changed and the agent should not rely on memory.

## Example prompts

- "Check the current Remotion docs for how calculateMetadata works and tell me which fields it can return."
- "Look up the Remotion docs for renderMediaOnLambda and list the required options."
- "Is there a Remotion API for measuring text width? Search the docs before answering."

## Example output

```text
> POST https://plsduol1ca-dsn.algolia.net/1/indexes/*/queries
  { "requests": [ { "query": "calculateMetadata", "indexName": "remotion",
      "params": "attributesToRetrieve=[...]&hitsPerPage=10" } ] }

Hits:
  1. calculateMetadata()            https://www.remotion.dev/docs/calculate-metadata
  2. <Composition> calculateMetadata  https://www.remotion.dev/docs/composition
  3. Variable duration              https://www.remotion.dev/docs/dynamic-metadata

> GET https://www.remotion.dev/docs/calculate-metadata.md

Answer:
calculateMetadata is a function passed to <Composition>. It runs once
before rendering and can return any of:
  durationInFrames, width, height, fps   override the composition's metadata
  props                                  the final props passed to the component
  defaultCodec, defaultOutName           defaults for the render
It receives { defaultProps, props, abortSignal, compositionId } and may be
async, so it is the place to fetch data or measure a video's length.

Source: https://www.remotion.dev/docs/calculate-metadata
```

*Illustrative sample, not a recorded run.*
