# blogwatcher

Tracks blogs and RSS/Atom feeds with the `blogwatcher-cli` tool: add sites, scan them for new posts, list unread articles and mark them read. Reach for it when you want an agent to keep up with a set of blogs and tell you what is new.

## Example prompts

- "Start watching xkcd.com and simonwillison.net, then tell me what's new."
- "Import my Feedly export `subscriptions.opml` and list the unread articles in the Engineering category."
- "The Acme changelog at https://acme.example/changelog has no RSS feed. Track it by scraping the `article h2 a` links, and mark everything so far as read."

## Example output

```text
$ blogwatcher-cli add "xkcd" https://xkcd.com
$ blogwatcher-cli add "Simon Willison" https://simonwillison.net
$ blogwatcher-cli scan
Scanning 2 blog(s)...

  xkcd
    Source: RSS | Found: 4 | New: 4
  Simon Willison
    Source: RSS | Found: 30 | New: 30

Found 34 new article(s) total!

$ blogwatcher-cli articles --blog "xkcd"
Unread articles (4):

  [1] [new] Barrel - Part 13
       Blog: xkcd
       URL: https://xkcd.com/3095/
       Published: 2026-04-02
       Categories: Comics, Science

  [2] [new] Volcano Fact
       Blog: xkcd
       URL: https://xkcd.com/3094/
       Published: 2026-04-01
       Categories: Comics
  ...
```

*Illustrative sample, not a recorded run.*

The agent then summarises the new posts in chat and can mark them read with `blogwatcher-cli read <id>` or `blogwatcher-cli read-all`.
