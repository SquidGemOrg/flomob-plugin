---
name: quick-check
description: The three changes with the most impact on a mobile game UI design, without a score or full report. Use for a fast gut check of a screen.
argument-hint: "[notes about the screen]"
allowed-tools: mcp__plugin_flomob_flomob__get_taxonomy, mcp__plugin_flomob_flomob__review_design, Read
---

Do a quick Flomob check of the game UI design in this conversation.

The user's notes: $ARGUMENTS

Read GAME.md if there is one. Classify the screen with the screen type names from Flomob's get_taxonomy tool (sections ["screen_types"]), call Flomob's review_design tool with include_examples false, and follow its method through the findings. Then answer with only the three changes with the most impact: for each, the rule id, the severity, where on the screen, and the concrete fix with measurements. No score, no full report, and don't save it. Offer the full review (/flomob:design-review) at the end.

If there is no design in the conversation yet, ask the user to share one first.
