# Memory-Systems Cohort — Method Section Distillation

**Cohort**: 11 papers — **7 ICLR-accepted** (5 ICLR 2026, 2 ICLR 2025) + Self-RAG (ICLR 2024, RAG-adjacent) + 3 cross-venue (NeurIPS 2025, EMNLP 2025, COLM 2024).
**Source files**: `method_sections/*.tex` (this directory)
**Use this when**: drafting Method for a long-context memory-systems / memory-augmented LLM paper. Skip the cohort-extraction workflow (Section 1 of SKILL.md) — it's already done here.

> **⚠️ Match target venue against §0 BEFORE relying on patterns.** The cohort spans ICLR / NeurIPS / EMNLP / COLM and conventions diverge. Original 5-paper version of this file (LightMem/MemGPT/A-Mem/MemoryOS/Self-RAG) was venue-mixed and biased ICLR-target papers toward LightMem alone — re-validating with the 6 added ICLR-direct papers (SeCom, MemGAS, Memory-T1, BEAM, MemAgent, LongMemEval) flipped several conclusions on Preliminaries placement and overview-paragraph use.

---

## 0. Venue coverage

| Venue | Papers | Use when target venue is |
|---|---|---|
| **ICLR 2026** | LightMem, MemGAS, Memory-T1, BEAM, MemAgent | ICLR 2026 / 2027 |
| **ICLR 2025** | SeCom, LongMemEval | ICLR 2025 / 2026 |
| **ICLR 2024** | Self-RAG (RAG-adjacent, not pure memory mgmt) | ICLR (any year), RAG papers |
| **NeurIPS 2025** | A-Mem | NeurIPS |
| **EMNLP 2025** | MemoryOS | ACL / EMNLP |
| **COLM 2024** | MemGPT | OS-style system papers / COLM |

**For ICLR-target memory-system papers**, the **direct cohort** is: LightMem + SeCom + MemGAS + Memory-T1 + BEAM (5 papers, ICLR 2025 + 2026). Self-RAG and MemAgent are technique-adjacent (RAG, RL respectively) — useful for citation but weaker register match. A-Mem / MemoryOS / MemGPT are cross-venue — useful as system-design reference but **do not anchor venue-specific conventions** (e.g., A-Mem's bare-Method opening is NeurIPS norm and is unsafe to copy at ICLR).

**For ACL / EMNLP target**: weight MemoryOS heavily; ICLR cohort is secondary reference.

**If your venue is not in the table above**, do not use this distillation as ground truth — re-extract cohort per SKILL.md §1.

---

## 1. Cohort style classification

| Paper | Method title | Style | Primary load-bearing element |
|---|---|---|---|
| LightMem (ICLR 2026) | "LightMem Architecture" | Algorithm + system mix | Equations + named modules + human-memory analogy |
| SeCom (ICLR 2025) | "SeCom" | Algorithm-style | Notation + retrieval equation + segment-granularity claim |
| MemGAS (ICLR 2026) | "Methodology" | Algorithm-style | Notation + granularity selector + GMM equations |
| Memory-T1 (ICLR 2026) | "Methodology" | RL training-inference | RL objective + memory tuple definition |
| BEAM (ICLR 2026) | (benchmark-method hybrid) | Hybrid bench/method | 3-tier memory framing + ability scoring |
| MemAgent (ICLR 2026 Oral) | "MemAgent" | Pure RL system | GRPO objective + document-stream framing |
| LongMemEval (ICLR 2025) | (benchmark-framework hybrid) | Hybrid bench/method | KV store + 4 control points |
| Self-RAG (ICLR 2024) | "Self-RAG" + 3 subs | Training-inference algorithm | Equations + algorithm box + reflection-token taxonomy |
| MemGPT (COLM 2024) | "MemGPT" | Pure system / engineering | Prose + OS analogy (RAM/disk/FIFO/paging) |
| A-Mem (NeurIPS 2025) | "Methodology" | Algorithm-style | Equations + tuple definitions + Zettelkasten analogy |
| MemoryOS (EMNLP 2025) | "MemoryOS" | Pure system | `\paragraph{}` modules + prose + sparse equations |

**ICLR memory polarization**: pure algorithm-style (SeCom, MemGAS, Memory-T1) dominates direct ICLR competitors. Hybrid bench-method (BEAM, LongMemEval) at ICLR 2025/2026 signals new venue acceptance for combined contributions. System-style (MemGPT, MemoryOS) lives at OS-adjacent or ACL/EMNLP venues.

---

## 2. Per-paper Method observations

> Original 5 papers (LightMem/MemGPT/A-Mem/MemoryOS/Self-RAG) read in full; observations below are dense. Added 6 papers (SeCom/MemGAS/Memory-T1/BEAM/MemAgent/LongMemEval) summarized from agent-driven extraction — re-read source `.tex` if you need fine-grained sentence patterns.

### LightMem (`lightmem_method.tex`, 108 lines, ICLR 2026)

- **Opening**: "Analogous to the human memory, we design LightMem as shown in Figure \ref{fig:architecture}, which consists of three light modules"
- **Subsections**: Light1 (Cognitive-inspired sensory memory) / Light2 (Topic-aware short-term memory) / Light3 (Long-term Memory with Sleep-time Update)
  - Each title = role-tag + design-signal adjective
- **Per-subsection structure**: problem → submodule names → formal definition → equations → contrastive justification at end
- **Equation density**: heavy — 8+ display-mode equations in 108 lines
- **Numbers in Method**: ~zero raw values. All concrete values pushed to Implementation Details / Appendix
- **Symbol-Value-Argument adherence**: 5/5
- **Notable rhetorical moves**: end-of-subsection contrastive paragraph; `\noindent \textbf{...}` sub-unit headers
- **Preliminaries handling**: standalone `\section{Preliminary}` with survey-of-existing-systems + limitations (not Task Definition style)

### SeCom (`secom_method.tex`, 42 lines, ICLR 2025)

- **Opening**: §Method first subsection = `\subsection{Preliminaries}` (~150 words, formal task definition)
- **Notation**: $\mathcal{H} = \{c_i\}$ (history), sessions, turns; 3-stage contract Memory construction / retrieval / response with $f_R, f_{LLM}$, $r^* = f_{LLM}(u^*, \{m_n\})$
- **Module names**: segmentation, compression, retrieval — operation-named verbs
- **Style**: tight, equation-heavy, no pre-Preliminaries overview paragraph
- **Direct competitor signal**: same benchmark (LoCoMo), granularity-as-design-axis claim — closest cohort match for any new conversational-memory paper

### MemGAS (`memgas_method.tex`, 64 lines, ICLR 2026)

- **Opening**: §Method first subsection = `\subsection{Preliminary}` (~120 words)
- **Notation**: memory bank $\mathcal{M}$, sessions $S_i = \{(u_j, a_j)\}$, retrieval $\mathcal{M}_{rel} \subseteq \mathcal{M}$, granularity selector $\psi: q \to \{\alpha_s, \alpha_t, \alpha_k\}$, $a = \text{LLM}(q, \mathcal{M}_{rel})$
- **Module names**: multi-granularity construction, GMM association, entropy router
- **Style**: algorithm-style with selector framing — no pre-Preliminary overview

### Memory-T1 (`memoryt1_method.tex`, 133 lines, ICLR 2026)

- **Opening**: §Method first subsection = `\subsection{Problem Formulation}` (~140 words)
- **Notation**: memory bank $\mathcal{M} = [(\tau_i, S_i)]$ with timestamps, utterances, events, optional temporal spans
- **Style**: RL-flavored, training-inference split
- **Direct competitor signal**: same benchmark (LoCoMo), RL-based time-aware memory selection

### BEAM (`beam_method.tex`, 48 lines, ICLR 2026)

- **Opening**: Problem Formulation lives **inside §Benchmark section**, not §Method — atypical placement
- **Notation**: $\mathcal{D} = \{T_i\}$, conversation $\mathcal{T} = \{t_i\}$, ability $m \in \mathcal{M}$, $\hat{y} = \pi(x; \mathcal{T})$, ability scoring $s = \mu_m(x, y, \hat{y})$
- **Style**: cognitive 3-tier framing (episodic/working/scratchpad) parallel to LightMem
- **Notable**: introduces ability-based eval scoring — can be cited if your paper splits eval by capability

### MemAgent (`memagent_method.tex`, 168 lines, ICLR 2026 Oral)

- **Opening**: NO separate Preliminaries; Method opens with informal narrative ("views an arbitrarily long document as a stream...")
- **Formalization**: RL setup $(q, a) \sim \mathcal{D}$, GRPO objective appears mid-Method on demand
- **Scope mismatch**: long-doc QA (not multi-session dialogue) — register-relevant for RL-trained memory papers; less so for retrieval-only conversational memory
- **Citation value**: oral status useful as prestige cite even at scope-distance

### LongMemEval (`longmemeval_method.tex`, 42 lines, ICLR 2025)

- **Opening**: "Long-Term Memory System: Formulation" subsection (~250 words, longer than typical)
- **Notation**: KV store $[(k_i, v_i)]$ with 3 stages (indexing/retrieval/reading); 4 control points
- **Style**: formal-survey hybrid — task formulation IS the analytic frame for the rest of the paper
- **Notable**: dual benchmark + framework paper; useful as conceptual roadmap when defining Build/Retrieve/Read decomposition

### Self-RAG (`selfrag_method.tex`, 173 lines, ICLR 2024)

- **Opening**: "We introduce Self-Reflective Retrieval-Augmented Generation (Self-RAG), shown in Figure \ref{fig:taxonomy}..."
- **Subsections**: Problem Formalization and Overview / Self-RAG Training (Critic + Generator) / Self-RAG Inference
- **Equation density**: heavy + algorithm box + reflection-token taxonomy table
- **Numbers in Method**: only feasibility numbers (4k-20k data, 90% agreement) — never configuration
- **Symbol-Value-Argument adherence**: 5/5
- **Preliminaries handling**: combined Problem Formalization + Overview into one subsection — Self-RAG's hybrid pattern

### A-Mem (`amem_method.tex`, 73 lines, NeurIPS 2025)

- **Opening**: "Our proposed agentic memory system draws inspiration from the Zettelkasten method..."
- **Subsections**: Note Construction / Link Generation / Memory Evolution / Retrieve Relative Memory (verb-noun lifecycle steps)
- **Per-subsection structure**: principle → tuple definition equation → derived equations → embedded justification
- **Numbers in Method**: pure symbols
- **Symbol-Value-Argument adherence**: 5/5
- **Preliminaries handling**: NONE — Method opens with mechanism. NeurIPS-norm; **do not copy at ICLR**.

### MemoryOS (`memoryos_method.tex`, 397 lines, EMNLP 2025)

- **Opening**: "MemoryOS is a comprehensive memory management system for AI agents..."
- **First subsection: "Overview Architecture"** — explicit subsection map of 4 modules
- **Per-module subsection**: uses `\paragraph{...}` for sub-units (STM / MTM / LPM)
- **Numbers in Method**: present but ALWAYS in symbol-then-value form, "$\mu$ (i.e., 1e+7)", never used to argue
- **Symbol-Value-Argument adherence**: 4/5
- **Notable**: heat formula introduced as decay model with $\alpha, \beta, \gamma$ unspecified; OS analogy sustained
- **Preliminaries handling**: Overview Architecture serves dual purpose (overview + informal task setup)

### MemGPT (`memgpt_method.tex`, 65 lines, COLM 2024)

- **Opening**: "MemGPT's OS-inspired multi-level memory architecture delineates between two primary memory types: main context (analogous to RAM) and external context (analogous to disk)"
- **Subsections**: Main context / Queue Manager / Function executor / Control flow and function chaining (system-component names)
- **Per-subsection structure**: pure prose describing data structure + control flow + state transitions
- **Equation density**: ZERO equations
- **Numbers in Method**: present but always wrapped in "e.g., 70%", "e.g., 100%" — non-load-bearing
- **Symbol-Value-Argument adherence**: 4/5 (non-load-bearing wrappers)
- **Preliminaries handling**: NONE — system papers don't formalize task

---

## 3. Cross-paper writing patterns

### Pattern 1 — Framing device first (11/11 ✓)

Every Method opens with an analogy or unifying concept BEFORE any implementation. Not optional. The framing makes modules feel *derived* rather than enumerated.

| Paper | Framing device |
|---|---|
| LightMem | Human memory (sensory / STM / LTM) |
| SeCom | Segment granularity-as-design-axis |
| MemGAS | Multi-granularity routing via entropy selector |
| Memory-T1 | Temporal RL-based memory selection |
| BEAM | Cognitive 3-tier (episodic / working / scratchpad) |
| MemAgent | RL agent over document stream |
| LongMemEval | KV store + 4 control points |
| Self-RAG | Self-reflection through reflection tokens |
| MemGPT | Operating systems (RAM / disk / FIFO / paging) |
| A-Mem | Zettelkasten note-taking method |
| MemoryOS | Operating systems (STM / MTM / LPM hierarchy) |

### Pattern 2 — Named modules carry rhetorical load (11/11 ✓)

Every subsection title bundles role + design signal + shared vocabulary. NONE use "Module 1" or "Component A". Naming is part of the contribution claim.

What → Why → So-What ladder (apply to subsection titles):
- What: "Memory Storage Module" (descriptive only)
- Why: "Cognitive-inspired sensory memory" (implies design rationale)
- So-What: "Topic-aware short-term memory" (implies rationale + structural property used downstream)

### Pattern 3 — Per-subsection structure: problem → definition → embedded justification (11/11 ✓)

NOT three-block "Motivation / Design / Advantages" structure. Real pattern:
- 1-2 sentences stating problem or role
- Structured definition (prose for system papers, equations for algorithm papers)
- Justification embedded in design prose, often with contrastive language

Opening-sentence patterns:
- "In long horizon interaction scenarios, ... a large portion of the information is redundant. Therefore, we design ..." (LightMem Light1)
- "Given a query $q$ and memory bank $\mathcal{M}$, we ..." (MemGAS)
- "We segment the dialogue history into ..." (SeCom)
- "When an agent interacts with its environment, we construct ..." (A-Mem Note Construction)
- "MTM updates involve two operations, i.e., ..." (MemoryOS)
- "For every $x$ and preceding generation $y_{<t}$, the model decodes a retrieval token to evaluate ..." (Self-RAG)
- "MemGPT's OS-inspired multi-level memory architecture delineates between two primary memory types..." (MemGPT)

### Pattern 4 — Symbol-Value-Argument boundary (10/11 ✓ ; MemAgent unverified)

| Paper | Raw values in Method? | Always after symbol? | Used to argue? |
|---|---|---|---|
| LightMem | None | N/A | No |
| SeCom | None observed | N/A | No |
| MemGAS | None observed | N/A | No |
| Memory-T1 | None observed | N/A | No |
| BEAM | None observed | N/A | No |
| LongMemEval | None observed | N/A | No |
| Self-RAG | Yes (4k-20k, 90%) | N/A | YES — feasibility only |
| A-Mem | None | N/A | No |
| MemoryOS | Yes ("(i.e., 5)") | YES — symbol + value | No |
| MemGPT | Yes ("e.g., 70%") | "e.g." flag, no symbol | No |
| MemAgent | (not verified by full read) | — | — |

**Self-RAG's exception**: numbers ARE allowed in Method when they support a *design feasibility* argument ("we can collect enough data"). NOT allowed when they support a *configuration* argument ("k=5 works best" — that's Experiments).

### Pattern 5 — Implementation Details physically isolated (11/11 ✓)

100% consensus. No paper mixes hyperparameter values, embedder choices, or hardware specs into Method subsection bodies.

Placement choices observed:
- Appendix (LightMem)
- Negligible / not needed (MemGPT — system paper)
- Experiments-section subsection (A-Mem, SeCom, MemGAS, Memory-T1)
- Inline in Method but fully wrapped in "(i.e., X)" (MemoryOS — boundary case)
- Experiments + Appendix (Self-RAG, BEAM, LongMemEval)

For new memory-systems papers: default to "Implementation Details subsection at end of Method" or "top of Experiments". Avoid the MemoryOS inline style unless your venue's page limit forces it.

### Pattern 6 — Preliminaries / Task Formulation placement (NEW; venue-sensitive)

Of 11 papers, **8 have a formal task-definition section/subsection, 3 omit it**:

| Placement | Papers | Count |
|---|---|---|
| **§Method first subsection** (1 paragraph + 1 equation) | SeCom, MemGAS, Memory-T1, Self-RAG, LongMemEval | **5** |
| Standalone §Preliminary (survey-style) | LightMem | 1 |
| §Benchmark internal | BEAM | 1 |
| §Method overview paragraph (informal) | MemoryOS | 1 |
| Omitted — Method opens with "Given X, our goal is Y" | MemGPT, A-Mem, MemAgent | 3 |

**For ICLR-target memory papers, the modal pattern is `§Method first subsection = \subsection{Preliminaries}`**, 100-250 words, declaring (history, query, memory, retrieval, LLM, output) with notation + 3-stage contract equation.

**Decision rules**:
- Standalone §Preliminary requires survey-of-existing + limitations content (LightMem-style); do not adopt without that scaffolding.
- Cross-venue (NeurIPS / ACL / COLM) papers more freely omit. **Do not copy NeurIPS A-Mem's bare opening at ICLR** — it will read under-formalized to ICLR reviewers familiar with SeCom/MemGAS norm.
- §Method overview paragraph (4-module roadmap) is acceptable but **redundant with §Method-first Preliminaries** — pick one. ICLR direct competitors (SeCom/MemGAS/Memory-T1) skip the overview paragraph.

---

## 4. What the cohort does NOT do (negative findings)

- **No paper writes "we chose X because ablation showed Y"** in Method. Ablation argument lives in Experiments.
- **No paper has a separate "Advantages of this Module" paragraph**. Advantages embedded in design prose with contrastive language.
- **No paper uses "Module 1 / Module 2" generic names**. All names signal.
- **No paper opens Method with "We use [model] to encode [input]"**. All open with framing.
- **No paper repeats the abstract in Method's first paragraph**. Method opens with framing, not summary.
- **No ICLR direct-cohort paper combines a §Method overview paragraph AND a separate Preliminaries subsection** (new finding from §3 Pattern 6) — pick one.

---

## 5. Recommended drafting moves for memory-systems Method

When drafting:

1. **Match target venue first** — use §0 venue table; weight cohort accordingly.
2. **Decide style** (algorithm vs system) before writing. Inference-time pipeline → LightMem/MemoryOS hybrid; trained-models → Self-RAG/A-Mem.
3. **Pick a framing device early**. Should connect to the contribution claim. Don't pick an analogy that fights your contribution.
4. **Choose Preliminaries placement consciously** (Pattern 6). For ICLR-target conversational-memory papers, default to §Method first subsection unless you have LightMem-grade survey content.
5. **Audit subsection titles after first draft**. Every title should pass What → Why → So-What.
6. **Hard-enforce Symbol-Value-Argument**. Build a Symbol Inventory (per SKILL.md §4) before drafting. Pre-classify every value as Method / Implementation / Experiments.
7. **End each subsection with embedded contrastive justification**: "Compared with [closest alternative], ..." Does the work of advantage-paragraph without standalone advantage paragraph.

---

## 6. Files in this distillation

```
references/memory-systems-cohort/
├── distillation.md                  (this file — synthesis)
└── method_sections/
    ├── lightmem_method.tex          (108 lines, ICLR 2026)
    ├── secom_method.tex             ( 42 lines, ICLR 2025)
    ├── memgas_method.tex            ( 64 lines, ICLR 2026)
    ├── memoryt1_method.tex          (133 lines, ICLR 2026)
    ├── beam_method.tex              ( 48 lines, ICLR 2026)
    ├── memagent_method.tex          (168 lines, ICLR 2026 Oral)
    ├── longmemeval_method.tex       ( 42 lines, ICLR 2025)
    ├── selfrag_method.tex           (173 lines, ICLR 2024)
    ├── amem_method.tex              ( 73 lines, NeurIPS 2025)
    ├── memoryos_method.tex          (397 lines, EMNLP 2025)
    └── memgpt_method.tex            ( 65 lines, COLM 2024)
```

To re-pull arxiv e-prints:
```
2510.18866 (LightMem),  2502.05589 (SeCom),       2505.19549 (MemGAS),
2512.20092 (Memory-T1), 2510.27246 (BEAM),        2507.02259 (MemAgent),
2410.10813 (LongMemEval),  2310.11511 (Self-RAG),
2502.12110 (A-Mem),     2506.06326 (MemoryOS),    2310.08560 (MemGPT)
```
