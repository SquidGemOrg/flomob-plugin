---
name: show-results
description: Show Flomob results as a visual board (screens, clips, flows, review scores, review themes) in an HTML page that opens in the browser. Used by the other Flomob commands after they get results; not a command of its own.
user-invocable: false
allowed-tools: Read, Write(.flomob/boards/**), Bash(mkdir -p .flomob/boards), Bash(open .flomob/boards/:*), Bash(xdg-open .flomob/boards/:*)
---

Show the results you just got from Flomob as a board, so the user sees screens instead of a wall of text.

1. Pick a short file name for this board from the request, e.g. `inspiration-shop-puzzle` or `review-shop-2026-12-11`.
2. Read `${CLAUDE_SKILL_DIR}/board.html`.
3. Run `mkdir -p .flomob/boards`, then write the page to `.flomob/boards/<name>.html`: the same file, with the line `<script id="board" type="application/json">{"title": "No results yet"}</script>` holding your board JSON instead of `{"title": "No results yet"}`. Change nothing else.
4. Open it: `open .flomob/boards/<name>.html` on macOS, `xdg-open .flomob/boards/<name>.html` on Linux. If neither works, give the user the path.
5. In the chat, keep your reply to three to five lines: the main takeaway, and that the board is open (with its path). Don't repeat the board's contents in the chat.

## Board JSON

Use only URLs and facts Flomob returned; never invent them. Keep every item's `credit` and `flomob_url`. Strings must not contain `</`.

```json
{
  "title": "Shop screens in puzzle games",
  "subtitle": "12 screens from 8 games · what they have in common",
  "expires_at": "<links_expire_at from the tool, if it gave one>",
  "review": null,
  "sections": [
    {
      "heading": "Stacked bundles with one highlighted deal",
      "note": "One or two sentences on the pattern.",
      "layout": "grid",
      "items": [
        {
          "image_url": "<image_url>", "video_url": "<video_url, for clips>",
          "orientation": "portrait or landscape",
          "game": "Candy Crush Saga", "caption": "Why it is worth a look",
          "flomob_url": "<flomob_url>", "credit": "<credit>"
        }
      ]
    }
  ]
}
```

Sections can also hold, instead of or next to `items`:

- `"stats": [{"label": "Rating", "value": "4.7"}]` for store facts and review numbers,
- `"bars": [{"label": "Pay to progress", "value": 27, "note": "one-line summary"}]` for review themes and counts,
- `"quotes": [{"text": "short quote", "who": "2★ · Dec 9"}]` for review quotes,
- `"layout": "wide"` with items that have a `title`, `caption` and `url` but no image, for updates and events.

A design review adds `"review"`:

```json
{
  "screen_image": "../../<path of the reviewed image, relative to .flomob/boards/>",
  "score": 72, "band": "Ship after fixes", "verdict": "One-line verdict",
  "since_last": "+6 since Dec 4; 2 fixed, 1 new (only when there is a last review)",
  "dimensions": [{"code": "H", "name": "Hierarchy", "score": 3}],
  "fixes": [{"rule": "L6", "severity": "Major", "where": "bottom banner", "fix": "The concrete change"}]
}
```

with the examples to compare with as a section of items. If the design was only pasted into the chat and has no file, leave `screen_image` out.

Group items into sections by pattern rather than one long list, three sections at most, and put the best examples first.
