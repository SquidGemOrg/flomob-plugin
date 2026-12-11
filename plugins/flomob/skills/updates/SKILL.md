---
name: updates
description: What mobile games changed and when, from the App Store games Flomob follows: releases, in-app events, listing and icon changes, chart moves and developer posts. Use for live ops, events and release rhythm questions about one game or across games.
argument-hint: "<game, or a topic like 'halloween events in puzzle games'>"
allowed-tools: mcp__plugin_flomob_flomob__get_taxonomy, mcp__plugin_flomob_flomob__get_game_updates, mcp__plugin_flomob_flomob__search_updates, Read
---

Find game updates in Flomob for: $ARGUMENTS

- If it names one game, call Flomob's get_game_updates for it. Summarize the release rhythm (how often, which weekday), the events and what they are themed on, how they play and what they sell, and anything that changed on the store listing.
- If it's a topic across games (an occasion, a mechanic like a battle pass, or words like "black friday"), call search_updates with the matching filters. Genre names come from get_taxonomy (sections ["genres"], descriptions false); if GAME.md exists, default to its genre. Group what you find into patterns and name the games that did it best.
- If nothing was given, use GAME.md's "Feels like" games and show what they changed recently; without GAME.md, ask which game to follow.

Link to the updates the user would want to read more about. Show the updates as wide text cards grouped into sections by pattern or by game, each with the date in its caption and its link. Then show the results with the flomob:show-results skill (it writes a visual board and opens it). In the chat, keep to three to five lines: the takeaway and where the board is. End with one or two ideas the user could use for their own game.
