# Rank-in-Maps for Claude

Rank-in-Maps builds a second brain for your business. Start with local SEO.
Ask Claude what it already knows about one branch and which facts need checking.

- **A Business Brain you own.** Keep confirmed facts, evidence and decisions in
  your own Google Drive in Open Knowledge Format (OKF). A compatible agent
  with access to the files can use them when you switch tools.
- **An open, source-linked local SEO knowledge base.** Claude answers from
  published local SEO and Google Business Profile guidance, with sources.
- **Live data.** Google Search and Maps data, Search Console, Google Analytics,
  and your profile's reviews and posts.
- **Interactive views in the chat.** Audits, action plans, competitors,
  profile health, scorecards and approvals can render in clients that support
  MCP Apps.
- **Drafts you approve.** Review replies, posts, descriptions and category
  changes wait in your Rank-in-Maps action queue. Nothing reaches Google until
  you press OK, and Claude cannot approve its own drafts.

## What's in the plugin

- The Rank-in-Maps remote MCP server, `https://app.ctbmarketing.com/mcp`
  (Streamable HTTP, OAuth sign-in; no API keys).
- The `rim-start` skill, which routes plain-language requests to the right tools,
  and the `rank-in-maps-last-30-days` skill. All instructions ship in the
  plugin; nothing is loaded from a server at run time.
- Commands: `/rank-in-maps:start`, `/rank-in-maps:audit`,
  `/rank-in-maps:approvals`, `/rank-in-maps:rank-map`,
  `/rank-in-maps:last30days`.

The package contains Markdown instructions, JSON configuration and an icon.
The MCP server runs remotely.

## Getting started

1. In Claude Code, add the marketplace and install the plugin:

   ```
   /plugin marketplace add MrBigleg/rank-in-maps-plugin
   /plugin install rank-in-maps@rank-in-maps
   ```

   Sign in to Rank-in-Maps when Claude asks.
2. Ask **Start with Rank-in-Maps**. If you need to connect a business, Claude
   shows you the matching Google listing and asks you to confirm it first.
3. Ask **What do you already know about this branch, and where did you find it?**
   Claude checks the saved business facts and flags any gaps.

## Data it sends

Your requests go to the Rank-in-Maps server, which reads your Google Business
Profile (and, if you connect them, Search Console, Google Analytics and Google
Drive) with your OAuth consent. Changes to Google are staged as drafts and
published only after you approve them in the Rank-in-Maps dashboard. Paid
actions always ask first.

- Privacy policy: https://www.rank-in-maps.com/privacy
- Terms: https://www.rank-in-maps.com/terms
- Support: craig@ctbmarketing.com or this repository's issues

## Licence

MIT. See [LICENSE](LICENSE).
