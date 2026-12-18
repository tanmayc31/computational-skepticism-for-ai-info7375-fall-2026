# Veracite — Project Film

**Author:** Tanmay Chandan
**Course:** INFO 7375 · Assignment: *What your project film needs to show*
**Project:** Veracite, a claim-level citation checker for RAG answers (design stage; no code yet)
**Made with:** Brutalist toolkit (`show-tell` skill, commit `a99b5323`), free local pipeline only: Kokoro TTS, Manim, Remotion. $0.00, no paid generation, nothing published.

## The four parts, in order

| Part | Beats | What it covers |
|---|---|---|
| 1. Executive summary | B1–B5 | What Veracite is and why anybody should care (Tow Center study, Mata v. Avianca, my RideReady failure, tester survey n=7) |
| 2. Introduction | B6–B9 | RAGAS, ALCE, RAGChecker: what each does, what it found, what it doesn't do; why Veracite still matters |
| 3. Methods | B10–B17 | Terms, scope, data source, step-by-step build, the never-pass-by-default rule, resources |
| 4. Evaluation | B18–B22 | Five rerunnable tests, the 40-claim held-out set and its pass line, RAGAS baseline, what would mean it failed, known limits |
| Close | B23–B24 | "Your turn" and title card |

The appendix with proof and detail is in `PROJECT-BRIEF-v2.md` (A1–A4).

## What's in this folder

| File | What it is |
|---|---|
| `film/` | The film (.mp4), `beat_sheet.json`, gate reports and the toolkit's paperwork (SOURCES, FACTCHECK, SHOTLIST, PROMPTS) |
| `PROJECT-BRIEF-v2.md` | The four parts in text, plus the appendix (evidence, components, sources) |
| `SCRIPT-v2.md` | The narration and visual plan, one entry per beat |
| `FRICTIONAL.md` | My dated log of decisions and problems |
| `build-log.md` | Claude Code's build log, timestamped from `date` |

## Gate results (final 4K master)

**Master:** `film/show-tell-veracite-plan.mp4` · 3840×2160, 24 fps, h264/aac, 5:11 · checksum matches the toolkit's verification stamp.

| Gate | Result |
|---|---|
| Gate A (scene pre-flight) | Pass, 21 of 21 scenes |
| Gate B (layout) | Pass, 21 of 21 scenes |
| Fact check | Pass, 37 rows, all 24 beats covered |
| Gate V (visual) | Pass, 48 frames, 0 blocker, 0 major |
| Gate T (type) | Pass, 24 beats, 0 fails |
| Bookend | Fails by design (see below) |

**Bookend:** the toolkit's outro component hard-codes the instructor's handle. I narrate as myself with no instructor name, persona or credit line, so the outro is a drawn title card instead ("Veracite" / "Tanmay Chandan", spoken: "Veracite, by Tanmay"). Explained in `film/GATE-BOOKEND.md`.

Every narration line was machine-checked as word-for-word identical to `SCRIPT-v2.md` (24 of 24). The full command list is in `film/COMMANDS.md`.

---

## AI USE DISCLOSURE

**Tool(s) used:** Claude (claude.ai chat) for planning, research and drafting; Claude Code inside the Brutalist toolkit for building the film.

**Portions assisted:** comparing the assignment to my pitch film; researching prior work (Tow Center, Mata v. Avianca, RAGAS, ALCE, RAGChecker); drafting the brief, script, README and FRICTIONAL; building the scenes, voice, renders and toolkit paperwork.

**How used:** Claude drafted; I reviewed every claim against my own repo and design doc, accepted, rejected or changed each part, and approved the script line by line before anything was voiced. Claude Code built the film from my approved script, with narration machine-checked as verbatim.

**What I changed:**
- Removed "this semester" from the scope line. I didn't want the film to suggest only this much would ever get built.
- Cut RideReady commit hashes and my API credit balance from the film; the film tells the story and the appendix holds the proof.
- Kept the "Your turn" ending.
- Set the evaluation pass line: 40 hand-labeled claims, zero false "supported" on wrong-subject claims, at most two false "mismatch".

**What the AI could not do:** When Claude read my pre-fix commit and suggested the index might have held only Camry chunks, I pushed back: I know Ford is in my project. Checking both claims in git showed each was true at a different time. At the time of the bug, only three Camry chunks were indexed. Today's index has five vehicles, but its Ford is the Explorer, not the F-150. Claude had no way to know my project's history beyond what the files showed; I did. That correction changed the film's wording ("with no Ford pages indexed yet") and produced a new test, T2 (an F-150 question in an Explorer session), which checks the exact gap my fix leaves open.
