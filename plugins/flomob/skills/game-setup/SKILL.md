---
name: game-setup
description: Write GAME.md, the game context (genre, comparable games, players, monetization, art direction) that Flomob design reviews use.
disable-model-invocation: true
allowed-tools: mcp__plugin_flomob_flomob__get_taxonomy, Read, Write(GAME.md)
---

Set up GAME.md for Flomob design reviews of this game.

Look for the game's name, genre, orientation, art direction, monetization and audience in the project's README, store listing, config and assets first. Then ask at most five short questions for what you couldn't find: the genre and the games it feels like, who plays and when, how it makes money, the art direction, and whether children are in the audience.

Write GAME.md with these sections: the game's name as the title, a one-line pitch, Genre, Orientation, Stage (concept, in_progress or pre_launch), Feels like (up to three published games), Players (who they are, when and where they play; up to two short persona lines), Monetization (ads, IAP, subscription, none), Audience includes children (yes or no), Art direction (palette, type, shapes, mood) and Design rules (anything every screen must follow).

Use Flomob's get_taxonomy tool (sections ["genres"], descriptions false) for the genre names, so reviews can match them. Save GAME.md at the project root. Don't send its contents to Flomob: reviews only need the names it holds.
