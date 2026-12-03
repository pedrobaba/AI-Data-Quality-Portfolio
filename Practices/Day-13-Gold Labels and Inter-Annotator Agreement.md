# Day 13 – Gold Labels and Inter-Annotator Agreement Practical Exercises

## Exercise 1: Identifying gold labels

Customer message:

"The delivery arrived late, but the product was excellent."

| Annotator | Label |
|---|---|
| Gold label | Mixed |
| Annotator A | Mixed |
| Annotator B | Negative |
| Annotator C | Mixed |

**Correct decision:** Annotators A and C match the gold label. Annotator B does not.

**Lesson:** Gold labels are approved reference answers used to assess annotation correctness.

## Exercise 2: Percentage agreement

Two annotators agree on 18 out of 20 examples.

Calculation:

(18 / 20) × 100 = 90%

**Result:** 90% agreement.

## Exercise 3: Understanding Cohen's Kappa

**Question:** What does Cohen's Kappa account for?

**Answer:** Agreement expected by chance.

**Lesson:** Percentage agreement does not account for chance agreement. Cohen's Kappa provides an adjusted agreement measurement.

## Exercise 4: Handling unclear guidelines

**Scenario:** Two annotators repeatedly disagree about the meaning of slang expressions because the guidelines do not define them.

**Recommended QA action:**

1. Identify the unclear guideline.
2. Collect examples of the disputed expressions.
3. Request clarification from the appropriate reviewer or project lead.
4. Add clear examples to the guidelines.
5. Reassess affected annotations where necessary.

**Lesson:** Do not blame annotators for unclear instructions. Improve the guidelines and document the decision.

## Exercise 5: Gold-label accuracy

An annotator matches the approved gold label on 95 out of 100 examples.

Calculation:

(95 / 100) × 100 = 95%

**Result:** 95% gold-label accuracy.

## Exercise 6: Agreement does not guarantee correctness

**Scenario:** Annotators agree on 98% of examples, but several agreed labels contradict the approved gold labels.

**Correct QA conclusion:** Agreement is high, but gold-label accuracy must be investigated.

**Lesson:** Consistency between annotators does not automatically establish correctness.

## Day 13 assessment record

| Assessment | Score |
|---|---:|
| Guided practice | 3/3 |
| Graded assessment | 8/10 |
| Knowledge checkpoint | 3/3 |
| Final practical assessment | 8/10 |
| **Total** | **22/26 (84.6%)** |

## Areas for improvement

1. Remember that Cohen's Kappa accounts for agreement expected by chance.
2. Practise percentage calculations.
3. Distinguish percentage agreement from gold-label accuracy.
4. Continue using evidence and guidelines when resolving annotation disagreements.

## Professional QA application

As a QA reviewer, I should not accept annotations simply because multiple annotators selected the same label. I should compare the annotations against approved reference labels, examine disagreements, follow annotation guidelines and document decisions.
