# Day 13 – Gold Labels and Inter-Annotator Agreement

## Learning objectives

By the end of this lesson, I learned how to:

- Explain gold labels and their purpose.
- Understand how trusted reference labels are created.
- Explain inter-annotator agreement (IAA).
- Calculate percentage agreement.
- Understand Cohen's Kappa and chance agreement.
- Distinguish annotator agreement from annotation correctness.
- Explain adjudication and the role of QA reviewers.

## 1. Gold labels

A gold label is an approved reference annotation used to evaluate the quality of annotations produced by annotators.

Gold labels act as trusted answer keys for annotation tasks.

### Example

Customer message:

"The delivery arrived late, but the product was excellent."

| Annotator | Label |
|---|---|
| Gold label | Mixed |
| Annotator A | Mixed |
| Annotator B | Negative |
| Annotator C | Mixed |

Annotators A and C agree with the gold label. Annotator B does not.

Gold labels help teams identify incorrect annotations, evaluate annotator performance and maintain consistent datasets.

## 2. Creating gold labels

A typical gold-label creation process involves:

1. Preparing clear annotation guidelines.
2. Selecting representative examples.
3. Having multiple annotators label examples independently.
4. Comparing their annotations.
5. Reviewing disagreements through adjudication.
6. Approving final reference labels.
7. Updating labels when guidelines or task requirements change.

Gold labels should be supported by documented rules and evidence, not personal preference alone.

## 3. Inter-annotator agreement (IAA)

Inter-annotator agreement measures how consistently two or more annotators label the same data.

### Percentage agreement

Formula:

Percentage Agreement = (Number of agreements / Total examples) × 100

Example:

Two annotators agree on 90 out of 100 examples.

Percentage Agreement = (90 / 100) × 100 = 90%.

This indicates that the annotators assigned the same labels to 90% of the examples.

## 4. Agreement versus correctness

Agreement and correctness are different concepts.

- Inter-annotator agreement measures consistency between annotators.
- Gold-label accuracy measures how often annotations match approved reference labels.

Two annotators can agree with each other and still be wrong if their shared label contradicts the approved gold label.

High agreement does not automatically prove high annotation quality.

## 5. Agreement measurements

### Percentage agreement

The proportion of examples on which annotators assign the same label.

### Cohen's Kappa

Cohen's Kappa measures agreement between two annotators while accounting for agreement expected by chance.

Formula:

κ = (Po - Pe) / (1 - Pe)

Where:
- Po = observed agreement.
- Pe = expected agreement by chance.

### Fleiss' Kappa

Fleiss' Kappa is a related agreement measure that can be used when assessing multiple annotators assigning categorical labels.

## 6. Adjudication

Adjudication is the process of reviewing annotation disagreements and deciding the appropriate final label.

A QA reviewer should:

1. Review the disputed example.
2. Check the annotation guidelines.
3. Examine relevant context.
4. Compare the evidence supporting each proposed label.
5. Apply the documented rules.
6. Escalate unresolved ambiguity.
7. Document the final decision and its reason.

A majority vote should not automatically replace guideline-based review.

## 7. Common causes of disagreement

- Unclear annotation guidelines.
- Ambiguous words and expressions.
- Sarcasm and slang.
- Missing context.
- Different interpretations of label definitions.
- Inconsistent application of annotation rules.

## 8. QA review checklist

- [ ] Are annotation guidelines clear?
- [ ] Are the labels correctly defined?
- [ ] Were annotators given the same task instructions?
- [ ] Are disagreements identified and documented?
- [ ] Are gold labels supported by evidence?
- [ ] Are unresolved cases escalated?
- [ ] Are final decisions recorded consistently?

## Key takeaway

Gold labels provide approved reference answers, while inter-annotator agreement measures consistency between annotators. A reliable QA process needs both consistency checks and correctness checks.
