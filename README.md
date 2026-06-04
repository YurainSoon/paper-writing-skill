# Paper-Writing Skill for ML/NLP/DL Researchers

A drop-in Claude / Codex / Gemini skill that turns *"write the X section"* into a four-stage workflow grounded in the target venue's cohort conventions. Designed for empirical papers targeting ACL, NAACL, EMNLP, ICLR, ICML, NeurIPS, and AAAI.

---

## Why this skill exists

Most paper-writing agent skills I could find fall into one of two failure modes:

1. **Too generic.** *"Write an Introduction with motivation, gap, contribution, results."* This produces prose that reads like every other paper and clears no venue bar.
2. **Too narrow.** Hard-coded for one subfield's conventions, breaking the moment you write outside it.

This skill takes a third path: a **generic four-stage workflow** that explicitly delegates conventions-discovery to a *cohort-research pass* on the target venue, run at the start of each paper, on actual arxiv LaTeX source. The skill knows it doesn't know your venue's conventions — it tells the model how to find them.

---

## What this skill does

When the user asks any variant of "write / draft / revise / polish the X section" or names a target venue, the skill activates and walks the agent through:

| Stage | What happens | Output |
|---|---|---|
| **1. Cohort Research** | Identify 3–5 target-venue papers, pull their arxiv LaTeX e-prints, read the target section with a fixed 8-dimension lens. | `<paper-repo>/cohort/distillation.md` |
| **2. Architecture** | Produce a claim list, section outline with page budget, figure/table inventory — before drafting any prose. | Locked outline |
| **3. Drafting** | Write sections in enforced order: Draft 0 Intro → Method → Experiments → Related Work → Final Intro → Abstract → Conclusion. Each section has rhetorical moves + pre-writing template + self-check. | Section drafts |
| **4. Compression** | 7 operations to reach 30–50% reduction without padding to page limit. | Submission-ready draft |

Three non-obvious workflow rules baked in:

- **Introduction is written twice** — Draft 0 before experiments to lock the claims; Final after experiments to match the evidence. This kills "framing drift" where final claims don't quite match what experiments showed.
- **Abstract is written last** — as a compression of the Final Introduction, not a separate composition.
- **Post-review edits stay forward-facing** — reviewer concerns are translated into positive claims, evidence pointers, or design boundaries instead of defensive negation.

---

## Sources distilled

This skill stands on four pieces of writing advice. None of them produced exactly this combination, but the substance is theirs:

- **Jennifer Widom — *Tips for Writing Technical Papers*** (Stanford InfoLab, 2006). https://cs.stanford.edu/people/widom/paper-writing.html — Source of the five-point Introduction structure (problem / importance / hardness / why not solved / approach + results) and the contributions-as-bullet-list convention.
- **Vered Shwartz — *Tips for Writing NLP Papers*** (Medium, 2023). https://medium.com/@vered1986/tips-for-writing-nlp-papers-9c729a2f9e1f — Source of NLP-specific style: minimalism, "why before how", concrete recurring example, ACL Anthology citation, `\citep` / `\citet`, lowercase "large language models".
- **SNL-UCSB `paper-writing-skill`** (UC Santa Barbara Systems & Networking Lab). https://github.com/SNL-UCSB/paper-writing-skill — Source of the four-stage pipeline structure, write-Introduction-twice principle, six-move section sequences, seven compression operations, voice rules (claim-first headings, zero hedging, no generic adjectives).
- **彭思达 (Pengsida) — `learning_research`**, via **Master-cai's** adaptation. https://github.com/Master-cai/Research-Paper-Writing-Skills (original: https://github.com/pengsida/learning_research) — Source of the per-module three-piece structure (problem → design → advantage), three-level clarity check (logic / paragraph / sentence), sentence skeletons.

These four sources **disagree** on several points (when to write the Introduction; Related Work placement; Introduction structure granularity). This skill resolves those conflicts explicitly — see "Conflict resolution" below.

The one principle this skill claims as original to itself is the **Symbol-Value-Argument boundary rule** in `Skills/paper-writing/references/sections/method.md` (Move 5), distilled from cohort analysis of 11 memory-systems papers whose raw `.tex` source is preserved in `Skills/paper-writing/references/cohort-example/method_sections/`.

---

## Repo layout

```
paper-writing-skill/
├── README.md                                # This file
├── LICENSE                                  # MIT
└── Skills/
    └── paper-writing/                       # The skill itself — point your agent here
        ├── SKILL.md                         # Hub: when to use, pipeline, cohort research, conflict rules, pitfalls
        └── references/
            ├── workflow.md                  # Pipeline stages, writing order, why intro-twice
            ├── style.md                     # Cross-section style (Shwartz + Widom + ML/NLP idioms)
            ├── compression.md               # 7 compression operations
            ├── sections/                    # Per-section three-piece guides
            │   ├── title-abstract.md
            │   ├── introduction.md          # Widom 5-point primary + 6-move mapping
            │   ├── related-work.md
            │   ├── method.md
            │   ├── experiments.md
            │   └── conclusion.md
            └── cohort-example/              # Worked example: memory-systems cohort distillation
                ├── distillation.md
                └── method_sections/         # 11 raw arxiv .tex sections (LightMem, MemGPT, A-Mem, MemoryOS, Self-RAG, …)
```

Total: 10 markdown guides, ~1,100 lines, plus 11 reference `.tex` files.

Each section file under `Skills/paper-writing/references/sections/` follows the same **three-piece** structure:
1. **Rhetorical moves** — what each paragraph is doing
2. **Pre-writing template** — fill in plain text before opening LaTeX
3. **Self-check checklist** — run after drafting

---

## How to use

### Claude Code

```bash
# clone the repo somewhere stable, then drop the skill into Claude Code's skill folder
git clone https://github.com/YurainSoon/paper-writing-skill.git
cp -r paper-writing-skill/Skills/paper-writing ~/.claude/skills/
# or, per-project:
cp -r paper-writing-skill/Skills/paper-writing <your-project>/.claude/skills/
```

The skill triggers automatically on prompts mentioning writing / revising a paper section or naming a target venue. You can also invoke explicitly: *"use the paper-writing skill to draft the Method section."*

### Anthropic Agent SDK / custom Claude agents

Add the `Skills/paper-writing/` directory to your agent's filesystem. Reference `SKILL.md` from your agent's system prompt or skill-discovery mechanism. The frontmatter `description:` field in `SKILL.md` is what triggers most skill-routing systems.

### Codex / Gemini / other LLM agents

The skill is plain Markdown — no Claude-specific dependencies. Add the files to your agent's context-retrievable knowledge base; have the agent load `SKILL.md` when the user mentions paper writing, then load referenced sub-files (`references/sections/<section>.md`, `references/style.md`, etc.) on demand.

### One-time setup per paper

The skill expects a `cohort/` folder at your paper's repo root. The model will create it during the first cohort-research pass, but you can pre-create it:

```bash
mkdir -p <your-paper-repo>/cohort
```

Cohort papers are downloaded as arxiv `e-print` tarballs (LaTeX source, not PDF) — the skill explains why and how in `SKILL.md` Section 2.

---

## Key design choices

### 1. Cohort-first, not checklist-first

What counts as a *Method* vs an *Experiment*, what level of abstraction is expected, how modules are named — these are unwritten conventions of the target subfield. They are **not** in any generic checklist. The skill enforces a cohort-research pass at Stage 1, before any drafting. Generic skills produce generic prose.

### 2. Three-piece per section

Every section guide has the same three pieces (moves + template + checklist). This is a consistent interface so the model — and the user — knows where to find things. It also mirrors the structure that proved effective in cohort analysis of accepted papers.

### 3. Generic-purpose, with a worked example

The skill itself bakes in **no subfield's conventions**. A worked memory-systems cohort distillation is included under `Skills/paper-writing/references/cohort-example/` purely as a *format reference* — to show what good distillation looks like, not as ground truth for your subfield. When you write a paper in vision / speech / RL / theory, you run the cohort pass for that subfield.

### 4. Conflict resolution made explicit

When sources disagree, the skill applies a four-rule decision order: **cohort wins → venue priors → source rank → skill defaults**. A pre-resolved table of seven recurring conflicts is in `SKILL.md` Section 5. Highlights:

| Question | Decision | Rationale |
|---|---|---|
| Where does Related Work go? | After Method / Experiments | ML/NLP cohort default; overrides Widom's length-dependent rule |
| When to write Introduction? | Twice (Draft 0 + Final) | SNL-UCSB; aligns with Shwartz's "write intro last" |
| Intro structure | Widom five-point | Predates and grounds 6-move; simpler |
| Numbers in Method body | Symbols only; values isolated to Implementation Details / Experiments | Symbol-Value-Argument rule |
| Capitalization | "large language models" | Shwartz; ACL convention |
| Hedging | None ("we show", not "we believe") | SNL-UCSB voice rule |

---

## Scope

**Designed for**: ML / NLP / Deep Learning empirical papers — memory systems, RAG, LLM agents, dialogue, retrieval, structured prediction, multimodal, anything that fits the standard empirical paper shape.

**Will need adaptation for**: position / survey / opinion papers (different section order), theory papers (different equation density and notation conventions), workshop submissions (different page constraints).

**Out of scope**: formal rebuttal / response-to-reviewers letters (separate concern), figure synthesis (consider combining with SNL-UCSB's `figure_synthesis_guide.md`), data visualization, related-work mining tools. Post-review edits to the paper body are in scope; the skill treats reviewer concerns as prompts to sharpen positive claims, evidence pointers, or design boundaries.

---

## A note on `Skills/paper-writing/references/cohort-example/`

The included memory-systems cohort distillation is a **format reference, not a normative one**. It shows what a finished Stage-1 distillation looks like; its specific conclusions (Related Work placement, equation density, Implementation Details location, etc.) are particular to that subfield and venue mix. Always run the cohort pass for your own target venue rather than reading the example as guidance.

---

## License

MIT. See [LICENSE](LICENSE). The four source materials are themselves under permissive terms or freely shared advice; the structure of this skill and the Symbol-Value-Argument rule are original to this distillation and free to reuse.

---

## Contributing

This skill improves with cohort distillations from subfields it doesn't yet cover. If you produce a distillation for a non-memory-systems area (vision, speech, structured prediction, RL, theory), consider contributing it under `Skills/paper-writing/references/cohort-<subfield>/` — it gives future users in your area a head start.

Other welcome contributions:
- Translations (the original audience is global; Chinese / Japanese / Korean versions would help adoption).
- Section files for paper types not yet covered (position, survey, theory).
- Refinements to the conflict-resolution table when you find a venue that systematically disagrees with a current default.
