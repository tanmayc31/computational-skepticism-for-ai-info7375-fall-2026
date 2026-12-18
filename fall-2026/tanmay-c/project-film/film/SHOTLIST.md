# SHOTLIST.md — show-tell-veracite-plan

24 beats, the script's numbering (B1 = `BIDEA`, B23 = `BHTF`, B24 = `BOUT`). Style:
**show-tell**: one drawn image per beat, labels of 1–3 words, and the voice carries the
explanation. Adapted from `../show-tell-veracite-pitch/` (never modified). "Reuse" = that
film's scene, adapted; "New" = drawn for this film.

**Cast (law 4: the same objects for the whole film).** It is the pitch film's cast, unchanged:

| object | what it is |
|---|---|
| **manual page** | a kraft page with grey rules: one chunk of a car owner's manual |
| **question / claim slip** | a small slip: a question, or one claim from an answer |
| **check gate** | posts + lintel; **DOTTED = Veracite, which does not exist yet** |
| **counter / dial / tally** | numbers that climb, a dial, counted marks |
| **stamp** | a verdict card ("unknown", "supported", "sanctioned") |

**Honesty conventions (author rule 4).** Anything about Veracite is drawn DOTTED: the gate,
the arrows, the build blocks, the test lights, the cloud, the "will exist" outlines, and the
Veracite dial. Printed labels: B03 "Tow Center, 1,600 queries"; B05 "RideReady survey, n=7";
B14 "constructed". **No logos or brand marks.** The court stamp is a plain rounded card, with
no seal. The search tools are plain boxes.

**Cards used: zero** (other than the house bookends). Each candidate failed card test 3: the
beat needs a printed honesty label held on screen, or the film's own cast shows it as clearly.

| beat | lane | class / pattern | reuse? | the drawing and its motion | labels on screen |
|---|---|---|---|---|---|
| BIDEA (B1) | bookend | `BrutalistHesitantWriter` | Reuse | types "Is my AI app accurate?", corrects to "Is each citation real?" | the question |
| B02 | manim | `B02_ClaimSlips` | Reuse (pitch B04) | answer page splits into three slips; they ride a DOTTED gate to their pages; three checks light | claim · Veracite · citation |
| B03 | manim | `B03_TowCenter` | New | eight plain search boxes; a bar fills past a 60% line; a plain stamp lands | Tow Center, 1,600 queries · 60% · sanctioned |
| B04 | manim | `B04_WrongPage` | Reuse (pitch B00 + B01) | Ford slip, Camry page slides up, bar climbs past 0.25 to 0.547; page rides an empty gate; "?" lands | Ford question · Camry page · floor 0.25 · 0.547 |
| B05 | manim | `B05_Survey` | Reuse (pitch B03) | six bars grow, citation trust shortest, 3.71 | RideReady survey, n=7 · trust in citations · 3.71 |
| B06 | manim | `B06_Ragas` | Reuse (pitch B05 left) | loose pages collapse into one pile feeding one dial; "?" over the pile | RAGAS · one score |
| B07 | manim | `B07_Alce` | Reuse (pitch B05 grid) | sealed fixed-dataset block; half-filled gauge beside it | ALCE · fixed dataset · about half |
| B08 | manim | `B08_RagChecker` | New | claim slip; "reference answer" card outline drawn slowly by a quill | RAGChecker · reference answer |
| B09 | manim | `B09_PerCitation` | Reuse (pitch B05 right) | three slips, DOTTED arrows to their own pages; a car tag lights on each page | Veracite · car tag |
| B10 | bookend | `ClaudeDefinitions` | Reuse (pitch BDEFS) | terms card, four lines | four terms |
| B11 | manim | `B11_Scope` | Reuse (pitch B09, adapted) | solid "local" box with traces; DOTTED cloud labelled "next" (not crossed out) | local · next |
| B12 | manim | `B12_Data` | New | five manual stacks feed a recorder; trace cards come out | 5 vehicles · ~7,500 chunks · traces |
| B13 | manim | `B13_CrossVehicle` | New | F-150 slip drops on Explorer stack, dotted "to test"; rewind arrow, old Camry page reappears | F-150 · Explorer · to test · old version |
| B14 | manim | `B14_Constructed` | New | two slips; one arrow to an empty dotted spot, one to the wrong page | constructed · missing · wrong page |
| B15 | manim | `B15_BuildOrder` | New | seven DOTTED blocks line up left to right, each with an unlit test light | resolver … veracite show |
| B16 | manim | `B16_NeverPass` | Reuse (pitch B06) | slip with missing tag reaches DOTTED gate; "unknown" stamp lands, then "unverified" | never pass by default · unknown · unverified |
| B17 | manim | `B17_HaveNew` | Reuse (pitch B11) | checklist ticks in; solid "have" block; DOTTED "new" column fills | have · new · checklist items |
| B18 | manim | `B18_FiveTests` | New | five DOTTED test lights T1–T5; a marker steps along as each is named | T1 … T5 |
| B19 | manim | `B19_CheckChecker` | Reuse (pitch B08) | small gate scans the big one; tally board fills | 40 claims · false supported 0 · false mismatch ≤ 2 |
| B20 | manim | `B20_Baseline` | New | two DOTTED dials, RAGAS and Veracite, a balance between them | RAGAS · Veracite |
| B21 | manim | `B21_Limits` | Reuse (pitch B10) | "supported" stamp lands on a wrong slip; warning flag rises | limits · supported · warning |
| B22 | manim | `B22_Summary` | Reuse (pitch B12) | left solid: design doc, RideReady, recorded failure; right DOTTED: code, labeled set, results | exists · will exist |
| BHTF (B23) | bookend | `ClaudeComposerAsk` | Reuse | Claude.ai-style composer; prompt types; two check lines | the prompt + two checks |
| BOUT (B24) | manim | `BOUT_Title` | Reuse | "Veracite", a rule draws, "Tanmay Chandan"; spoken "Veracite, by Tanmay." + 1.0 s tail | Veracite · Tanmay Chandan |

## Deviations from SKILL.md (author rules win)

1. **No Liam, no "in for Bear", no @NikBearBrown.** The narrator is Tanmay, in the first person
   (rule 1).
2. **BOUT is a drawn Manim card**, not `ClaudeTitleOutro`, which hard-codes the handle. It is
   spoken "Veracite, by Tanmay." (author change, 2026-11-24). `bookend_check.py` fails on the outro. That failure is recorded in GATE-BOOKEND.md
   and left in place (rule 5).
3. **The terms card is B10**, at the start of Methods, per the script. The skill puts it second.
4. **Some labels exceed three words** ("Tow Center, 1,600 queries", "RideReady survey, n=7"),
   because the author's rule 4 requires them.
