# FRICTIONAL — Veracite project film

Tuesday, Nov 24, 2026. Times are only listed where a terminal or tool printed them; everything else is in order of events. Claude Code's step-by-step log with `date` timestamps is in `build-log.md`.

## Planning

- Compared the new assignment (four parts: summary, prior work, methods, evaluation) with my Oct 24 pitch film. The pitch had the "what" and "why" but almost no methods and only part of an evaluation plan.
- Read the TA's comment on my last assignment (Depth 4/5). Three lessons for this film: put the real detail in the main record, end every plan on something someone can inspect, and catch errors that change what my record claims.
- Confirmed with a file search (18:53) that no Veracite code exists yet, only the design doc. The film stays in future tense.
- Decided to keep the RideReady Camry case but shrink it to one beat, and use public cases (Tow Center study, Mata v. Avianca) for why anybody should care.

## Checking my own claims

- Found that my design doc describes an AWS system, while the pitch film said "local first." The film now promises only the local version and says the cloud version is designed and comes after.
- Git showed that at the fix commit, the index held only three Camry chunks. Claude suggested this meant no Ford pages existed at the time; I pushed back that Ford is in my project. Both were true at different times: today's index has five vehicles, but its Ford is the Explorer, not the F-150. The film now says "with no Ford pages indexed yet," and this gave me test T2.
- Prior-work research turned up RAGChecker, which already does claim-level checks and separates retriever from generator errors. My pitch film's "neither tells you which citation is wrong" overstated Veracite. The new film names RAGChecker as the closest work and states the real difference.
- Noticed RideReady and the judge would both use OpenAI models, so they could share a blind spot. Added it to the known limits.

## My decisions

- Pass line for evaluation: 40 hand-labeled held-out claims; zero false "supported" on wrong-subject claims; at most two false "mismatch".
- Removed "this semester" from the scope line. I didn't want it to read as if only this much would ever be built.
- Cut commit hashes and my API credit balance from the film; the film is the story, the appendix is the proof.
- Kept the "Your turn" ending.
- Pronunciation: ALCE said as "elk," as its authors' README gives it; RAGChecker said as "rag checker."
- Princeton and Amazon affiliations for ALCE and RAGChecker were not in my brief. Claude Code flagged it; I kept them, cited the papers, and added them to the brief.

## Build problems and fixes

- Brief and script didn't download the first time; found nothing with mdfind (19:55), downloaded again.
- Switched Claude Code to auto mode only after giving it a written guard (no git writes, no art post, nothing written outside the new reel and my project folder).
- Contact-sheet review: B19 gates were solid (should be dotted, since Veracite isn't built), a stray tally mark in B21, and labels touching objects in B19 and B22. Claude Code also found that its dotted-line helper ignored colors. All fixed before the 1080p render.
- 1080p scene renders finished around 8:38 PM; B08 and B11 ran longer than their audio and were trimmed.

## My review of the 1080p cut

- Watched the full 1080p review cut. Everything looked right except the ending: the outro was a silent title card. I changed it to a spoken line, "Veracite, by Tanmay," as a bookend to the opening "Hello, I'm Tanmay," using my first name only. The script was updated to match, and the verbatim check passed on all 24 beats.
- Noticed my name is spoken but not shown on screen at the start. Left it as is: the show-tell style lets the voice carry the words, and my full name is on the outro card.
- Kept the 5:12 runtime instead of slowing the voice to reach 6 minutes. The assignment asks for clarity, not a length.
