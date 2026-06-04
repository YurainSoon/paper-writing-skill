# Style — Cross-Section Conventions for ML/NLP Papers

Sources: Shwartz (NLP-specific), Widom (general micro), SNL-UCSB (voice rules), ML/NLP cohort conventions.

This file collects style rules that apply across every section. Section-specific rhetorical moves are in `sections/<section>.md`.

## Sentence-level

- **Mean ~20 words per sentence; cap at ~40.** Split anything longer. Hard-to-parse is not the same as sophisticated.
- **No hedging.** "We show" not "we believe / we argue / we suggest / we believe to show". Reserve hedge verbs for the Limitations section only.
- **Forward claim, not defensive negation.** Especially after reviews, do not frame the method by denying bad interpretations: "not merely a heuristic", "does not simply concatenate", "is not ad hoc", "unlike X, we do not …". Start from what the method is: "We model X as Y", "The method decomposes X into Y and Z", "This design preserves A while reducing B". Use "unlike / not" only after the positive mechanism is clear and the contrast is technically necessary.
- **Active voice.** "We compute X" not "X is computed".
- **Tense.** Present for method ("we extract embeddings"); past for completed procedure ("we trained on …"). Mixing within a paragraph is OK; mixing within a clause is not.
- **No throat-clearing.** Strike sentences that don't advance the argument:
  - ❌ "In this section, we describe …"
  - ❌ "As mentioned above …"
  - ❌ "It is worth noting that …"
  - ❌ "Without loss of generality …" (unless you actually need the WLOG argument)
- **No generic adjectives.** Forbidden list: "significant", "novel", "state-of-the-art", "comprehensive", "robust", "substantial", "promising", "impressive", "powerful". Replace with a number or delete. (SNL-UCSB voice rule + Shwartz "no novelty modifiers".)
- **Specific over vague.** "13× faster than BM25" beats "much faster than baselines".
- **Concrete recurring example.** Pick one running example used from Intro through Analysis. The same multi-session dialogue, query, or scenario should reappear at least three times in the paper. (Shwartz)

## Paragraph

- **4-6 sentences per paragraph.** Each paragraph does one function: claim, evidence, or synthesis.
- **Topic sentence first.** First sentence asserts the paragraph's claim. The rest supports.
- **Reverse-outline test.** Extract the first sentence of every paragraph in the section. Do they read as a coherent narrative? If not, the paragraph structure is broken — fix it before sentence-level polish.

## Headings

- **Claims, not topics, where possible.** Prefer "Topic-aware indexing reduces retrieval error 13×" over "Experimental Results". This applies most strongly to **Experiments subsections**, where claim-first headings double as findings.
- **Method subsection headings are usually descriptive**, not claim-first ("Memory Drain", "PPR Re-ranking") — cohort convention. Override only if your cohort uses claim-first Method headings.
- **Capitalization**: Title Case for sections, sentence case for subsections — but follow venue template if it differs.

## Citation and references

- `\citep{x}` for parenthetical (default): "Recent retrievers (Lewis et al., 2020) …"
- `\citet{x}` for in-text: "Lewis et al. (2020) showed …"
- ICML / NeurIPS templates often use plain `\cite{}` — check the venue's `.sty` before assuming `\citep`/`\citet` are defined.
- **Cite the published venue version** (ACL Anthology / OpenReview / proceedings), not the arXiv default. Shwartz: "Verify papers exist in the ACL anthology before citing alternative versions."
- **Cite the work you read.** Don't re-cite from another paper's reference list. If you haven't read it, don't cite it.
- **Bind cite to citing word with `~`**: `Lewis~\citep{x}` and `et al.~\citep{x}` to prevent line breaks before the parenthetical.

## ML/NLP-specific conventions

- **"large language models", lowercase.** Not "Large Language Models" or "LLM" on first mention without expansion. (Shwartz)
- **Don't define NLP / DL / LLM / Transformer / attention** — your venue's audience already knows.
- **Italics for emphasis are forbidden.** Use italics only for defined terms (`\emph{name}`) or quotations. (Widom)
- **Avoid nonreferential "this / that / it".** Replace with "this method / this gap / this observation". (Widom)
- **Avoid `etc.` and `and so on`** unless the remaining items are completely obvious. (Widom)
- **Avoid "for various reasons" / "owing to several factors"** without enumerating. (Widom)
- **`which` vs `that`.** "That" is defining (no comma before); "which" is non-defining (comma before). (Widom)
- **LaTeX quotes**: `` ` `` `` ` `` for opening, `'` `'` for closing — never paste curly quotes from Word.
- **Tables**: use `\toprule / \midrule / \bottomrule` (booktabs). No vertical lines. Bold the winning entry, not the column header. (Shwartz + SNL-UCSB)
- **Numbers**: one decimal place for accuracy / F1 / BLEU; integer for counts; scientific notation only for log-scale ranges.

## Definitions and acronyms

- **Definitions first use only.** Define a term once, then use the term — don't keep re-defining.
- **Acronyms**: full form on first use, acronym in parentheses; thereafter acronym only. Exception: well-known acronyms (RAG, LLM, NLP) may go acronym-first depending on cohort.

## Equations and pseudocode

- **Equations only when referenced later.** If an equation appears once and isn't referred back to, inline it as math.
- **Algorithms (pseudocode)** only when prose is genuinely insufficient. Most ML/NLP method sections do not need an algorithm block; check cohort.

## Cohort-divergent points (check, don't assume)

These vary by venue. Always check what your cohort does before defaulting:

- Bulleted contributions list in Intro (common at ACL; less common at NeurIPS/ICLR).
- Per-experiment "Takeaway:" paragraph (NSDI / SIGCOMM convention; rare in ML/NLP where the lead sentence carries the takeaway).
- Algorithms in the body (common in theory papers; rare in modern ML/NLP applied work).
- Related Work placement (SKILL.md Section 5).
- First-person plural vs passive ("we present" vs "this work presents") — most ML/NLP uses first-person plural.
- Listing dataset / metric / baseline definitions in a separate "Setup" subsection vs inline at Experiments opening.
