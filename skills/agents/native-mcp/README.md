# native-mcp

Documents the MCP client built into Hermes Agent: how to declare stdio or HTTP MCP servers in `~/.hermes/config.yaml`, how their tools get named and registered, and how to fix connection problems. Reach for it when you want an MCP server's tools available in every Hermes conversation.

## Example prompts

- "Add the filesystem MCP server for ~/projects and the time server to my Hermes config, and tell me what the tools will be called."
- "Connect Hermes to our remote MCP endpoint at https://mcp.internal.company.com/mcp with a bearer token and a 300 second tool timeout."
- "Hermes logs 'Failed to connect to MCP server github' at startup. Work out why."

## Example output

```yaml
# ~/.hermes/config.yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"]
    timeout: 30
  time:
    command: "uvx"
    args: ["mcp-server-time"]
```

```text
Restart Hermes Agent to pick this up (there is no hot reload).

Tools are registered as mcp_{server_name}_{tool_name}:
  mcp_filesystem_read_file
  mcp_filesystem_write_file
  mcp_filesystem_list_directory
  mcp_time_get_current_time

Notes
- Requires the mcp Python package (pip install mcp). Without it MCP is silently disabled.
- The stdio subprocess only inherits PATH, HOME, USER, LANG, LC_ALL, TERM, SHELL,
  TMPDIR and XDG_* variables. Pass anything else through the env key.
- If a tool is missing, check the key is mcp_servers (not mcp or servers) and the
  YAML indentation, then read the startup log for connection messages.
```

*Illustrative sample, not a recorded run.*
