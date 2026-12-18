# COMMANDS.md — every command run to build show-tell-veracite-plan

```bash
TOOLKIT="$HOME/Desktop/ST-Computational-Skepticism/Final Project Film/brutalist.art"
REEL="$HOME/Desktop/ST-Computational-Skepticism/Final Project Film/youtube/show-tell-veracite-plan"
PITCH="$HOME/Desktop/ST-Computational-Skepticism/Final Project Film/youtube/show-tell-veracite-pitch"   # read only
```

Nothing was committed, pushed, checked out or reset. `art post` was never run. The pitch reel
was only read. The local one-line `ClaudeDefinitions.tsx` font patch from the pitch film was left
as it was. Every build-log line was stamped with `date` by `_build/log.sh`.

## 1. Scaffold (copy and adapt from the pitch reel)

```bash
mkdir -p "$REEL"/{manim,mp3,media,_superseded}
cp "$PITCH/scenes.py" "$PITCH/make_sheet.py" "$REEL/"
# make_sheet.py rewritten for the 24-beat SCRIPT-v2.md; scenes.py = pitch lines 1–506 (kit + cast)
# + new beat classes (_build/body.py), assembled with:
head -506 "$PITCH/scenes.py" > "$REEL/scenes.py" && cat "$REEL/_build/body.py" >> "$REEL/scenes.py"
```

## 2. Beat sheet + verbatim check

```bash
cd "$REEL" && python3 make_sheet.py         # 24 beats
# verbatim check: every "**Narration:**" line in SCRIPT-v2.md == narration_text, in order (24/24 match)
```

## 3. Audio (Kokoro am_onyx, local, $0.00)

```bash
cd "$TOOLKIT"
python3 runtime/scripts/generate_audio_kokoro.py "$REEL"                    # all beats
python3 runtime/scripts/generate_audio_kokoro.py --phonemize "ALCE, a benchmark from Princeton"   # etc.
# author-approved phoneme lexicon in metadata.pronounce: ALCE -> ˈɛlk, RAGChecker -> ɹˈæɡ tʃˈɛkɚ
python3 runtime/scripts/generate_audio_kokoro.py "$REEL" --only B07 B08
python3 runtime/scripts/generate_audio_kokoro.py "$REEL" --only BOUT        # spoken outro (author change)
cd "$REEL" && python3 lock_audio.py [BIDs]   # BIDEA 0.8 s lead, BOUT 1.0 s tail, ffprobe -> actual_duration_s
# whisper check (faster_whisper small.en, then medium.en for BOUT) of every beat
```

## 4. Stills first (low-res contact sheet)

```bash
cd "$REEL" && sh _build/stills.sh            # manim -ql -s per class -> _qc/stills + _qc/stills_contact.png
```

## 5. Pre-flight gates

```bash
# Gate A from an isolated folder holding ONLY scenes.py
mkdir -p "$REEL/_qc/gateA" && cp "$REEL/scenes.py" "$REEL/_qc/gateA/"
cd "$REEL/_qc/gateA" && PYTHONPATH="$TOOLKIT/runtime/manim" python3 "$TOOLKIT/runtime/qc/static_scene_check.py" scenes.py --class <Class> --quiet
# Gate B layout audit
cd "$REEL" && python3 "$TOOLKIT/runtime/qc/manim_layout_audit.py" scenes.py --class <Class> --curve-strict
python3 "$TOOLKIT/runtime/qc/factcheck_check.py" "$REEL"
python3 "$TOOLKIT/runtime/scripts/bookend_check.py" "$REEL"     # expected BLOCKED on outro (rule 1) — GATE-BOOKEND.md
```

## 6. 1080p review

```bash
cd "$REEL" && sh _build/r1080.sh <Class>     # manim -qh --fps 24 -r 1920,1080 -> manim/<BID>.mp4 (21 scenes, xargs -P 6)
cd "$TOOLKIT" && python3 runtime/scripts/remotion_scenes.py "$REEL"            # BIDEA, B10, BHTF (Remotion renders 4K)
cd "$TOOLKIT" && ./art run "$REEL" --height 1080                               # compile + Gate V -> <slug>-slate.mp4
# re-renders after fixes: old clip + media dir moved to _superseded/, then r1080.sh <Class> again
ffprobe -v error -show_entries format=duration -of csv=p=0 manim/<BID>.mp4   # clip <= audio, every beat
```

## 7. 4K master

```bash
cd "$REEL" && sh _build/r4k.sh <Class>       # manim -qk --fps 24 -r 3840,2160 (run.sh's flags), xargs -P 4
cd "$TOOLKIT" && ./art final "$REEL" --height 2160 --out "$REEL/exports/landscape"   # GATE T + clean master
```

## 8. Deliver

```bash
mkdir -p "$HOME/Desktop/ST-Computational-Skepticism/Project Film v2/film"
cp <master>.mp4 beat_sheet.json TYPECHECK.md _qc/REPORT.md GATE-BOOKEND.md layout_audit.md \
   SOURCES.md FACTCHECK.md SHOTLIST.md PROMPTS.md COMMANDS.md  "…/Project Film v2/film/"
```

## Result

- Master: `exports/landscape/show-tell-veracite-plan.mp4`, 3840×2160, h264 + aac, 24 fps, 311.54 s (5:11.5), 1.0 s silent tail
- sha256 `d411b358f3001d840c7eddda0f2888d4a3905ae026afb1c9dd6593d86f912628` (matches `show-tell-veracite-plan.verified.json`, status `ready`)
- Gates: A clean (21/21) · B clean (21/21) · F/factcheck clean · V clean (48 frames, 0/0) · T PASS (24 beats, 0 FAIL) ·
  bookend BLOCKED on outro handle/title only (rule 1, accepted under rule 5, see GATE-BOOKEND.md)

## Never run

`./art post`, `git commit/push/checkout/reset`, `./art remotion-upgrade` (Remotion 4.0.535 is behind
4.0.547; the warning is advisory and was not acted on).
