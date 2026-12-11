---
name: design-review
description: Review a mobile game UI design (a screenshot, mockup, Figma frame or a screen of the build) with Flomob's game UI rubric and real screens from well-rated games. Use when the user asks for feedback, a critique, a score or improvements on their game's UI.
argument-hint: "[screen or notes, e.g. 'shop: the ×2 button is our main ad']"
allowed-tools: mcp__plugin_flomob_flomob__get_taxonomy, mcp__plugin_flomob_flomob__review_design, Read, Write(.flomob/reviews/**)
---

Review the game UI design in this conversation with Flomob.

The user's notes: $ARGUMENTS

1. If you haven't already, read GAME.md, the latest saved review of this screen (.flomob/reviews/<screen>/) and .flomob/ignore.md, where they exist. If there is no GAME.md, carry on and suggest /flomob:game-setup at the end.
2. Classify the screen with the screen type names from Flomob's get_taxonomy tool (call it with sections ["screen_types"] if you don't have them).
3. Call Flomob's review_design tool with the screen types and what GAME.md says: genres, orientation, stage, audience_includes_children, and comparable_games from "Feels like".
4. The result carries the example screens' images, so look at them there. Don't download, open or link them yourself: the user sees them in the Flomob gallery. Only describe screens whose image came with the result.
5. Work quietly: no progress notes or partial findings in the chat. Follow the method review_design returns and write the full report in its report_format, then save the review where its memory section says. The user sees the examples in the Flomob gallery, so don't make a page of them. In the chat, give only the score, the band, the three fixes in one line each, and where the full report is saved.

Never send GAME.md, saved reviews, the ignore file or the design itself to Flomob: review_design only needs the names. If there is no design in the conversation yet, ask the user to share a screenshot, mockup or Figma frame first.
