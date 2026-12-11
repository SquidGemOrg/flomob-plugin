---
name: player-reviews
description: What players say about a mobile game in its App Store reviews: the last 90 days in numbers, the themes of bad reviews and example quotes. Use to learn what players love or hate in a game or genre.
argument-hint: "<game> [bad|mixed|good]"
allowed-tools: mcp__plugin_flomob_flomob__get_reviews, Read
---

Summarize the App Store reviews of: $ARGUMENTS

1. Call Flomob's get_reviews for the game (with stars 'bad', 'mixed' or 'good' if the user asked for them). If no game was given, use GAME.md's "Feels like" games, or ask.
2. Report the last 90 days in numbers, then the themes of bad reviews, largest first, each with how many reviews it covers and one or two short quotes (call get_reviews with the theme id for more when a theme matters).
3. Say what players praise, too, if good reviews were asked for or clearly stand out.
4. End with what the user's game should learn from it: what to avoid, and what players reward.

Show the numbers as stats, the themes as bars with their counts, and the best quotes as quotes. Then show the results with the flomob:show-results skill (it writes a visual board and opens it). In the chat, keep to three to five lines: the takeaway and where the board is.

Reviewers' names are never kept; don't guess them.
