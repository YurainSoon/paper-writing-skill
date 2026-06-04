# Workflow — Pipeline Stages and Writing Order

Cross-references: SKILL.md Section 1 (pipeline overview), Section 4 (order rules).

## Stage 1 — Cohort Research

See SKILL.md Section 2. Deliverable: `<paper-repo>/cohort/distillation.md` plus the extracted arxiv `.tex` source under `<paper-repo>/cohort/<paper-name>/`.

Do not skip cohort research on the basis that "I've read these papers". Reading and distilling are different cognitive operations — only the distillation surfaces the unwritten venue conventions.

## Stage 2 — Architecture

Before drafting any prose, produce:

1. **Claim list**: 3-5 contributions, each with one headline number from completed experiments (or "TBD" if you are still in Draft 0 stage and experiments have not run).
2. **Section outline**: section + page budget + key claim + figures/tables.
3. **Figure/table inventory**: each figure/table assigned to a specific claim. No figure that does not defend a claim.
4. **Architecture diagram plan**: at least one overview figure for any system / pipeline paper.

Output table format:

| Section | Pages | Key claim | Figures/Tables |
|---|---|---|---|

Save locked architecture decisions to a scratch file (e.g., `<paper-repo>/notes/architecture.md`). Refer to it during drafting to detect framing drift — every section file you write should be checkable against this outline.

## Stage 3 — Drafting (in enforced order)

The seven-step writing order:

1. **Draft 0 Introduction** — framing scaffold with placeholder numbers. Disposable. See `sections/introduction.md` ("Draft 0 vs Final").
2. **Method** — once architecture is locked.
3. **Experiments** — once Method is locked AND experimental runs are complete.
4. **Related Work** — after Method + Experiments (default ML/NLP placement; override only if cohort places it earlier).
5. **Final Introduction** — rewrite from scratch, constrained by actual experimental evidence.
6. **Abstract** — compression of Final Intro.
7. **Conclusion** — same content as Abstract but for the reader who finished.

### Why Introduction is written twice

- **Draft 0** establishes claims *before* experimental design, so experiments are forced to address specific claims rather than generating claims post-hoc. Without Draft 0, "framing drift" tends to produce experiments that don't quite prove what the final Intro promises.
- **Final** is rewritten from scratch after experiments complete. The contribution list now uses real numbers and matches what was actually shown.

This is the SNL-UCSB observation that papers where Draft 0 survived unchecked had framing problems leading to rejection. The two-pass workflow is a fix for claim-evidence misalignment (SKILL.md Section 7).

### Why Final Intro is rewritten from scratch, not edited

Editing Draft 0 line-by-line keeps the aspirational language and the placeholder phrasings. Rewriting from scratch — Draft 0 closed in another window for reference — forces every sentence to be earned by completed evidence.

### Why Abstract last

Abstract is a compression of Final Introduction. Writing it before Final Intro causes Abstract to either over-promise (when claims were aspirational) or under-deliver (when sharpened claims arrive too late to integrate). The Abstract is the most-read paragraph in your paper — it deserves to be written when you know what your paper actually says.

### Why Conclusion last

Conclusion serves the reader who finished the paper, not the one deciding to read it. Different audience, different rhetorical purpose. Write it after Abstract so you can phrase the same content in non-overlapping language (Widom's rule: no verbatim repetition).

## Stage 4 — Compression

See `compression.md`. Target 30-50% reduction; do not pad to fill page limits.

Compression is not optional. First-draft prose carries non-information — repeated transitions, generic adjectives, throat-clearing, audience-known tutorials. Cutting these is harder than writing them, which is why compression is its own stage.

## When to break the order

The default seven-step order has two legitimate overrides:

1. **You are writing a position / survey / opinion paper.** Method and Experiments do not exist in the usual form. Use Intro → Background → Argument → Conclusion order. Cohort-check first — the cohort for position papers is different from empirical-work cohorts.
2. **You are revising for a venue's resubmission and the original claims survive.** You may patch sections individually without re-running Draft 0. Still re-run the SKILL.md Section 6 pre-flight before submitting.

For resubmission or post-review revision, never paste rebuttal posture into the paper body. Convert each reviewer concern into one of three forward-facing edits before drafting: a sharpened claim, a new evidence pointer, or a clearer design boundary. The paper should read as "we do X via Y, supported by Z", not "we are not doing the bad thing the reviewer worried about."

Any other deviation from the order: stop and articulate why. "I want to write Abstract first because I have an idea" is the most common rationalization for skipping the discipline; the idea will still be there after you write the Final Introduction.
