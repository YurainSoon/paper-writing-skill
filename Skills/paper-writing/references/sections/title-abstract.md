# Title and Abstract

Written last (Stage 3 step 6), as compression of Final Introduction. See `../workflow.md` for why.

## Title

- **Specific over clever.** A reader scanning ACL Anthology should know what your paper does from the title alone.
- **One named contribution.** If your method has a name (e.g., HEMLP, MemGPT, MemoryOS), put it in the title.
- **Avoid empty modifiers.** "Novel", "Efficient", "Robust" in titles → usually deletable.
- **Length.** 8-15 words. Acronym + colon + descriptor is a safe pattern: `HEMLP: Hierarchical Episodic Memory with Lazy Profile Construction`.

Pattern check:
- ❌ "A Novel Method for Memory Retrieval"
- ❌ "Efficient and Robust Approaches to Conversational Memory"
- ✅ "HEMLP: Episodic Memory with Path-Aware Retrieval"
- ✅ "Memory Retrieval Improves with Hierarchical Episodic Indexing"

## Abstract — rhetorical moves

A 6-8 sentence abstract has this structure (Widom abstract rules + ML/NLP cohort):

1. **Problem statement** (1 sentence). What practical situation are we in? Not background ("LLMs are powerful") but stakes ("Long-context dialogue agents lose factual consistency over multi-session interactions").
2. **Gap** (1 sentence). What does existing work fail to do? Structural limitation, not "more experiments needed".
3. **Approach** (1-2 sentences). Name the method. Describe it at the level of mechanism, not implementation.
4. **Results** (1-2 sentences). Headline number(s) on the headline benchmark. Beat the strongest baseline. State the comparison explicitly.
5. **Implication / takeaway** (optional, 1 sentence). What this enables / why it matters.

Total: 150-250 words for ACL/NAACL/EMNLP; 200-300 for ICLR/NeurIPS/ICML.

## Abstract — pre-writing template

Fill before drafting:

```
1. Problem (≤25 words):          _______________________
2. Gap in prior work (≤20):      _______________________
3. Method name + 1-sentence:     _______________________
4. Headline benchmark + number:  _______________________
5. Beat baseline X by (number):  _______________________
6. Implication (optional):       _______________________
```

If any line is "TBD", you are not ready to write Abstract. Go back to Final Intro.

## Sentence skeletons

**Problem**
- "[Task / setting] requires [specific capability]."
- "[Domain] systems must [property], but [observable failure]."

**Gap**
- "Existing approaches [class] [structural limitation]."
- "Prior work on X focuses on [scope], leaving [adjacent problem] unaddressed."

**Approach**
- "We introduce [Name], a [type] that [key mechanism]."
- "[Name] integrates [component A] and [component B] to [outcome]."

**Results**
- "On [benchmark], [Name] achieves [number], outperforming the strongest baseline [B] by [delta]."
- "[Name] improves [metric] by [delta] over [B] on [benchmark] while [secondary property]."

**Implication**
- "These results suggest [broader claim about the problem class]."

## Self-check

- [ ] No backstory paragraph. First sentence is problem, not "LLMs have shown remarkable progress…".
- [ ] No verbatim sentence from later in the paper (Widom: "material in the abstract should not be repeated later word for word").
- [ ] Method named.
- [ ] At least one specific number from Experiments.
- [ ] The strongest baseline named (not "previous work").
- [ ] No definition of NLP / DL / LLM / Transformer.
- [ ] No hedging ("we believe", "we hope", "we suggest").
- [ ] No generic adjective from `../style.md` forbidden list.
- [ ] Within venue word limit (check submission system, not the template).
- [ ] Reader-test: ask someone outside your subarea to summarize what the paper does in one sentence. If they can't, rewrite.
- [ ] Cohort check: abstract length and density match your cohort norms.
