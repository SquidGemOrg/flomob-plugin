---
name: fix-brief
description: Turn the latest Flomob design review into a ready-to-paste prompt for the AI tool that made the design.
argument-hint: "[screen name]"
disable-model-invocation: true
allowed-tools: Read
---

Turn the latest Flomob review in this conversation, or the latest file in .flomob/reviews/$ARGUMENTS/ (the screen the user names, or the most recently reviewed one), into a fix brief for the AI tool that made the design.

Write it as one ready-to-paste prompt: the changes as direct instructions in priority order, each with its measurement ("make the close button at least 44 pt, top right, white on a dark circle"), then what to keep exactly as it is. Leave out rule ids, scores and the reasons; the tool needs instructions. If there is no review yet, say so and offer to run /flomob:design-review.
