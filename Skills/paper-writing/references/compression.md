# Compression — The Seven Operations

Source: SNL-UCSB `author_profile/compression_patterns.md`. Run in Stage 4 of the pipeline (SKILL.md Section 1), after all sections are drafted, before submission.

**Target**: 30-50% character reduction from first draft. If you compress below 30%, the first draft was already tight (rare); if you compress above 50%, the first draft was bloated — flag for framing review, not just compression.

**Rule**: do NOT pad to fill page limits. A 7-page paper at a 9-page venue with all evidence intact beats a 9-page paper with padding.

## Run in order

### 1. Sentence shortening

Remove subordinate clauses, redundant qualifiers, throat-clearing.

- Before: "We argue that a data-driven approach to this problem can potentially offer significantly better trade-offs than rule-based methods that have been used historically."
- After: "Data-driven methods outperform rule-based baselines by 13× on latency."

### 2. Paragraph merging

If two paragraphs make the same point with different examples, keep the strongest one.

> "One well-chosen example is stronger than three adequate ones."

### 3. Generic adjective removal

Delete "significant / novel / robust / comprehensive / state-of-the-art / promising / impressive / substantial / powerful". Replace with a number or a specific mechanism.

- Before: "We propose a novel and robust framework that achieves significant improvements."
- After: "Our framework reduces error by 13× and maintains accuracy under three distribution shifts."

### 4. Tutorial deletion

Cut explanations your venue's audience already knows. If you're explaining what self-attention is to an ACL audience, delete it.

> "If the venue's reviewers already know it, it doesn't belong."

Common deletion candidates in ML/NLP papers:
- Definition of Transformer / attention / softmax.
- "RAG augments LLMs with external knowledge" — your reviewers know.
- Background on the benchmark you're using if it's a standard one.
- Restating Method in Experiments setup.

### 5. Claim-first conversion

Rewrite buried-claim paragraphs to lead with the conclusion.

- Before: "We ran experiments on three datasets. The first dataset … The second … In summary, our method outperformed all baselines."
- After: "Our method outperforms all baselines on three datasets. [Then evidence.]"

Apply also to headings:
- Before: "Experimental Results"
- After: "HEMLP outperforms cohort baselines by 1.96 macro-F1"

### 6. Takeaway insertion / extraction (Evaluation)

For each experiment cluster, ensure 1-2 sentences synthesize what the numbers mean — either as a separate paragraph or as the lead sentence of the result paragraph. The reader should be able to skip to your takeaway and still understand your evidence.

> "The reader doesn't need every number — they need the PATTERN."

In ML/NLP papers this is usually the lead sentence, not a separate "Takeaway:" paragraph. Cohort-check first.

### 7. Figure / table promotion

If a paragraph contains more than 3 numbers in a comparison structure ("X gets 70%, Y gets 65%, Z gets 60%, …"), move it into a table. Keep the prose to: claim + reference to table + one synthesizing sentence.

Inverse rule: if a table has only 2 rows × 2 columns, it's faster in prose. Don't make a table to look quantitative.

## After compression

Re-run the per-section checklist (in `sections/<section>.md`). Compression sometimes breaks claim-evidence alignment by deleting a transition the next paragraph relied on, or by removing a Method symbol that Experiments still references.

Also re-run SKILL.md Section 7 pitfall check — overly aggressive compression sometimes drops the limitations / negative-results acknowledgments, which reviewers flag.
