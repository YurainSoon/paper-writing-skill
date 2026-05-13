# Introduction

The most-read section after the Abstract. Written **twice** (Draft 0 in Stage 3 step 1, Final in Stage 3 step 5). See `../workflow.md` for why.

## Rhetorical moves — Widom five-point (primary)

The Introduction answers, in order, five questions (Widom 2006):

1. **What is the problem?** — the specific technical question, stated concretely.
2. **Why is it interesting and important?** — the stakes. Who is affected. What downstream task / application breaks if this isn't solved.
3. **Why is it hard?** — naive approaches and why they fail. The technical obstacle, not just "no one has tried".
4. **Why hasn't it been solved before?** — what existing approaches do, and the structural reason they fall short. NOT a list of every prior paper — that's Related Work.
5. **What are the key components of my approach and results?** — your method (at the level of mechanism, not implementation) and the headline number.

Close with a **Contributions** block (bullet list, 3-5 items), which doubles as an outline for the rest of the paper. Each contribution should be claim-first ("We show X" or "We design X that achieves Y"), not process ("We perform experiments").

Optional final paragraph: **Roadmap** (one sentence per section). Common in ICLR/NeurIPS, often omitted at ACL — cohort check.

### Mapping to other Introduction frameworks

Same content, different naming. Use whichever vocabulary is more natural for the venue:

| Widom 5-point | SNL-UCSB 6-move | What the paragraph does |
|---|---|---|
| 1. What is the problem | Stakes + Problem Gap | Who suffers; what's broken structurally |
| 2. Why interesting/important | Stakes | (merged with #1 in 5-point) |
| 3. Why hard | Problem Gap | Why obvious solutions fail |
| 4. Why not solved | Problem Gap | What prior work misses |
| 5. My approach + results | Key Abstraction + Design Intuition + Contributions + Results Preview | Method overview + headline numbers |

The 6-move structure is finer-grained (separates Key Abstraction from Design Intuition). Use it as a checklist when the 5-point feels too coarse, but always organize the actual paragraphs around the 5-point.

## Draft 0 vs Final

### Draft 0 (Stage 3 step 1, before Experiments)

Purpose: lock the contribution claims that experiments must prove.

- Fill all five Widom moves with **placeholders for numbers** ("Method X improves Y by ~Z×" where Z is a target, not a measurement).
- The contributions block is REAL — these are the claims you must defend.
- Disposable: this Intro will probably not survive Final.
- Output to `<paper-repo>/notes/intro_draft0.md` (or wherever you keep scratch). Do NOT commit to the main paper file.

### Final (Stage 3 step 5, after Experiments)

Purpose: present the paper to the reader.

- Rewrite **from scratch** with Draft 0 closed. Don't edit Draft 0 line-by-line; you'll keep aspirational language.
- Replace all placeholder numbers with measured results.
- Sharpen contribution claims to match what experiments actually showed. If experiments revealed an unexpected finding, integrate it; if experiments failed to show a Draft 0 claim, weaken or drop it.
- Reference figures (architecture diagram, headline results plot) by `\autoref` — Intro should preview the visual story.

## Pre-writing template (use for both Draft 0 and Final)

Fill in plain text before opening LaTeX:

```
1. Problem (1-2 sentences):
   _______________________________________________________
2. Stakes — who suffers, what breaks (1-2 sentences):
   _______________________________________________________
3. Why hard — naive approach + why it fails (2-3 sentences):
   _______________________________________________________
4. Why not solved — closest prior class + structural gap (2-3 sentences):
   _______________________________________________________
5. Our approach (named) + mechanism (2-3 sentences):
   _______________________________________________________
6. Headline result (1 sentence, 1-2 numbers):
   _______________________________________________________
7. Contributions (3-5 bullet points, claim-first):
   - ___________________________________________________
   - ___________________________________________________
   - ___________________________________________________
8. (Optional) Roadmap sentence:
   _______________________________________________________
```

## Sentence skeletons

**Move 1 — Problem**
- "[Task / domain] requires [capability]."
- "Recent advances in [domain] have made [capability] possible / important."

**Move 2 — Stakes**
- "[X] is critical for [downstream application] because [specific consequence]."
- "Failures in [X] cause [observable problem] for [stakeholder]."

**Move 3 — Why hard**
- "A natural approach is to [naive method]. However, this fails because [structural reason]."
- "Direct application of [strong baseline] to [problem] is precluded by [obstacle]."

**Move 4 — Why not solved**
- "Existing approaches fall into [N] classes. Class A [does X] but [limitation]. Class B [does Y] but [limitation]."
- "Closest to our work is [class / paper], which [does Z]. However, it cannot [our specific contribution] because [structural reason]."

**Move 5 — Our approach**
- "We introduce [Name], a [type of system] that [key mechanism]."
- "The key insight is that [observation about the problem structure]."
- "[Name] consists of [N] components: [list]."

**Move 5b — Results**
- "On [benchmark], [Name] achieves [number], improving over the strongest baseline [name] by [delta]."
- "We show that [Name] [does X] while preserving [Y]."

**Contributions**
- "**[Short label].** We [show / design / introduce] X."
- One bullet = one verifiable claim, ideally with a section pointer (e.g., "(Section 4)").

## Self-check (run after Final draft)

**Structure**
- [ ] All five Widom moves present and in order.
- [ ] By end of page 1 (or page 2 for >9-page papers): problem, stakes, and approach name are stated.
- [ ] By end of page 3: a clear technical contribution is articulated. (Widom)
- [ ] Architecture figure referenced in Intro.

**Claims**
- [ ] Every contribution maps to a specific Experiments subsection. No orphan claims.
- [ ] Headline number(s) in Move 5b match Experiments and Abstract exactly. No discrepancy.
- [ ] Contributions are claim-first, not process-first.

**Audience**
- [ ] No definition of common terms (NLP / LLM / Transformer / attention).
- [ ] Reader test: a peer outside your subarea understands the contribution after one read.

**Style**
- [ ] No verbatim repetition from Abstract.
- [ ] No generic adjectives (see `../style.md` forbidden list).
- [ ] No hedging.
- [ ] No `etc.`, no nonreferential "this / that / it".
- [ ] Citations use `\citep` / `\citet` correctly.

**Cohort check**
- [ ] Compare your Intro structure against your `<paper-repo>/cohort/distillation.md` notes. Anything systematically different from cohort? Justify or revise.
