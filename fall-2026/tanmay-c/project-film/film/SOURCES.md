# SOURCES.md — show-tell-veracite-plan

Every factual claim in this film traces to the author's brief,
`Project Film v2/PROJECT-BRIEF-v2.md`, and only to its **parts 1–4**, **appendix A1**
(RideReady evidence) and **appendix A4** (sources). No web research was done for this
reel and no media was generated or fetched. The film's script is
`Project Film v2/SCRIPT-v2.md`; narration is used verbatim.

| # | Source | Kind | Where in the brief | Used by |
|---|---|---|---|---|
| S1 | Jaźwińska, K. & Chandrasekar, A. "AI Search Has a Citation Problem." *Columbia Journalism Review*, Tow Center, March 2025 — 8 AI search tools, 1,600 queries, wrong source in over 60% | Secondary — published study | Part 1 (why anybody should care); Part 2 table; A4 | B03 |
| S2 | *Mata v. Avianca, Inc.*, 678 F. Supp. 3d 443 (S.D.N.Y. 2023) — federal court sanctioned lawyers who filed fake case citations produced by ChatGPT | Primary — court decision | Part 1; A4 | B03 |
| S3 | Es, S. et al. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217, 2023 — splits an answer into statements, checks each against all retrieved text pooled together, one score per answer | Secondary — paper | Part 2 table; A4 | B06, B20 |
| S4 | Gao, T., Yen, H., Yu, J., Chen, D. "Enabling Large Language Models to Generate Text with Citations." EMNLP 2023, arXiv:2305.14627 (ALCE) — on ELI5 the best models lacked full citation support about half the time; fixed research datasets | Secondary — paper | Part 2 table; A4 | B07 |
| S5 | Ru, D. et al. "RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation." NeurIPS 2024, arXiv:2408.08067 — claim-level, separates retriever from generator errors, needs a reference answer per question, no per-citation or subject check | Secondary — paper | Part 2 table; A4 | B08 |
| S6 | Own work: RideReady repo — pre-fix commit `42bb7b3` (index held only 3 Toyota Camry chunks, no Ford pages), fix commit `5d6e68e` (Jul 28, 2026) "scoped retrieval by vehicle"; current index 7,491 chunks across five vehicles (2023 Ford Explorer 1,724; 2024 Hyundai Elantra 1,510; 2024 Tesla Model 3 1,449; 2023 Toyota Camry 1,435; 2022 Honda Accord 1,373); Ford F-150 question retrieved a Camry page at similarity 0.547 above a 0.25 floor, app declined | Primary — author's own repo and evaluation | Part 1 (why I care); Part 3; A1 | B04, B12, B13 |
| S7 | Own work: RideReady tester survey, n = 7 — "I trusted the citations" 3.71 / 5, lowest of six questions | Primary — author's own survey | Part 1; A1 | B05 |
| S8 | Own work: Veracite design document v0.10 — the plan in parts 1, 3 and 4 of the brief (what Veracite will do, scope, build order, rule throughout, resources, pass tests, accuracy criteria, baseline, failure criteria, known limits) | Primary — author's own design | Parts 1, 3, 4; A4 ("own work") | BIDEA, B02, B09, B11, B14–B22 |

## Notes

- **Everything about Veracite is future tense.** No Veracite code exists. The brief's
  status line reads "design document only". On screen every Veracite object is drawn
  DOTTED, and the narration uses "will".
- **Affiliations "from Princeton" (B07) and "from Amazon" (B08).** Both are now stated in
  PROJECT-BRIEF-v2.md part 2 (the "what others have done" table): "ALCE (Gao et al., Princeton,
  EMNLP 2023)" and "RAGChecker (Ru et al., Amazon AWS AI with university co-authors, NeurIPS
  2024)". They are sourced from the brief like every other claim. (Brief updated by the author after the
  first paperwork pass, 2026-11-24; see FACTCHECK rows 14 and 17.)
- The definitions on the terms card (B10) are the author's working definitions, as in the
  pitch film.
- No logos or brand marks appear anywhere. Columbia, ChatGPT, OpenAI, Amazon, Princeton and
  the court are spoken in the narration only. On screen they are plain drawn shapes and text.
