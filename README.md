# Metrifact Skills Plugin

14 job-shaped skills for performance marketing analysis on Google Ads, Meta
Ads, GA4, and Search Console, plus `metrifact`, a router skill
that picks the right one from plain language (15 skill files total). The
`report` skill can also fill a client's Google Sheet. Full
documentation, what each skill checks, and how it decides:
[metrifact.com/skills](https://metrifact.com/skills).

**These skills do nothing on their own.** Every one of them reads live
account data through the Metrifact MCP connector. Without a Metrifact
connection, the skills won't be able to read anything. [Connect Metrifact
here](https://app.metrifact.com/mcp) if you haven't already — the plugin
installs the connector alongside the skills, so this usually isn't a
separate step.

## Install (recommended): the plugin

1. Download `metrifact-skills.zip` from the latest release on this page.
2. In claude.ai, go to **Customize → Upload a plugin** and select the file.
3. If you've never connected Metrifact before, you may be prompted to
   authorize it here or the first time a skill tries to read your data.
4. Ask in plain language. The router skill included in the plugin picks the
   right one and tells you which it used.

**Skills mount when a conversation starts, not mid-conversation.** If you
install the plugin while a chat is already open, start a new chat before
expecting a skill to show up in that one.

## Install (alternative): individual files

Every skill, plus the router, is also available as its own `.md` file
under [`skills/`](skills/) (15 files), for anyone who wants one skill
instead of the full set. Upload one the same way through claude.ai's
Skills settings. You'll still need a Metrifact connection for it to do
anything.

## License

All rights reserved — see [LICENSE](LICENSE). You can download and use
this; you can't redistribute or repackage it.
