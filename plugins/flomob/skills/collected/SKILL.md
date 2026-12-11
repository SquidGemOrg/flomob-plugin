---
name: collected
description: Show what the user collected on Flomob (screens, videos, flows) and their collections, or open one collection. Use when the user asks for their collected screens, saved items, or a collection by name.
argument-hint: "[collection name | screens | videos | flows]"
allowed-tools: mcp__plugin_flomob_flomob__get_collected, mcp__plugin_flomob_flomob__get_collections, mcp__plugin_flomob_flomob__get_collection, mcp__plugin_flomob_flomob__get_flow, Read
---

Show the user's Flomob library for: $ARGUMENTS

1. If the arguments are empty, call Flomob's get_collections and get_collected (no kind).
2. If the arguments are "screens", "videos" or "flows", call get_collected with that kind.
3. Otherwise treat them as a collection name or id and call get_collection. If it finds none, or the name matches more than one, call get_collections and list the names so the user can pick.
4. If the result says `has_more`, mention that the next page is there and fetch it only when the user asks.

The user sees the screens, videos and flows in the Flomob gallery under each tool call, with each game's icon and name. So don't list them or make a page of them. In the chat, keep to two or three lines: what is there (for collections, their names and counts) and a link to the collection on Flomob.
