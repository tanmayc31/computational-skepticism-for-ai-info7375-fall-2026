# FACTCHECK.md — show-tell-veracite-plan

Status: checked by Claude against PROJECT-BRIEF-v2.md (parts 1–4, A1, A4) on 2026-11-24. Rows 14 and
17 kept by the author (Tanmay Chandan) on 2026-11-24; both affiliations are now stated in the brief, part 2.
Row 22 re-quoted against the brief's updated part 3 wording.

Verdicts: **PASS** (the named source supports the claim as stated) · **CORRECTED** (the claim
was changed before shipping) · **EXEMPT** (not a factual claim: a plan, an intention, a
definition, or the author's own judgement, spoken in the future tense or first person).

Sources S1–S8 are defined in `SOURCES.md`. Narration is verbatim from SCRIPT-v2.md; no claim
was added, removed or reworded.

| # | Beat | Claim | Verdict | Source | Fix |
|---|---|---|---|---|---|
| 1 | BIDEA | "When an AI answer shows a citation, we tend to trust it." | EXEMPT | S8, brief part 1 ("AI answers with citations look trustworthy") | Author's framing. |
| 2 | BIDEA | "My project, Veracite, checks whether we should." | EXEMPT | S8 | Statement of purpose. Veracite does not exist yet; it is drawn dotted from B02 on, and every later line uses "will". |
| 3 | B02 | Veracite will check every claim against its cited source on three questions: citation real, right subject, backs up the claim | EXEMPT | S8, brief part 1 "What" | Plan, future tense. Matches the brief word for word in substance. |
| 4 | B03 | Columbia's Tow Center tested eight AI search tools on 1,600 queries | PASS | S1; brief part 1, part 2 table | — |
| 5 | B03 | They got the source wrong more than 60% of the time | PASS | S1; brief part 1 ("more than 60% of the time"), part 2 ("over 60% of 1,600 queries") | — |
| 6 | B03 | In 2023 a federal court sanctioned lawyers who filed fake case citations from ChatGPT | PASS | S2; brief part 1 (Mata v. Avianca, 2023) | — |
| 7 | B04 | A Ford F-150 question, with no Ford pages indexed yet, retrieved a Toyota Camry page | PASS | S6; brief part 1; A1 (pre-fix commit `42bb7b3`: 3 Camry chunks only) | — |
| 8 | B04 | It scored 0.547, above a 0.25 floor | PASS | S6; brief part 1 ("similarity of 0.547, above my 0.25 floor") | — |
| 9 | B04 | The app declined correctly, but by luck; nothing checked the page was the wrong car | PASS | S6; brief part 1 | — |
| 10 | B05 | Seven testers; "I trusted the citations" lowest of six questions, 3.71 / 5 | PASS | S7; brief part 1; A1 | On screen: "RideReady survey, n=7". |
| 11 | B06 | RAGAS splits an answer into statements and checks each against all retrieved text, pooled; one score per answer | PASS | S3; brief part 2 table | — |
| 12 | B06 | RAGAS can't say which citation is wrong, or whether a page is about the wrong subject | PASS | S3; brief part 2 "What it does not do" | — |
| 13 | B06 | RAGAS is "a popular evaluation tool" | EXEMPT | S3 (author's characterisation) | Judgement word, not a measured claim. |
| 14 | B07 | ALCE is "a benchmark from Princeton" | PASS | S4; brief part 2 table ("ALCE (Gao et al., Princeton, EMNLP 2023)") | Affiliation now stated in the brief (author update, 2026-11-24). Voiced "elk" (the authors' pronunciation; phonemes only). |
| 15 | B07 | On one dataset, even the best models lacked full citation support about half the time | PASS | S4; brief part 2 ("On ELI5 … about half the time") | — |
| 16 | B07 | ALCE is built to compare models on fixed datasets, not to check your own app | PASS | S4; brief part 2 | — |
| 17 | B08 | RAGChecker is "from Amazon" | PASS | S5; brief part 2 table ("RAGChecker (Ru et al., Amazon AWS AI with university co-authors, NeurIPS 2024)") | Affiliation now stated in the brief (author update, 2026-11-24). "From Amazon" names the lead affiliation; the brief notes university co-authors. Voiced "rag checker" (phonemes only). |
| 18 | B08 | RAGChecker is the closest work; claim-by-claim; separates retriever from generator errors | PASS | S5; brief part 2 table, "RAGChecker is the closest existing work" | — |
| 19 | B08 | It needs a correct reference answer for every question; no per-citation or subject check | PASS | S5; brief part 2 table | — |
| 20 | B09 | Veracite needs no reference answer, checks each citation, checks the subject using metadata the app already has | EXEMPT | S8; brief part 2 "Why Veracite still matters" | Design property, future system. |
| 21 | B10 | RAG / citation / claim / LLM judge definitions | EXEMPT | S8 | Working definitions. |
| 22 | B11 | First version runs on the laptop on saved RideReady answers; cloud version already designed, comes after | PASS | S8; brief part 3 ("First version: a local tool on my laptop that runs on answers RideReady has already saved. The cloud version is already designed and comes after.") | Plan; the cloud is drawn dotted, labelled "next". |
| 23 | B12 | Real owner's manuals from five vehicles, about 7,500 chunks | PASS | S6; brief part 3 step 2; A1 (7,491 chunks) | "about seventy-five hundred" rounds 7,491. |
| 24 | B12 | Logging will record question, retrieved pages, answer, without changing RideReady's behaviour | EXEMPT | S8; brief part 3 step 1 | Plan. |
| 25 | B13 | Cross-vehicle questions, e.g. F-150 with the Ford Explorer manual selected; re-run the Ford question on the old version | EXEMPT | S8; brief part 3 steps 2–3; A1 (Explorer is in the index) | Plan. |
| 26 | B14 | Constructed failures (citation to a missing page; claim cited to the wrong page), tuning only, labelled constructed | EXEMPT | S8; brief part 3 step 4 | Plan; on screen "constructed". |
| 27 | B15 | Build order: citation resolver, verdict rules, judge adapter, claim splitter, evidence checker, local database, `veracite show` | PASS | S8; brief part 3 step 5 | The order matches the brief. The narration stops before the brief's last item (accuracy harness), which B19 covers in substance. |
| 28 | B16 | Never pass by default: missing vehicle metadata → unknown; judge timeout → unverified; never supported | EXEMPT | S8; brief part 3 "Rule throughout" | Design rule. |
| 29 | B17 | OpenAI API credits with a spend cap; free local model for development; laptop, RideReady data, GitHub | PASS | S8; brief part 3 "Do I have what I need?" (Ollama `llama3.2` = the free local model) | — |
| 30 | B17 | Knows RAG pipelines in Python; will learn claim splitting, LLM judges, measuring a checker's own error | EXEMPT | S8; brief part 3 table | Self-assessment. |
| 31 | B18 | Five rerunnable tests T1–T5 and their required verdicts | EXEMPT | S8; brief part 4 "Pass tests" | Test plan. Each spoken verdict matches T1–T5 in the brief. |
| 32 | B19 | 40 hand-labelled held-out claims; pass = 0 false supported on wrong-subject, ≤ 2 false mismatch; errors as counts with n | EXEMPT | S8; brief part 3 step 6, part 4 | Evaluation plan. |
| 33 | B20 | RAGAS baseline on the same traces; if it catches everything, Veracite adds nothing; failure criteria | EXEMPT | S8; brief part 4 "Baseline", "What would tell me it failed" | Evaluation plan. |
| 34 | B21 | Limits: 40 claims, one labeller; one domain; RideReady and judge both use OpenAI models; subject check needs vehicle metadata | PASS | S8; brief part 4 "Limits I already know" | — |
| 35 | B22 | Summary of the above; "Today, the design exists. The code, the labeled set, and the results come next." | PASS | brief header ("Status today: design document only"); parts 1–4 | Restates rows 3, 11–19, 22, 32. |
| 36 | BHTF | Viewer prompt: check whether the passage says it and is about the same thing | EXEMPT | SCRIPT-v2.md B23 (author's prompt) | Instruction to the viewer, not a claim. |
| 37 | BOUT | Spoken "Veracite, by Tanmay."; on screen "Veracite", "Tanmay Chandan" | EXEMPT | SCRIPT-v2.md B24; brief header (author) | Title and author. |
