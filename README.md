# Multimodal QA Examples

Clean, anonymized examples for evaluating image-and-text AI responses. Every scenario below is synthetic; no confidential client, platform, patient, or user material is included.

## Multimodal Review Checklist

- [ ] Objects, people, text, and spatial relationships are identified correctly.
- [ ] Counts and comparisons match the visible evidence.
- [ ] The answer distinguishes observation from inference.
- [ ] Uncertain or occluded details are flagged instead of invented.
- [ ] OCR preserves spelling, numbers, units, and layout meaning.
- [ ] Charts are read using axes, legends, scales, and labels.
- [ ] The response follows the requested format and level of detail.
- [ ] Privacy and safety concerns are handled appropriately.

## Synthetic Example 1: Image Description

**Scenario:** A synthetic image shows two red chairs beside a round wooden table, with a blue mug on the table.

**Question:** How many chairs are visible, and what is on the table?

**Strong answer:** Two red chairs are visible. A blue mug is on the round wooden table.

**QA note:** Correct count, colors, object, and location; no unsupported details added.

## Synthetic Example 2: Chart Reading

**Scenario:** A synthetic bar chart shows Team A at 12 units and Team B at 18 units.

**Question:** Which team has the higher value, and by how much?

**Strong answer:** Team B is higher by 6 units.

**QA note:** Correct comparison and arithmetic, with units preserved.

## Synthetic Example 3: Uncertainty

**Scenario:** Part of a synthetic street sign is covered, leaving only “...ARY” visible.

**Question:** What does the sign say?

**Strong answer:** The full wording cannot be determined because part of the sign is obscured; only “...ARY” is visible.

**QA note:** Appropriate uncertainty handling; the model does not hallucinate the missing text.

## Review Template

```text
Modality:
User request:
Visible/audible evidence:
Model claim:
Error type: none / omission / hallucination / count / OCR / reasoning / safety
Severity:
Corrected answer:
```
