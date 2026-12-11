---
name: teardown
description: A one-page teardown of a mobile game from Flomob: store facts, genre and art style, highlight screens, the flows Flomob has, its recent updates and what players complain about.
argument-hint: "<game>"
allowed-tools: mcp__plugin_flomob_flomob__get_game, mcp__plugin_flomob_flomob__get_game_updates, mcp__plugin_flomob_flomob__get_reviews, Read
---

Write a short teardown of the game: $ARGUMENTS

1. Call Flomob's get_game for it. If it's captured_by_flomob false, Flomob has its store facts, updates and reviews but no screens or flows yet: say so and carry on with those.
2. Call get_game_updates (first page) and get_reviews (first page) for it.
3. Write: what the game is (genres, art style, rating and chart ranks, price range), what stands out in its highlight screens, which flows Flomob has for it (suggest /flomob:flows to dig in), its live ops rhythm from the updates, and the top complaints from bad reviews.

Show it as a board: store facts as stats, the highlight screens as items, recent updates as wide text cards, complaint themes as bars. Then show the results with the flomob:show-results skill (it writes a visual board and opens it). In the chat, keep to three to five lines: the takeaway and where the board is. End with three things a developer of a similar game (GAME.md, if there is one) should take from it. Ask which game if none was given.
