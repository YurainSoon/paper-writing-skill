# Experiments

Written in Stage 3 step 3 (after Method, before Related Work). Cohort sensitivity is moderate — Setup conventions vary, but the 6-move skeleton applies broadly across ML/NLP venues.

## Rhetorical moves — 6-move sequence

### Move 1 — Setup / anchoring

Establish reproducibility scaffolding compactly. Labeled paragraphs:

- **Datasets** — name, size, splits, what task. 1-3 sentences.
- **Baselines** — named, with a 1-line characterization each. Cite the paper. State the version / reproduction status (paper-cited vs reproduced).
- **Metrics** — name and what they measure. If venue-standard, no definition needed.
- **Implementation** — if not already in Method's Implementation Details subsection.

Compress ruthlessly. "Just enough for reproducibility, not a technical report." Anything that doesn't change the result interpretation goes to Appendix.

### Move 2 — Main results (head-to-head)

The headline comparison. Your method against named baselines on the headline benchmark.

- **Named baselines**, not "previous work" or "recent methods".
- **Dense table** with one bolded winning row per column.
- **Lead sentence states the claim**: "[Name] outperforms the strongest baseline ([B]) by [delta] [metric] on [benchmark]." Then evidence.

Critical test: if your main results don't directly support a claim from Intro Move 5b, either the claim or the experiment needs to change. No orphan claims, no orphan results.

### Move 3 — Deep dive / disaggregation

Break results down by a meaningful axis: difficulty level, data sub-category, sequence length, model size.

- Show where the method **wins big** AND where it **wins small or loses** — honest disaggregation strengthens the paper, not weakens it (Shwartz, SNL-UCSB).
- Each disaggregation gets a takeaway sentence: who benefits and when.

### Move 4 — Ablations

Each ablation targets **one design choice from Method**. If a Method design choice doesn't have a corresponding ablation, the choice is unjustified.

- **Ablation table format**: full method on top, each row removes / replaces one component.
- **Integrity rule**: if an ablation variant beats the full method, acknowledge and explain it in prose. Reviewers will catch silent omissions and will read them as motivated reporting.

### Move 5 — Analysis / sensitivity / scaling (optional)

Things that aren't claim-defending but are claim-strengthening:

- Hyperparameter sensitivity sweep.
- Scaling curves (data / model / compute).
- Qualitative case studies.
- Error analysis / failure modes.

Each gets a takeaway. The reader should be able to skip to the takeaway and still understand the finding.

### Move 6 — Limitations / robustness / generalization

State explicitly what your evidence does NOT cover:

- Out-of-distribution generalization tests (or stated absence).
- Compute / latency overhead vs baselines.
- Known failure modes from error analysis.
- Domain transfer (if claims generalize).

For ACL / EMNLP, a "Limitations" section is often **required** as a separate top-level section after Conclusion. Check the call.

## Pre-writing template

```
1. Datasets: ____________________________________________
   Why these: ___________________________________________

2. Baselines (named + 1-line each + cited/reproduced status):
   B1: ____________________________________________
   B2: ____________________________________________
   B3: ____________________________________________

3. Metrics: ____________________________________________

4. Main results — headline claim:
   "[Name] achieves [number] on [benchmark], improving over [strongest baseline] by [delta]"
   Maps to Intro contribution #: ___________________

5. Disaggregation axis:
   ______________________________________________________
   Wins big where:        _______________________________
   Wins small / loses where: ____________________________

6. Ablation list — each removes ONE choice from Method:
   Ablation 1: <removed component>  → impact: __________
   Ablation 2: <removed component>  → impact: __________
   Ablation 3: <removed component>  → impact: __________

7. Analyses (optional): ________________________________

8. Limitations (explicit):
   - ___________________________________________________
   - ___________________________________________________
```

## Sentence skeletons

**Setup paragraph openers**
- "**Datasets.** We evaluate on [B1~\citep{x}] and [B2~\citep{y}]."
- "**Baselines.** We compare against [N] baselines spanning [class A], [class B], and [class C]."
- "**Metrics.** We report [metric] for [task], following [reference~\citep{}]."

**Results lead**
- "[Name] outperforms the strongest baseline ([B]) by [delta] [metric] on [benchmark] (Table~\ref{tab:main})."
- "On [benchmark], [Name] achieves [number], [delta] better than [baseline]."

**Disaggregation**
- "Performance varies by [axis]. On [subset], [Name] reaches [number]; on [subset], [number]."
- "[Name] particularly benefits [subset], reflecting [interpretation about Method]."

**Ablation**
- "Removing [component] reduces [metric] by [delta], confirming that [Method claim from Method section]."
- "Replacing [component] with [alternative] yields [outcome], suggesting [interpretation]."

**Limitation**
- "[Name] does not address [scope]. On [test], performance drops to [number]."
- "Our evaluation is limited to [domain]; generalization to [other domain] is left as future work."

## Self-check

**Claim-evidence alignment**
- [ ] Every Intro contribution has at least one Experiments subsection defending it.
- [ ] No Experiments subsection is orphaned (presents results that don't defend a stated claim).
- [ ] Headline number in Move 2 matches Abstract and Intro Move 5b exactly.

**Setup integrity**
- [ ] All baselines named (no generic "previous work").
- [ ] Reproduced vs cited status stated for each baseline.
- [ ] No vendor-leaderboard cherry-picks (see SKILL.md Section 7).
- [ ] Metric definitions cited.
- [ ] Random seeds / number of runs disclosed if results are close.

**Ablations**
- [ ] Each Method design choice has a corresponding ablation row (or stated reason for omission).
- [ ] If any ablation beats the full method, this is addressed in prose, not buried.
- [ ] Ablation table uses the same baseline labels as Main Results.

**Honesty**
- [ ] Disaggregation includes a case where the method does NOT win.
- [ ] Limitations section is explicit and concrete (no "X is left for future work" as a fig leaf).
- [ ] Negative results from completed experiments are reported (Shwartz: "selectively omitting negative findings is unethical").

**Style / cohort**
- [ ] Tables use booktabs, no vertical lines.
- [ ] Bold the winning row, not the column header.
- [ ] Per-experiment takeaway as the lead sentence of each paragraph (or separate Takeaway if cohort uses one).
- [ ] Cohort check: ablation depth and disaggregation axes match cohort norms.
