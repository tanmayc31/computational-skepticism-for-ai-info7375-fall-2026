# PROJECT-BRIEF v2 — Veracite (project film)

**Author:** Tanmay Chandan · **Course:** INFO 7375 · **Assignment:** What your project film needs to show
**Status today:** design document only. No Veracite code exists yet. Everything about Veracite below is future tense.

Parts 1–4 are what the film says. The appendix holds the proof and detail.

---

## 1. Executive summary — what and why (no "how")

**What:** Veracite will be a tool that checks every claim in an AI answer against the source it cites, and says whether the citation is real, whether the source is about the right subject, and whether it actually supports the claim.

**Why anybody should care:** AI answers with citations look trustworthy, but the citations are often wrong.
- Columbia's Tow Center tested eight AI search tools on 1,600 queries. They got the source wrong more than 60% of the time, and some fabricated links.
- In Mata v. Avianca (2023), a federal court sanctioned lawyers who filed fake case citations produced by ChatGPT.

**Why I care:** in my own RAG app, RideReady, a Ford F-150 question, with no Ford pages indexed yet, still retrieved a Toyota Camry page at a similarity of 0.547, above my 0.25 floor. The app declined correctly, but by luck. When seven people tested RideReady, "I trusted the citations" scored lowest of six questions (3.71 / 5, n = 7).

---

## 2. Introduction — what others have done

| Work | What it does | What it found / got | What it does not do |
|---|---|---|---|
| Tow Center study (CJR, 2025) | Tested 8 AI search tools on citing news | Wrong source in over 60% of 1,600 queries | Measures the problem; offers no tool to check your own app |
| RAGAS faithfulness (Es et al., 2023) | Splits an answer into statements and checks each against all retrieved text pooled together | One score per answer | Cannot say which citation is wrong or whether a page is about the wrong subject |
| ALCE (Gao et al., Princeton, EMNLP 2023) | Benchmark for citation quality | On ELI5, even the best models lacked full citation support about half the time; its checker cannot detect partial support | Fixed research datasets, not your own app's answers |
| RAGChecker (Ru et al., Amazon AWS AI with university co-authors, NeurIPS 2024) | Claim-level checking that separates retriever errors from generator errors | Better agreement with human judgment than earlier metrics | Needs a correct reference answer for every question; no per-citation or subject check |

**Why Veracite still matters:** it needs no reference answer, checks each citation on its own, and checks the subject (which car) using metadata the app already has. RAGChecker is the closest existing work, and I will say so in the film.

---

## 3. Methods — how I will build it

**First version:** a local tool on my laptop that runs on answers RideReady has already saved. The cloud version is already designed and comes after.

**Step by step**
1. **Record real traces from RideReady.** Add a logging script that saves, for each question: the question, the session vehicle, the retrieved chunks (text, page, vehicle, similarity), and the answer. RideReady's behavior is not changed.
2. **Data:** real owner's manuals from five vehicles, about 7,500 chunks. The question set covers normal questions plus cross-vehicle ones, such as an F-150 question asked while the Ford Explorer manual is selected.
3. **Reproduce the original failure** by re-running the Ford question on the pre-fix version of RideReady.
4. **Constructed failure traces**, labeled "constructed": a citation to a page not in the trace, and a claim cited to the wrong page when the right page was retrieved. These are used for tuning only.
5. **Build the pieces in this order, each with tests:** citation resolver (maps "p.312"-style citations to chunks) → verdict rules → judge adapter (cached) → claim splitter → evidence checker → local database → command-line `veracite show` → accuracy harness.
6. **Hand-label 40 real claims** as the held-out set. It never touches prompt tuning.
7. **Run RAGAS** on the same traces as a baseline.

**Rule throughout:** Veracite never passes a claim by default. Missing metadata becomes `unknown`; a judge timeout becomes `unverified`; never `supported`.

**Do I have what I need?**

| Need | Status |
|---|---|
| Paid judge | OpenAI API credits ✅, with a spend cap so the budget can't run out silently; anything past the cap is marked `unverified`, never `supported` |
| Free local judge for development | Ollama with `llama3.2` ✅ |
| Compute | My laptop ✅ |
| Data | RideReady and its five-vehicle manual index ✅; traces still to be recorded |
| Accounts | GitHub ✅ |
| Skills I have | RAG pipelines and Python (RideReady) |
| Skills I will learn | Claim splitting, LLM-as-judge, building a held-out set, measuring a checker's own error |

---

## 4. Evaluation — how I will know it worked

**Pass tests (rerunnable by anyone):**
- T1: the reproduced Camry case returns `subject = mismatch`; the same case without vehicle metadata returns `unknown`, never `match`.
- T2: an F-150 question in an Explorer session returns `subject = mismatch` (same make, different model).
- T3: a citation to a page not in the trace returns `citation = invalid`.
- T4: a claim cited to the wrong page returns `found elsewhere` and names the right page.
- T5: a judge timeout returns `unverified`, never `supported`.

**Accuracy on 40 hand-labeled held-out claims:**
- **Passes if:** 0 false `supported` on wrong-subject claims, and at most 2 false `mismatch`.
- All errors are reported as counts with *n*, never as bare percentages.

**Baseline:** RAGAS on the same traces. If RAGAS flags every problem Veracite flags, Veracite adds nothing, and I will say so.

**What would tell me it failed:**
- Any false `supported` on a wrong-subject claim
- More than 2 false `mismatch` verdicts
- RAGAS catching the same failures

**Limits I already know:**
- 40 claims is a small set, and I am the only labeler.
- One domain (car manuals).
- RideReady and the judge both use OpenAI models, so they could share the same blind spot.
- The subject check only works when chunks carry vehicle metadata.

---

## Appendix (proof and detail — not narrated in the film)

**A1. Evidence for the RideReady story**
- Pre-fix commit `42bb7b3`: the index held only 3 Toyota Camry chunks, so no Ford pages existed when the F-150 question was asked.
- Fix commit `5d6e68e` (Jul 28, 2026), "scoped retrieval by vehicle": filters by the session's vehicle, not the vehicle the question names. That is why test T2 exists.
- Current index: 7,491 chunks — 2023 Ford Explorer 1,724; 2024 Hyundai Elantra 1,510; 2024 Tesla Model 3 1,449; 2023 Toyota Camry 1,435; 2022 Honda Accord 1,373.
- Tester survey (n = 7): "I trusted the citations" scored 3.71 / 5, lowest of six questions.

**A2. Components (from the Veracite design document v0.10)**
- Built in the first version: C3 claim splitter, C4 citation resolver, C5 judge adapter, C6 evidence checker, C7 verdict store (SQLite), C9 CLI, C10 accuracy harness, C11 verdict rules.
- Designed for the cloud version: C1 publish client, C2 intake and sampling, C8 alerts and daily digest.

**A3. Exists today / will exist**
- Exists today: Veracite design document v0.10 (Oct 3, 2026); RideReady repo with git history; the recorded Camry observation; the tester survey.
- Will exist: recorded traces and the 40-claim labeled set; Veracite code and tests; accuracy report with counts and *n*; RAGAS baseline comparison; written failure analysis.

**A4. Sources**
- Jaźwińska, K. & Chandrasekar, A. "AI Search Has a Citation Problem." Columbia Journalism Review, Tow Center, March 2025.
- Mata v. Avianca, Inc., 678 F. Supp. 3d 443 (S.D.N.Y. 2023).
- Es, S. et al. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217, 2023.
- Gao, T., Yen, H., Yu, J., Chen, D. "Enabling Large Language Models to Generate Text with Citations." EMNLP 2023, arXiv:2305.14627.
- Ru, D. et al. "RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation." NeurIPS 2024, arXiv:2408.08067.
- Own work: RideReady repo; Veracite design document v0.10; RideReady tester survey (n = 7).
