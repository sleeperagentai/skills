# macos-computer-use

Guidance for Hermes's `computer_use` tool, which drives native Mac apps in the background (screenshots, clicks, typing, scroll, drag) without moving the user's cursor, taking keyboard focus or switching Spaces. Use it for tasks that need real Mac apps such as Finder, Mail or Figma. Web pages, file edits and shell commands have better tools.

## Example prompts

- "In Finder, open my Downloads folder and tell me the three most recently added files. Don't bring the window to the front."
- "In the Figma desktop app, drag the 'Hero' frame onto the 'Archive' page in the left sidebar."
- "Take a screenshot of the Xcode build errors panel and send it to me here."

## Example output

```text
computer_use(action="capture", mode="som", app="Finder")
  #1  AXButton 'Back' @ (12, 52, 28, 28) [Finder]
  #4  AXStaticText 'Downloads' @ (18, 214, 140, 20) [Finder]
  #9  AXButton 'Date Added' @ (620, 88, 120, 20) [Finder]
  ...

computer_use(action="click", element=4, capture_after=True)
  -> Downloads folder shown, list view

computer_use(action="click", element=9, capture_after=True)
  -> sorted by Date Added, newest first
  #12 AXStaticText 'invoice-2026-11.pdf' @ (210, 112, 380, 20) [Finder]
  #13 AXStaticText 'Screenshot 2026-12-01 at 09.14.png' @ (210, 132, 380, 20) [Finder]
  #14 AXStaticText 'hermes-desktop-0.9.2.dmg' @ (210, 152, 380, 20) [Finder]

The three most recently added files in Downloads are:
1. invoice-2026-11.pdf
2. Screenshot 2026-12-01 at 09.14.png
3. hermes-desktop-0.9.2.dmg

The Finder window was not raised and your cursor was not moved.
```

*Illustrative sample, not a recorded run.*

The tool can return screenshots, but its product is actions on the desktop, not an image. No image: running this skill needs Hermes with the `computer_use` tool (cua-driver) and macOS Accessibility and Screen Recording permissions.
