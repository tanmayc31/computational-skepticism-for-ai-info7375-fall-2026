# GATE BOOKEND — recorded FAILURE, accepted under the author's rule 5

`runtime/scripts/bookend_check.py` output, run 2026-11-24 against this reel:

```
[bookend] BLOCKED — 2 failure(s) in show-tell-veracite-plan:
  ✗ OUTRO handle is empty — must be 'Veracite'
  ✗ OUTRO title is missing or is the sentinel placeholder — set title='Veracite' in the outro beat props
```

## Why it fails, and why it is not being fixed

The gate expects the outro to be a `ClaudeTitleOutro` Remotion composition and reads its
`handle` and `title` props. `ClaudeTitleOutro.tsx` **hard-codes** the handle `@NikBearBrown`
(locked by `OUTRO-LOCK.md`; no prop or flag suppresses it). The author's rule 1 forbids any Nik Bear
Brown name, persona, handle or credit line, and says the outro shows only "Veracite" and
"Tanmay Chandan". So BOUT is a drawn Manim title card (`BOUT_Title`) with no such props, and the
gate reports both as missing.

Rule 5: *"If a toolkit gate or bookend check fails because of rule 1, do not undo my rule.
Record it and continue."* Recorded here and in `Project Film v2/build-log.md`.

## Checked by hand instead

| assertion | status |
|---|---|
| an outro beat exists, last in the sheet | ✅ `BOUT`, beat 24 of 24 |
| the outro restates the film's title | ✅ "Veracite" is the large type on the card |
| no tagline / subline | ✅ title, a rule, the author's name, and nothing else |
| voiced outro, with a silent tail | ✅ "Veracite, by Tanmay." (Kokoro `am_onyx`, 2.15 s) + 1.0 s tail = 3.15 s; author change 2026-11-24 |
| handle matches channel | ⛔ **intentionally absent**: this film has no channel handle |

## Other bookends

`BIDEA` = `BrutalistHesitantWriter`; `BHTF` = `ClaudeComposerAsk` with "YOUR TURN" in its topic;
the terms card (`ClaudeDefinitions`) is B10, at the start of Methods, per the author's script.
Cold-open composer and verdict card are dropped under the skill's `bookend_exempt`.
