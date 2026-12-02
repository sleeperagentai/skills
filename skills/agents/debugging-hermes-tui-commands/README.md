# debugging-hermes-tui-commands

A checklist for fixing Hermes slash commands that misbehave in the TUI. It walks the three layers a command passes through (the Python `COMMAND_REGISTRY`, the `tui_gateway` bridge, and the Ink/TypeScript frontend) to find which one is out of sync.

## Example prompts

- "`/details` works when I type it in the Hermes TUI but it never shows up in the `/` autocomplete list. Find out why and fix it."
- "`/details collapsed` saves `details_mode` to config.yaml but the open tool sections stay expanded until I restart the TUI. Make it apply live."
- "Add a new `/focus` slash command with `on` and `off` subcommands that works in both the CLI and the TUI."

## Example output

```text
Investigation
  search_files --pattern "/details" --file_glob "*.ts" --path ui-tui/
    -> ui-tui/src/app/slash/commands/core.ts:88   local handler exists
  search_files --pattern "details" --path hermes_cli/commands.py --context 3
    -> no matches

Cause
  The command is defined only in the Ink frontend. Autocomplete data ships
  from the Python COMMAND_REGISTRY, so the TUI never offers it.

Fix (hermes_cli/commands.py)
  CommandDef("details", "Set how much tool and thinking detail is shown", "Configuration",
             cli_only=True,
             args_hint="[collapsed|expanded|hidden]",
             subcommands=("collapsed", "expanded", "hidden")),

Verification
  npm --prefix ui-tui run build      -> ok
  hermes --tui, type "/"             -> /details listed with description and args hint
  /details collapsed                 -> sections collapse at once, config.yaml updated
```

*Illustrative sample, not a recorded run.*
