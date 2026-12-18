# PROMPTS.md — show-tell-veracite-plan

**No generation prompts.** This reel uses no image, video, music or AI-video generation of
any kind: no Higgsfield beat, no Smithsonian fetch, no pantry still, and no paid API call
anywhere in the build. No API key was used.

Every frame is one of two things:

| Source | Beats | How it is made |
|---|---|---|
| Drawn Manim (Claude palette, the show-tell `iso_kit.py` pasted into `scenes.py`) | B02–B09, B11–B22, BOUT | `scenes.py` in this folder, rendered locally |
| Remotion house components | BIDEA (`BrutalistHesitantWriter`), B10 (`ClaudeDefinitions`), BHTF (`ClaudeComposerAsk`) | rendered locally via `runtime/scripts/remotion_scenes.py` |

Narration is Kokoro `am_onyx`, local and free, with no voice API.

## The one prompt that appears ON SCREEN

BHTF (`ClaudeComposerAsk`) shows a prompt for the **viewer** to use. It is content, not a
build instruction, and nothing in this pipeline sends it anywhere:

> Take one answer from any AI app that cites sources. For each fact in it, open the cited
> passage and check two things: does it say this, and is it about the same thing you asked?

The two check lines on screen: "Does the cited passage actually say this?" and "Is it about
the same thing you asked?"

## Open slots

None. There are no slates, no placeholders and no pantry requests.
