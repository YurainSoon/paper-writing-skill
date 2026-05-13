# Conclusion

Written in Stage 3 step 7 (last). Often the shortest section (≤half page for most ACL/ICLR submissions).

## Rhetorical moves

A 3-paragraph (or 3-sentence-group) structure:

1. **Restate the contribution** (different wording from Abstract / Intro). Two sentences max. Lead with what the paper *showed*, not what it *proposed*.
2. **Implications** (1-2 sentences). What does this enable? What does it suggest about the broader problem class?
3. **Future work** (1-2 sentences). Mark territory. As Widom notes: "Part of the value of a paper is showing how the work sets new research directions. Mark your territory by noting active follow-up work, and acknowledge that researchers may cite your future work section — consider it a compliment."

For venues requiring a separate **Limitations** section (ACL/EMNLP): keep Conclusion short and put limitations there. For venues without a required Limitations section (ICLR/NeurIPS): you can fold limitations into the Implications paragraph if relevant.

## What NOT to put in Conclusion

- ❌ Verbatim repetition of Abstract or Intro Move 5b. Different wording, same content.
- ❌ A new claim not supported by the paper.
- ❌ A list of every experiment ("In Section 4 we showed X, in Section 5 we showed Y …"). Reviewers don't reread the paper from Conclusion.
- ❌ "We hope this work inspires …" — hedge / sentiment that doesn't say anything.
- ❌ Padding to fill page limit (see `../compression.md`).

## Sentence skeletons

**Restate**
- "We presented [Name], a [type] that [headline mechanism], and showed it [headline result] on [benchmarks]."
- "This work demonstrates that [structural finding about the problem]."

**Implications**
- "[Name] suggests that [broader claim about the problem class]."
- "These results indicate [Name]'s approach generalizes to [adjacent task / setting]."

**Future work**
- "Two directions are open: (i) [specific direction], and (ii) [specific direction]."
- "We are currently extending [Name] to [target setting]."

## Self-check

- [ ] One sentence summarizing what the paper *showed* (not what it proposed).
- [ ] Headline number(s) match Intro and Abstract.
- [ ] At least one future-work direction is specific (not "explore X further").
- [ ] No verbatim sentence from Abstract.
- [ ] No new claim introduced.
- [ ] Length matches cohort norms (typically ≤200 words for ACL, ≤300 for ICLR/NeurIPS).
