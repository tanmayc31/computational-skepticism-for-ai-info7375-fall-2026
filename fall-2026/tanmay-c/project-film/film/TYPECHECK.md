# TYPECHECK.md — GATE T

Reel: `show-tell-veracite-plan`  |  Checked: 2026-11-24T21:20  |  Overall: PASS  |  Beats checked: 24  |  FAILs: 0

Spec: `skills/make/kerning/reference/type-spec.md` §8.  Floor: 1.9% frame-height.  Contrast: 4.5:1 WCAG.  Kern threshold: 3.5× expected advance.  Wordy budget: 2 elements.

| beat | lane | polarity | worst finding | status | fix |
|------|------|----------|---------------|--------|-----|
| BIDEA | bookend | light | min-size §8.1: min text-run height 59px >= floor 41px (individual-char fallback at 2×) | PASS | — |
| B02 | manim | light | min-size §8.1: min text-run height 63px >= floor 41px | PASS | — |
| B03 | manim | light | min-size §8.1: min text-run height 59px >= floor 41px | PASS | — |
| B04 | manim | light | min-size §8.1: min text-run height 63px >= floor 41px | PASS | — |
| B05 | manim | light | min-size §8.1: min text-run height 836px >= floor 41px | PASS | — |
| B06 | manim | light | min-size §8.1: min text-run height 115px >= floor 41px (individual-char fallback at 2×) | PASS | — |
| B07 | manim | light | min-size §8.1: min text-run height 60px >= floor 41px (individual-char fallback at 2×) | PASS | — |
| B08 | manim | light | min-size §8.1: min text-run height 63px >= floor 41px | PASS | — |
| B09 | manim | light | min-size §8.1: min text-run height 133px >= floor 41px | PASS | — |
| B10 | bookend | light | no-wordy-card §8.5: no prose payload found | PASS | — |
| B11 | manim | light | min-size §8.1: min text-run height 57px >= floor 41px | PASS | — |
| B12 | manim | light | min-size §8.1: min text-run height 60px >= floor 41px (individual-char fallback at 2×) | PASS | — |
| B13 | manim | light | min-size §8.1: min text-run height 60px >= floor 41px (individual-char fallback at 2×) | PASS | — |
| B14 | manim | light | min-size §8.1: min text-run height 64px >= floor 41px | PASS | — |
| B15 | manim | light | min-size §8.1: min text-run height 41px >= floor 41px (individual-char fallback at 2×) | PASS | — |
| B16 | manim | light | min-size §8.1: min text-run height 72px >= floor 41px (individual-char fallback at 2×) | PASS | — |
| B17 | manim | light | min-size §8.1: min text-run height 63px >= floor 41px | PASS | — |
| B18 | manim | light | min-size §8.1: min text-run height 57px >= floor 41px | PASS | — |
| B19 | manim | light | min-size §8.1: min text-run height 67px >= floor 41px | PASS | — |
| B20 | manim | light | min-size §8.1: min text-run height 118px >= floor 41px | PASS | — |
| B21 | manim | light | min-size §8.1: min text-run height 61px >= floor 41px | PASS | — |
| B22 | manim | light | min-size §8.1: min text-run height 244px >= floor 41px | PASS | — |
| BHTF | bookend | light | min-size §8.1: hand-drawn pattern (ClaudeComposerAsk) — §8.1 hachure/crossbar fragments ar… | PASS | — |
| BOUT | manim | light | min-size §8.1: min text-run height 99px >= floor 41px | PASS | — |

---

## Failures requiring action before cut

*None — GATE T PASS.*
---

## Check summary

| Check | Beats checked | FAILs |
|-------|---------------|-------|
| no-wordy-card §8.5 | 1 | 0 |
| min-size §8.1 | 24 | 0 |
| overflow §8.2 | 24 | 0 |
| contrast §8.3 | 24 | 0 |
| contrast-local §8.3b | 24 | 0 |
| bbox-overlap §8.6b | 24 | 0 |
| card-clip §8.13 | 24 | 0 |
| kerning §8.4 | 21 | 0 |
| redundancy §8.10 (advisory) | 0 | 0 (advisory — no exit effect) |

---

*GATE T: any FAIL blocks `./art run` and `./art final`. Fix the flagged beats and re-run `scripts/type_check.py` until green.*
