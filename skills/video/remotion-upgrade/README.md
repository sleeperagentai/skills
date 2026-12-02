# remotion-upgrade

Upgrades `remotion` and every `@remotion/*` package in a project to the same latest version, aligns companion packages such as `zod` and `mediabunny`, and updates the installed Remotion skills. Reach for it when a project is behind or its Remotion packages have drifted to different versions.

## Example prompts

- "Upgrade Remotion in this project to the latest version."
- "I get a warning about mismatched Remotion versions after adding `@remotion/player`. Sort it out."
- "Update Remotion across our pnpm workspace and tell me what changed in the releases since our version."

## Example output

```text
Package manager: npm (package-lock.json), no workspaces.
@remotion/cli is installed locally, so using the CLI upgrade.

$ npx remotion upgrade
$ npx remotion versions

Updated to 4.0.548 (was 4.0.527):
  remotion
  @remotion/cli
  @remotion/google-fonts
  @remotion/media
  @remotion/rough-notation

Companion packages now match what @remotion/studio expects: zod, mediabunny.
Project-local Remotion skills were updated by the same command.

Diff reviewed: only package.json and package-lock.json changed, and all
Remotion packages are on one version.
```

*Illustrative sample, not a recorded run.*
