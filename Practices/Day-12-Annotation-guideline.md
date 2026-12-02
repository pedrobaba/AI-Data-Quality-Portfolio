# Day 12 – Annotation Guidelines, Ambiguity and Edge Cases: Practical Exercises

## Purpose

This document records my practical exercises and assessment results for Day 12 of the AI Data Quality and Evaluation curriculum.

## Exercise 1 – Guided practice

### Question 1

**Input:** "The delivery was excellent, but the item was broken."

Correct label: Mixed

Reason: The sentence contains a positive opinion about delivery and a negative opinion about the item.

### Question 2

**Input:** "That restaurant is wicked!"

Correct action: Check guidelines and context; escalate if unresolved.

Reason: "Wicked" can have different meanings depending on context.

### Question 3

**Scenario:** Two annotation instructions contradict each other.

Correct action: Follow a documented priority rule if available. Otherwise, escalate.

**Guided practice score: 3/3 (100%)**

## Exercise 2 – Graded assessment

| Question | Skill assessed | Correct decision |
|---|---|---|
| 1 | Mixed sentiment | Use Mixed |
| 2 | Ambiguous slang | Check context and guidelines; escalate if unresolved |
| 3 | Conflicting instructions | Document and escalate when no priority rule exists |
| 4 | Insufficient context | Use the approved unclear-context procedure or escalate |
| 5 | Annotation quality review | Correct the label to Mixed using the clear guideline |

**Graded assessment score: 10/10 (100%)**

## Exercise 3 – Knowledge checkpoint

| Question | Skill assessed | Correct decision |
|---|---|---|
| 1 | Ambiguous sentiment | Check guidelines and context; escalate if unresolved |
| 2 | Rule priority | Follow the documented higher-priority rule |
| 3 | Missing context | Use the approved unclear-context procedure or escalate |

**Knowledge checkpoint score: 6/6 (100%)**

## Overall Day 12 assessment

| Assessment | Marks |
|---|---:|
| Guided practice | 3/3 |
| Graded assessment | 10/10 |
| Knowledge checkpoint | 6/6 |
| **Total** | **19/19** |

**Overall percentage: 100%**

**Outcome: PASSED**

## Skills demonstrated

- Applying annotation guidelines.
- Recognising ambiguous text.
- Identifying edge cases.
- Handling incomplete context.
- Resolving conflicts using documented priorities.
- Identifying annotation errors.
- Escalating unresolved cases.
- Explaining annotation decisions.

## Practical QA scenario

**Scenario:** An annotator labels this sentence as Positive:

"The delivery was late, but the product was excellent."

The project guideline states that messages containing both positive and negative opinions must be labelled Mixed.

**Expected result:** Mixed

**Actual result:** Positive

**Issue:** Incorrect sentiment classification.

**QA action:** Flag the annotation, provide the guideline as evidence, and correct the label according to the approved workflow.

## Key lesson

A good AI data annotator must not only know how to label data. They must understand when a decision is supported by the guidelines, when an annotation is incorrect, and when a reviewer needs to clarify the rules.

**Day 12 completed.**
