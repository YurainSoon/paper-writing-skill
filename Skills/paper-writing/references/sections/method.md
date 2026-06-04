# Method

Written in Stage 3 step 2 (right after Draft 0 Intro, before Experiments). The most cohort-sensitive section — always re-read your `<paper-repo>/cohort/distillation.md` before locking conventions.

## Rhetorical moves

### Move 1 — Open with a framing device

The first paragraph establishes a **unifying concept or analogy** from which the modules will be *derived*, not described. The framing device gives the reader a mental model before any details land.

Common framing types:
- **Analogy to a familiar system** ("analogous to human memory", "OS-inspired hierarchical storage").
- **Reframing the problem** ("we approach X as a [task type] problem").
- **Named architecture** ("Self-refinement framework consisting of [N] stages").

If you cannot answer "what concept does my method embody?" in one sentence, the story isn't ready. Go back to Architecture (Stage 2) or to the contributions list in Draft 0 Intro.

### Move 2 — Architecture figure referenced early

Within the first or second paragraph of Method, reference an architecture figure showing all named components and their data flow. The figure carries half the cognitive load of the section; do not bury its first mention.

### Move 3 — Named modules with rhetorical load

Subsection titles are not engineering labels. Apply the **What → Why → So-What test** (Pengsida / Master-cai):

- What: "Memory Storage Module" (descriptive — minimum)
- Why: "Cognitive-inspired sensory memory" (signals rationale — better)
- So-What: "Topic-aware short-term memory with recency-based eviction" (design + implication — best)

Use names that ML/NLP readers can carry through the rest of the paper. The name should appear in Experiments labels, figure captions, and Conclusion.

### Move 4 — Per-subsection three-piece

Each module subsection follows the structure (adapted from Pengsida):

1. **Problem statement or role assertion** (1-2 sentences). What does this module solve? What is its role in the system?
2. **Definition** (rest of paragraph + equations as needed). Forward process: input → mechanism → output. Use structured prose with symbols.
3. **Embedded justification** (1-2 sentences). Why this design instead of an alternative. Embed in the design prose, not as a separate "Advantages" subsection.

Pattern:
> "When [problem condition], a large portion of information is redundant. We therefore design [module], which [mechanism]. Given [input symbol], we [step 1], then [step 2], producing [output symbol]. Compared with [alternative], our [module] [advantage] while [preserving / avoiding] [trade-off]."

### Move 5 — Symbol-Value-Argument boundary

The single highest-leverage Method rule. The single most-violated rule. The cause of "Method reads like a lab notebook" failures.

| Step | Method body | Implementation Details / Experiments |
|---|---|---|
| 1. Name a symbol | ✅ Required | — |
| 2. Give a value | Optional; if given, use "$\tau$ (i.e., 5)" or "(e.g., 70%)" | ✅ In tables / Implementation section |
| 3. Use the value to argue | ❌ Never | ✅ This is what Experiments are for |

**Diagnostic for every number written into Method**: am I *defining the system*, or *arguing for it*? If arguing → move to Experiments.

### Move 6 — Implementation Details physically isolated

Hyperparameter values, embedder choices, hardware specs, learning rates do NOT appear in Method subsection bodies. Pick one location and stick to it:

1. Final "Implementation Details" subsection at end of Method, OR
2. Top of Experiments ("Setup"), OR
3. Appendix.

Cohort convention varies. Check yours and stay consistent throughout.

## Pre-writing template

Fill in plain text BEFORE opening LaTeX. Don't draft prose until all five blocks are filled:

```
1. Framing device (one sentence — the unifying concept):
   _______________________________________________________

2. Module list (each named per Move 3 What→Why→So-What):
   3.1 ____________________________________________
   3.2 ____________________________________________
   3.3 ____________________________________________
   ...

3. For each module:
   3.x [Name]:
       Problem this module solves:    __________________
       Forward process (input → output): _______________
       Why it works (1-2 sentences vs alternative): ____
       Symbols introduced:            __________________

4. Symbol Inventory (every value in code that might appear in paper):
   | Symbol | Semantics | Lives in: Method / Impl / Exp |
   |--------|-----------|-------------------------------|
   |        |           |                               |
   Default: if you can't justify "Method", it's NOT in Method.

5. Implementation Details location:
   { end-of-Method / top-of-Experiments / Appendix }
```

## Sentence skeletons

**Framing device**
- "Analogous to [concept], our [Name] consists of …"
- "We approach [X] as a [task type] problem. [Name] addresses this via …"
- "Inspired by [concept], we design [Name], a [type] that [behavior]."

**Module forward process**
- "We represent [X] with [Y]."
- "Given [input symbol], we first [step 1], then [step 2], finally [step 3]."
- "This produces [output symbol], used by [downstream module]."

**Problem-driven motivation**
- "A remaining challenge is [specific problem]."
- "Previous methods have difficulty in [aspect]."
- "However, we observe that [structural property of data / task]."

**Embedded justification**
- "Compared with [alternative], our [module] [advantage] while [preserving] [property]."
- "Our [module] [positive mechanism / property], which addresses [limitation] in [alternative] when [condition]."

## Self-check (16-point)

**Structure**
- [ ] Framing device in opening paragraph.
- [ ] Architecture figure referenced in first two paragraphs.
- [ ] Subsections correspond to figure components.
- [ ] Subsection titles pass What → Why → So-What.

**Justification**
- [ ] Each non-trivial design choice has a "why" sentence.
- [ ] Rejected alternatives mentioned where they sharpen the choice.
- [ ] Justification anchored in problem analysis or prior limitations.
- [ ] No module is introduced by what it is not; each starts from its mechanism, role, or invariant.

**Abstraction vs implementation**
- [ ] Method body leads with abstractions, not configs.
- [ ] Implementation details isolated (Section / Appendix).
- [ ] **Cover test**: cover the Implementation Details section. Can a peer still understand what was done and why?

**Symbol-Value-Argument**
- [ ] Every number in Method body is either a symbol-defining example, or moved out.
- [ ] No number is used in the body to *argue* the method is good — that's Experiments' job.

**Terminology**
- [ ] Each technical term defined on first appearance.
- [ ] Consistent system naming throughout (Intro name == Method name == Experiments label == Conclusion name).
- [ ] Generic terms ("module", "component") replaced by named mechanisms.

**Audience calibration**
- [ ] No tutorial paragraphs for assumed-known concepts (Transformer, attention).
- [ ] Equation density matches cohort (sparse system style vs heavy algorithm style).
- [ ] Cohort-aligned: re-read your `cohort/distillation.md` notes; flag any systematic divergence (justify or revise).
