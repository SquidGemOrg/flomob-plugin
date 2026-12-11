---
name: flows
description: Show how real mobile games handle a user flow step by step, e.g. onboarding, a daily login reward, a first purchase or a battle pass, from Flomob's library.
argument-hint: "<flow, e.g. 'daily login reward' or 'onboarding in Royal Match'>"
allowed-tools: mcp__plugin_flomob_flomob__get_taxonomy, mcp__plugin_flomob_flomob__search_flows, mcp__plugin_flomob_flomob__get_flow, Read
---

Show real game flows from Flomob for: $ARGUMENTS

1. Call Flomob's get_taxonomy tool with sections ["flow_categories"] and pick the flow category or sub-category that fits (e.g. "Live Ops" or "Streaks"). If the user named a game, pass it too.
2. Call search_flows with that category, then get_flow for the one or two flows most worth studying.
3. Compare them: the number of steps, where each asks the player to act or pay, what each rewards, and how it gets the player back to play. End with what you'd copy for the user's game (from GAME.md if there is one) and what to avoid.

The user sees each flow's steps in the Flomob gallery under the tool call, so don't list the steps or make a page of them. In the chat, keep to three to five lines: the takeaway, by game.
