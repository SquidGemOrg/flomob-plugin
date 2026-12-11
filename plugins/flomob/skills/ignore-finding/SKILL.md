---
name: ignore-finding
description: Stop Flomob design reviews reporting a rule for a screen, with a reason, by adding it to .flomob/ignore.md.
argument-hint: "<rule id> [screen or *] <reason>"
disable-model-invocation: true
allowed-tools: mcp__plugin_flomob_flomob__review_design, Read, Edit(.flomob/ignore.md), Write(.flomob/ignore.md)
---

Add a finding to the Flomob ignore file, so reviews stop reporting it: $ARGUMENTS

Work out the rule id (e.g. S2), the screen's short name (or * for every screen) and the reason. Ask for the rule or the reason if either is missing.

Check the rule against Flomob's review_design rules (call it for the screen if the rule isn't in this conversation). If the rule is marked unignorable, it is a store-policy or player-protection rule: don't add it. Tell the user that in one or two sentences, with what the rule protects, and offer help fixing it instead.

Otherwise append the line "- <rule> <screen>: <reason>" to .flomob/ignore.md, creating the file and the .flomob folder if needed. Confirm in one line, and remind the user that the finding still exists for players.
