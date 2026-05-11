# NTQI1 §8 Addendum — Git-mediated External Review Trial

**Purpose**: Lightweight trial of the GitHub-mediated external review workflow for the **NTQI1 §8 Addendum v0.8**, baselining automated LLM review (Grok via mention, Copilot via `request_copilot_review`) against the prior manual cross-track review.

**Ground truth**: NTQI1 §8 Addendum v0.8 has been judged **READY** by prior manual cross-track external review (2026-05-11, GPT same-reviewer + Grok fresh-reviewer, both verdicts in `review/`). This repo's role is to test whether the Git+LLM workflow reaches the same conclusion, and to measure trigger latency / verdict quality / iteration cost.

---

## Layout

```
ntqi-addendum-trial/
├── README.md           (this file)
├── .gitignore
├── papers/
│   ├── NTQI1_holevo_dirichlet_en.md           — main paper v0.3.3 (614 lines, for §8 cross-reference context)
│   └── NTQI1_section8_addendum_en.md          — main artifact: §8 Addendum v0.8 (≈370 lines, READY confirmed)
└── review/
    ├── review_request_v07_2026_05_11.md       — fresh independent review request (Q1–Q8 framework)
    ├── resubmit_v07_cover_2026_05_11.md       — pass 2 resubmit cover note (fix mapping v0.6 → v0.7)
    ├── verdict_external_pass1_2026_05_11.md   — pass 1 manual verdict (NEEDS_REVISION on v0.6)
    ├── verdict_external_pass2_resubmit_gpt_2026_05_11.md  — pass 2 α GPT manual verdict on v0.7 (READY_WITH_MINOR_FIXES)
    └── verdict_external_pass2_fresh_grok_2026_05_11.md    — pass 2 β Grok manual verdict on v0.7 (READY)
```

---

## Background: prior review history

The addendum has been through:
- 4 internal polishing rounds (v0.3 → v0.4 → v0.5 → v0.6, verdict files in source framework's research dir, not included here)
- External pass 1 (manual, 2026-05-11, GPT): **NEEDS_REVISION** — Q3 FAIL on missing $-\gamma_1/q^3$ in Cor A.3
- v0.7 surgical fixes (2026-05-11): 9 items including $\gamma_1$ inclusion + Step 4 derivative split + Step 3 working-assumption framing
- External pass 2 cross-track (manual, 2026-05-11): Track α (GPT same-reviewer) READY_WITH_MINOR_FIXES; Track β (Grok fresh-reviewer) READY
- v0.8 surgical fixes (2026-05-11): 5 wording items (Abstract conditional framing, Table A.1 tested-range qualifier, annotation polish)
- Current state: v0.8 **READY** confirmed by 2 independent manual reviewers

---

## Trial scope: what to test

1. **Trigger mechanism**: `@grok review` mention in PR comments; `github___request_copilot_review` for Copilot
2. **Comparison**: Git-mediated automated verdict vs prior manual cross-track verdict (both should reach READY if the workflow transmits the artifact + context faithfully)
3. **Metrics**:
   - Setup time (repo init → PR open → trigger)
   - Trigger latency (mention → verdict response)
   - Verdict quality (Q1–Q8 PASS/PARTIAL/FAIL matching the manual baseline; flagging the same or different issues)
   - Iteration cost (if hypothetical fix push needed, how fast does re-review come back)

---

## Recommended review trigger

After this PR is opened, post the following as a PR comment:

> @grok please conduct an external auditor pass of the NTQI1 §8 Addendum v0.8 (`papers/NTQI1_section8_addendum_en.md`). Use the Q1–Q8 framework in `review/review_request_v07_2026_05_11.md`. The main paper §8 context is in `papers/NTQI1_holevo_dirichlet_en.md` (§8 is approximately lines 332–371 of that file). For comparison, the prior manual cross-track verdicts on v0.7 (which v0.8 surgically polishes) are in `review/verdict_external_pass2_*.md`. Please return a per-item PASS/PARTIAL/FAIL verdict + overall assessment.

For Copilot review, use the `github___request_copilot_review` tool with this PR's number. Copilot will pick up the paper artifacts as "code" (markdown), and assess in its own dimension.

---

## What NOT to include in the review

- Source framework internals (memory files, ΣΦ vocabulary, private dictionaries) — these are NOT in this repo by design; the addendum has been public-release-neutralized.
- Stieltjes/RS side-cycle (Phase 1+2 conductor law) — separate research track, not part of this addendum.
- NTQI2 / Paper III / integrated paper / thermodynamic note — different artifacts in the source framework's full publication directory.

---

## Notes

- This is a **trial repo**, not the canonical home of the addendum. The source-of-truth is in the framework's `sigmaphi/papers/publication/ntqi/` directory.
- If this Git workflow validates well, future external review cycles (Stieltjes/RS conductor law paper, Paper III v0.5, integrated paper v0.3, Q-side mirror paper, etc.) can move to Git-mediated review by default.
- Iteration on this addendum from this repo's PR would propagate back to the source framework via manual sync (out of scope of this trial).
