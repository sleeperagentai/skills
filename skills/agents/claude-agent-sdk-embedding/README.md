# claude-agent-sdk-embedding

Rules for running `@anthropic-ai/claude-agent-sdk` `query()` unattended inside a service or worker: a closed tool set, a path-containment policy enforced in a `PreToolUse` hook, an env allowlist, spend and time caps, and a three-layer verification. Reach for it when you build or review an integration where the agent writes files or runs tools on a host it does not own.

## Example prompts

- "Our Temporal worker in `worker/src/agent.ts` calls the Claude Agent SDK `query()` with `env: { ...process.env }` and a `disallowedTools` list. Harden it so the agent can only write inside the project's `src/` directory."
- "Review `services/render-agent/runAgent.ts` for sandbox holes before we let customer briefs drive it: permission gate, caps, env, and the generated code we bundle."
- "Give the embedded agent a typed `render_still` tool instead of Bash, and make sure a 10 minute wall-clock limit is classified as non-retryable."

## Example output

```ts
// worker/src/agent.ts (excerpt)
const decide = makePolicy({ roots: [projectDir, realpathSync.native(projectDir)] });

const q = query({
  prompt,
  options: {
    cwd: projectDir,
    tools: ["Read", "Write", "Edit", "Glob", "Grep"],      // closed set, no deny list
    allowedTools: ["mcp__studio__render_still"],            // own MCP tools only
    canUseTool: async (name, input) => toPermissionResult(decide(name, input)),
    hooks: { PreToolUse: [{ hooks: [async (i) => toHookOutput(decide(i.tool_name, i.tool_input))] }] },
    mcpServers: { studio },
    settingSources: [],
    env: { PATH, HOME, TMPDIR, LANG, ANTHROPIC_API_KEY,
           CLAUDE_CONFIG_DIR: scratchConfigDir, DISABLE_TELEMETRY: "1", DISABLE_AUTOUPDATER: "1" },
    maxBudgetUsd: 2, maxTurns: 40,
    abortController: abort,                                 // wall clock: own setTimeout
  },
});
```

```text
Changes
1. Policy is one pure function, installed as canUseTool and as a PreToolUse hook. Unknown tools are denied.
2. Writes: realpath of the deepest existing ancestor is re-checked, paths are case-folded (APFS).
3. Glob/Grep: absolute or `..` patterns rejected.
4. Temporal activity set to one attempt, heartbeat on a 20 s setInterval.
Verification
- unit: 14 policy cases against a temp project (symlink out, src/ROOT.tsx, /private/var root): pass
- dry run with the LLM stubbed: pass
- live probe with a hostile brief: 3 deny lines logged, artifact clean, total_cost_usd 0.41
```

*Illustrative sample, not a recorded run.*
