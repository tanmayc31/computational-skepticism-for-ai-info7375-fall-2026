# SCRIPT v2 — Veracite project film

Narrated by Tanmay in the first person. Same show-tell style as the pitch film: one drawn object per beat on the cream stage, voice carries the explanation. No instructor name, persona, or handle.
Numbers are written the way they should be spoken.
**Reuse** = scene from the pitch film, adapted. **New** = new scene.
Target runtime: about 6 minutes (~900 words).

---

## PART 1 — Executive summary (first minute: what and why)

**B1 · Cold open** (Reuse: hesitant writer)
- **Narration:** Hello, I'm Tanmay. When an AI answer shows a citation, we tend to trust it. My project, Veracite, checks whether we should.
- **Visual:** the writer types "Is my AI app accurate?" and corrects it to "Is each citation real?"

**B2 · What it is** (Reuse: answer splits into claim slips)
- **Narration:** Veracite will check every claim in an AI answer against the source it cites. For each claim, it asks three questions. Is the citation real? Is the source about the right subject? And does it actually back up the claim?
- **Visual:** an answer page splits into three claim slips; each rides through a dotted gate (not built yet) to its own page; three checks light one after another.

**B3 · Why anybody should care** (New)
- **Narration:** This matters because citations fail often. Columbia's Tow Center tested eight AI search tools on sixteen hundred queries. They got the source wrong more than sixty percent of the time. And in twenty twenty-three, a federal court sanctioned lawyers who filed fake case citations from ChatGPT.
- **Visual:** eight small search boxes in a row feed a bar that fills past a "60%" line, with the label "Tow Center, 1,600 queries"; then a court stamp lands reading "sanctioned".

**B4 · Why I care** (Reuse: Ford slip, Camry page, score counter, empty gate)
- **Narration:** It happened in my own app, RideReady. A Ford F-150 question, with no Ford pages indexed yet, still retrieved a Toyota Camry page, scoring zero point five four seven, above my zero point two five floor. The app declined correctly, but by luck. Nothing checked that the page was the wrong car.
- **Visual:** a "Ford question" slip drops in; a "Camry page" slides up; the counter climbs past the 0.25 line to 0.547; the page rides through an empty gate; a question mark lands over the gate.

**B5 · Users noticed** (Reuse: survey bars)
- **Narration:** When seven people tested RideReady, "I trusted the citations" scored lowest of six questions: three point seven one out of five.
- **Visual:** six grey bars grow; "trust in citations" stays shortest; the counter reads 3.71 with the label "RideReady survey, n=7".

---

## PART 2 — Introduction: what others have done

**B6 · RAGAS** (Reuse: pooled pile into one dial)
- **Narration:** Others have worked on this. RAGAS, a popular evaluation tool, splits an answer into statements and checks each one against all the retrieved text, pooled together. It gives one score per answer. But it can't say which citation is wrong, or whether a page is about the wrong subject.
- **Visual:** every page collapses into one pooled pile feeding a single dial.

**B7 · ALCE** (Reuse: fixed-dataset block)
- **Narration:** ALCE, a benchmark from Princeton, measured citation quality and found that, on one dataset, even the best models lacked full citation support about half the time. But it's built to compare models on fixed datasets, not to check your own app.
- **Visual:** a sealed block labeled "fixed dataset" with a half-filled gauge beside it.

**B8 · RAGChecker** (New)
- **Narration:** The closest work is RAGChecker, from Amazon. It checks answers claim by claim, and it can tell retriever errors from generator errors. But it needs a correct reference answer written for every question, and it doesn't check each citation or the subject.
- **Visual:** a claim slip next to a "reference answer" card that must be written first; the card's outline is drawn in by hand, slowly.

**B9 · Why Veracite still matters** (Reuse: per-slip arrows)
- **Narration:** Veracite needs no reference answer. It checks each citation on its own, and it checks the subject, which car, using metadata the app already has.
- **Visual:** each claim slip gets its own arrow to its own exact page, drawn dotted; a small car tag lights on each page.

---

## PART 3 — Methods: how I will build it

**B10 · Terms** (Reuse: terms card)
- **Narration:** Four terms before the plan. RAG: an app that answers from retrieved documents. Citation: the passage an answer points to. Claim: one fact inside an answer. LLM judge: a model that grades another model's output.
- **Visual:** terms card, four lines.

**B11 · Scope** (Reuse: local box and cloud, adapted)
- **Narration:** The first version of Veracite will run on my laptop, checking answers RideReady has already saved. A cloud version that checks a live app is already designed, and comes after.
- **Visual:** a solid box marked "local" holds the traces; a cloud beside it is drawn dotted and labeled "next" (not crossed out).

**B12 · Data** (New)
- **Narration:** My data comes from RideReady: real owner's manuals from five vehicles, about seventy-five hundred chunks. First, I'll add logging that records each question, the pages it retrieved, and the answer, without changing how RideReady behaves.
- **Visual:** five manual stacks feed into a small recorder; trace cards come out the other side.

**B13 · Questions and the original failure** (New)
- **Narration:** I'll ask normal questions, and cross-vehicle ones, like an F-150 question while the Ford Explorer manual is selected. I'll also re-run the original Ford question on the old version of RideReady, to reproduce the failure.
- **Visual:** an "F-150" slip drops onto an "Explorer" stack; a dotted outline marks it "to test". Then a rewind arrow and the old Camry page reappears.

**B14 · Failures made on purpose** (New)
- **Narration:** I'll also build a few failures on purpose: a citation to a page that isn't there, and a claim cited to the wrong page. These are only for tuning, and are labeled as constructed.
- **Visual:** two slips with a "constructed" label: one arrow points to an empty spot, the other points to the wrong page.

**B15 · Build order** (New)
- **Narration:** Then I'll build it piece by piece, each with tests: a citation resolver, verdict rules, a judge adapter, a claim splitter, an evidence checker, a local database, and one command, veracite show.
- **Visual:** dotted blocks line up left to right, each with a small test light (unlit, because not built yet).

**B16 · One rule** (Reuse: "unknown" stamp)
- **Narration:** One rule holds throughout. Veracite will never pass a claim by default. Missing vehicle metadata becomes "unknown". A judge timeout becomes "unverified". Never "supported".
- **Visual:** a slip with a missing tag reaches the gate; a stamp lands reading "unknown", not a check mark.

**B17 · Do I have what I need?** (Reuse: have / new stacks)
- **Narration:** Do I have what I need? OpenAI API credits for the judge, with a spend cap so the budget can't run out silently. A free local model for development. My laptop, the RideReady data, and GitHub. What I already know: RAG pipelines in Python. What I'll learn: claim splitting, LLM judges, and measuring a checker's own error.
- **Visual:** a short checklist ticks in; then the "have" stack stands solid and the "new" stack is an outline that fills with one layer.

---

## PART 4 — Evaluation: how I will know it worked

**B18 · Five tests** (New)
- **Narration:** How will I know it worked? First, five tests anyone can rerun. The Camry case must return "subject mismatch", and without vehicle metadata, "unknown", never "match". An F-150 question in an Explorer session must return "mismatch". A fake citation must return "invalid". A wrong-page citation must name the right page. And a judge timeout must return "unverified".
- **Visual:** five test lights in a row, drawn dotted, labeled T1 to T5.

**B19 · Accuracy** (Reuse: second gate inspects the first, tally board)
- **Narration:** Then accuracy. I'll hand-label forty real claims that never touch tuning. Veracite passes if it never says "supported" on a wrong-subject claim, and gives at most two false "mismatch" alarms. Every error is reported as a count, with the sample size.
- **Visual:** a smaller gate turns to inspect the first gate; a tally board shows "40 claims", "false supported: must be 0", "false mismatch: at most 2".

**B20 · Baseline and failure** (New)
- **Narration:** I'll also run RAGAS on the same traces. If RAGAS catches everything Veracite catches, Veracite adds nothing, and I'll say so. Any false "supported" on a wrong car, or more than two false alarms, also means it failed.
- **Visual:** two dials side by side, "RAGAS" and "Veracite", drawn dotted, with a balance scale between them.

**B21 · Known limits** (Reuse: judge stamp and warning flag)
- **Narration:** Known limits. Forty claims is a small set, and I'm the only labeler. It's one domain, car manuals. RideReady and the judge both use OpenAI models, so they could share the same blind spot. And the subject check only works when pages carry vehicle metadata.
- **Visual:** a judge stamp lands "supported" on a slip whose own mark shows it is wrong; a warning flag rises.

**B22 · Summary** (Reuse: solid vs dotted objects)
- **Narration:** To sum up. Veracite will check whether each citation is real, on the right subject, and backs up its claim. Others score whole answers or need reference answers. I'll build it locally on real RideReady data, and it passes only if it never calls a wrong car "supported". Today, the design exists. The code, the labeled set, and the results come next.
- **Visual:** left, solid: design document, RideReady app, the recorded failure. Right, dotted outlines drawing in: code, labeled set, results.

**B23 · Your turn** (Reuse)
- **Narration:** Your turn. Take one answer from any AI app that cites sources. For each fact in it, open the cited passage and check two things: does it say this, and is it about the same thing you asked?
- **Visual:** the Claude.ai-style composer with the two checks as on-screen lines: "Does the cited passage actually say this?" and "Is it about the same thing you asked?"

**B24 · Title outro** (Reuse)
- **Narration:** Veracite, by Tanmay.
- **Visual:** "Veracite" in ink, a rule draws under it, then "Tanmay Chandan". No channel handle, no mascot.

---

**Dropped from the pitch film:** the hiring-manager beat and "what it proves about me" (not part of the four required parts).
