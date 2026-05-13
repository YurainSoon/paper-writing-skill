# Related Work

Written in Stage 3 step 4 (after Method and Experiments). Placement decision below.

## Placement decision: before or after main body?

| Signal | Place Related Work **before** Method | Place Related Work **after** Experiments |
|---|---|---|
| Paper type | Position / survey / problem-statement | Standard empirical / systems paper |
| Novelty type | Conceptual; you redefine the problem | Empirical; numbers carry the contribution |
| Reader risk | Reviewer will ask "haven't X done this?" before seeing your method | Reviewer needs your results to appreciate the positioning |
| Cohort default | Theory / linguistics tracks at ACL | Most ML/NLP empirical work at ICLR / ICML / NeurIPS / EMNLP / ACL |
| Section name | "Related Work" or "Background" right after Intro | "Related Work" before Conclusion |

**Default for ML/NLP empirical papers: after Experiments.** As SNL-UCSB puts it: "Related Work appears AFTER the evaluation. This is a confidence signal — you'll understand why existing work is insufficient only after seeing our results."

Override by cohort: if ≥3 of your 5 cohort papers place it before Method, follow them. (See SKILL.md Section 5 — cohort wins.)

## Rhetorical moves — 3-move sequence

### Move 1 — Category clustering

Group prior work into **2-4 categories by approach type**, not chronologically and not by individual paper.

- ✅ Good categories: "Token-level memory / Summary-based memory / Graph-structured memory"
- ❌ Bad categories: "Smith et al. 2020 / Lin et al. 2022 / Wang et al. 2023"
- ❌ Bad categories: chronological ("early methods / recent methods / state-of-the-art")

Each category should have 3-8 cited papers. Single-paper categories are usually a sign of mis-categorization (the single paper either belongs in another category, or your axis is wrong).

### Move 2 — Per-category structural limitation

For each category, state **one structural limitation** — a property inherent to the approach, not "they didn't try X" or "they got fewer points than us".

- ✅ Structural: "Token-level memory grows linearly with conversation length, exceeding context limits after 5-10 sessions."
- ❌ Quantitative: "Achieves only 65% on LongMemEval."
- ❌ "They didn't evaluate on benchmark B."

The structural limitation must motivate a specific design choice in your Method. If the limitation doesn't connect to your Method, you've miscategorized or you don't actually differ from that category.

### Move 3 — Positioning sentence

A single sentence (or two) explaining where your work sits in the landscape. Two patterns:

- **Differential**: "Unlike [class A] which [does X], our [Name] [does Y] while preserving [Z]."
- **Categorical**: "This paper creates a new category, [name], that combines [property from class A] with [property from class B]."

Avoid the trap of comparing against every cited paper. Position against the **closest** category, not all of them.

## Pre-writing template

```
1. Category 1 name + 3-8 papers:
   _______________________________________________________
   Structural limitation:    ______________________________
   Maps to my Method choice: ______________________________

2. Category 2 name + 3-8 papers:
   _______________________________________________________
   Structural limitation:    ______________________________
   Maps to my Method choice: ______________________________

3. (Optional) Category 3 / 4:
   _______________________________________________________

4. Positioning sentence:
   _______________________________________________________
```

## Sentence skeletons

**Category opener**
- "Existing work on [problem] falls into [N] categories."
- "Prior approaches to [problem] can be grouped by [axis]."

**Per-category description**
- "[Category] methods [do X]. Representative examples include [Name1~\citep{x}], [Name2~\citep{y}], and [Name3~\citep{z}]."
- "These approaches [advantage], but [structural limitation]."

**Positioning**
- "Unlike [closest category], our [Name] [differentiator] by [mechanism]."
- "Our work complements [category] by addressing [gap they leave]."

## Self-check

- [ ] 2-4 categories, no more.
- [ ] No category has a single paper.
- [ ] Each category has a structural (not quantitative) limitation stated.
- [ ] Each limitation connects to a specific Method choice.
- [ ] Positioning sentence is present and names the closest category.
- [ ] No exhaustive one-paragraph-per-paper survey.
- [ ] No re-explanation of foundational concepts (Transformer, attention, RAG).
- [ ] Honest about what prior work does well — no oversell of weaknesses (Shwartz).
- [ ] All citations correspond to papers actually read (Shwartz).
- [ ] Length: ≤1 page (≈10K characters) for most ML/NLP papers. If longer, cut.
- [ ] Cohort check: your category axis matches your cohort's typical axis. If your cohort papers cluster prior work by "what's stored", don't cluster by "model size".
