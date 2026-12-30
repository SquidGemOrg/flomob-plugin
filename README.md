# Flomob plugin

Slash commands that put [Flomob](https://flomob.com)'s library of real mobile
game UI to work in Claude Code: design reviews of your own screens,
inspiration, flows, live ops updates and App Store player reviews.

It connects Flomob's MCP server (`https://api.flomob.com/mcp`) for you. You
need a Flomob Pro account.

## Install

```
/plugin marketplace add SquidGemOrg/flomob-plugin
/plugin install flomob@flomob
```

Then run `/mcp`, pick the Flomob server and choose Authenticate to sign in.

If you added Flomob before with `claude mcp add`, remove it
(`claude mcp remove flomob`) so you don't have two Flomob servers.

## Commands

| Command | What it does |
| --- | --- |
| `/flomob:design-review [notes]` | Full review of a screen you share: score, findings by rule, fixes, and real screens to compare with. Saved in `.flomob/reviews/`. |
| `/flomob:quick-check [notes]` | The three fixes with the most impact, no score. |
| `/flomob:fix-brief [screen]` | Turns the last review into a prompt for the AI tool that made the design. |
| `/flomob:game-setup` | Writes `GAME.md`: genre, games it feels like, players, monetization, art direction. Reviews use it. |
| `/flomob:ignore-finding <rule> [screen] <reason>` | Stops reviews reporting a rule you chose to keep. Store-policy and player-protection rules can't be ignored. |
| `/flomob:inspiration <topic>` | Real screens and clips, e.g. "shop screens in puzzle games". |
| `/flomob:flows <flow>` | How real games handle a flow step by step, e.g. "daily login reward". |
| `/flomob:updates <game or topic>` | What games changed: releases, events, listing changes, chart moves. |
| `/flomob:player-reviews <game>` | What players say in App Store reviews, grouped by theme. |
| `/flomob:teardown <game>` | One-page teardown: store facts, screens, flows, live ops and complaints. |
| `/flomob:collected [collection \| screens \| videos \| flows]` | Your collected screens, videos and flows, and your collections (plus the ones you follow). Name a collection to open it. |

The prefix is optional when no other command has the same name:
`/design-review` works too.

## Privacy

Your designs, `GAME.md`, saved reviews and `.flomob/ignore.md` stay in your
project. Flomob's tools only receive names (screen types, genres, games), your
search text and the plugin's version. We record which tools are used and what is
searched for, to improve them.
See https://flomob.com/privacy.
