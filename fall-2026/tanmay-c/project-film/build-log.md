# build-log — show-tell-veracite-plan

One line per step / problem / fix. Times from `date`.

- 2026-11-24 20:03:01 EST · reel created at youtube/show-tell-veracite-plan; copied scenes.py + make_sheet.py from show-tell-veracite-pitch (old reel read-only)
- 2026-11-24 20:07:28 EST · make_sheet.py written: 24 beats, 901 words, est 6.07 min; all 23 narrated lines verified verbatim against SCRIPT-v2.md by script; BOUT silent (script says narration: none)
- 2026-11-24 20:09:45 EST · Kokoro am_onyx audio generated: 23 beats, 317.5 s speech, 1m25s wall, $0.00; BOUT skipped as intentional silence
- 2026-11-24 20:13:24 EST · AUDIO LOCK via lock_audio.py: BIDEA padded 0.8 s lead by hand (runtime ignores lead_silence_s), BOUT 4.0 s silent mp3, durations written to sheet; total 312.3 s
- 2026-11-24 20:24:48 EST · scenes.py assembled: pitch kit+cast (lines 1-506) + 21 new/adapted classes; starting -ql stills
- 2026-11-24 20:29:02 EST · stills contact sheet #1 reviewed: dotted() ignored color (circles red, rectangles white) -> set stroke before dashing; fixed overlaps in B13, B17, B19, B22
- 2026-11-24 20:31:43 EST · stills contact sheet #2 clean (_qc/stills_contact.png); nudged B13 F-150 label; paused for author review + decisions
- 2026-11-24 20:35:51 EST · author approved: ALCE->/ɛlk/, RAGChecker->'rag checker' via metadata.pronounce (text unchanged); re-voiced B07+B08 only, whisper OK; relock 311.92 s; Princeton/Amazon kept citing A4 papers; outro stays silent
- 2026-11-24 20:37:02 EST · author notes: B19 both gates now DOTTED; B21 tally removed; layout warnings fixed (B12 '~7,500 chunks', B15 'veracite show' past safe edge)
- 2026-11-24 20:37:17 EST · 1080p Manim render started (21 scenes, -P 6)
- 2026-11-24 20:37:42 EST · bookend_check BLOCKED on OUTRO handle/title (Manim card instead of hard-coded @NikBearBrown ClaudeTitleOutro) — rule 1/5, recorded in GATE-BOOKEND.md, not undone; factcheck gate fixed (empty Source cells on rows 13/36/37)
- 2026-11-24 20:38:39 EST · 1080p Manim done in 64 s; B08 clip 17.04 > audio 14.17 (quill too slow) and B11 10.50 > 10.39 (last cue at narration end) -> sped quill, moved B11 cue; old clips to _superseded/r1080-1
- 2026-11-24 20:38:53 EST · Remotion render started (BIDEA, B10, BHTF) via remotion_scenes.py
- 2026-11-24 20:42:40 EST · Remotion done 3m35s (toolkit wrote only runtime/remotion/_bench/consumers.json, git-ignored cache; advisory: Remotion 4.0.535 behind 4.0.547, not upgraded). Starting art run --height 1080
- 2026-11-24 20:43:11 EST · review stills (_qc/review_stills.png): B1/B10/B23 OK; B4 midpoint missing the 0.547 climb (guard pushed it past 50%) -> cue moved to 'a Toyota Camry page'; B17 labels touching checkboxes -> wider left offset. Re-render after 1080 run finishes
- 2026-11-24 20:44:26 EST · art run 1080 compiled review cut (312.4 s) but GATE V FAILED 3 MAJOR low-contrast: B07@50 0.30, B08@50 0.21, B08@85 0.26 -> B07 dark plinth under kraft block; B08 blank pad GHOST->CARD
- 2026-11-24 20:45:52 EST · recompiled 1080 review cut after re-rendering B04/B07/B08/B17 only: GATE V clean (48 frames, 0 BLOCKER, 0 MAJOR); slate = show-tell-veracite-plan-slate.mp4 312.4 s
- 2026-11-24 20:46:47 EST · paused at 1080p review cut for author viewing (no 4K, no final yet)
- 2026-11-24 21:05:55 EST · author change: B24 outro now spoken 'Veracite, by Tanmay.'; SCRIPT-v2.md B24 updated; BOUT voiced alone (2.15 s) + 1.0 s tail = 3.15 s; whisper small.en heard 'Tanme', medium.en 'Tan May' (word ends 1.56 s, no clipping; phonemes /tˈænmeɪ/ same as BIDEA) -> accepted, text unchanged
- 2026-11-24 21:06:10 EST · paperwork updated for spoken outro (SHOTLIST, GATE-BOOKEND, FACTCHECK row 37, scenes.py docstring); recompiling 1080 review
- 2026-11-24 21:07:12 EST · 1080 review recompiled with spoken outro: 311.5 s, GATE V clean (0/0); factcheck clean; bookend still BLOCKED on handle/title only (recorded)
- 2026-11-24 21:16:09 EST · author approved 4K; 1080 clips moved to _superseded/manim-1080; 4K Manim render started (21 scenes, -P 4)
- 2026-11-24 21:19:35 EST · 4K Manim done in 3m12s: 21/21 at 3840x2160, all within audio; starting art final --height 2160 --out exports/landscape
- 2026-11-24 21:26:39 EST · art final 4K: GATE T PASS (24/0), master exports/landscape/show-tell-veracite-plan.mp4 3840x2160 311.54 s sha256 d411b358…2628, 1.0 s silent tail verified; deliverables copied to Project Film v2/film/ (+gates/)
- 2026-11-24 21:58:16 EST · paperwork only (film/): SOURCES + FACTCHECK rows 14/17 now cite brief part 2 affiliations; row 22 re-quoted to brief part 3 'First version' line; factcheck gate re-run on film/; no render
- 2026-11-24 22:14:13 EST · Gate A + B re-run on final scenes.py (sha256 1046a819a589e930…) for B04 B07 B08 B11 B12 B15 B17 B19 B21: all exit 0, A clean, B CLEAN 0/0; outputs saved to film/gates/ (replacing pre-fix 20:36 first-pass files) and reel _qc/
- 2026-11-24 22:15:13 EST · Gate A + B re-run for BOUT_Title on final scenes.py (sha256 1046a819a589e930…): A exit 0, B exit 0; saved over film/gates/gateA_BOUT_Title.txt + gateB_BOUT_Title.txt; no video
