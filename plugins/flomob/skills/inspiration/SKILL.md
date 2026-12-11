---
name: inspiration
description: Find real mobile game screens and gameplay clips for a UI topic from Flomob's library, e.g. tooltips, shop layouts, level complete screens or a glossy pink button. Use when the user wants references, examples or inspiration for game UI.
argument-hint: "<what you want to see, e.g. 'shop screens in puzzle games'>"
allowed-tools: mcp__plugin_flomob_flomob__get_taxonomy, mcp__plugin_flomob_flomob__search_media, mcp__plugin_flomob_flomob__visual_search, mcp__plugin_flomob_flomob__search_flows, mcp__plugin_flomob_flomob__get_flow, Read
---

Find inspiration in Flomob for: $ARGUMENTS

1. Call Flomob's get_taxonomy tool with sections ["screen_types", "ui_elements", "genres", "art_styles"] and descriptions false, and map the request onto exact names: screen types, UI elements, genres and art styles. If GAME.md exists, use its genre, orientation and art direction as defaults unless the user asks otherwise.
2. Call search_media with those names. Filters are AND-matched, so start broad (one or two filters) and narrow if there are too many results. When the request is about what is visible rather than a taxonomy name ("a treasure chest in a green forest"), use visual_search instead.
3. If the request is about a sequence of screens (onboarding, a daily reward, a purchase), use search_flows, and get_flow for the one the user likes.

The user sees the screens and clips in the Flomob gallery under each search, with the game's icon and name. So don't list them or make a page of them: in the chat, keep to three to five lines on the patterns you see, naming two or three standout games. End with what to search next.

If no topic was given, ask what screen or element they're designing.
