# Day 10: Sentiment and Intent Annotation

## 1. Introduction

Sentiment and intent annotation are important tasks in AI data annotation. They help AI systems understand both how a person feels and what the person wants to achieve through their message.

Although sentiment and intent often appear together, they represent different types of information.

## 2. Sentiment Annotation

Sentiment identifies the emotional tone or opinion expressed in a piece of text.

Common sentiment labels include:

| Label | Meaning | Example |
|---|---|---|
| Positive | Satisfaction, happiness or approval | "I love this product." |
| Negative | Dissatisfaction, frustration or criticism | "The service was terrible." |
| Neutral | No clear positive or negative opinion | "My order arrived yesterday." |
| Mixed | Both positive and negative opinions | "The food was good, but the service was slow." |

### Important considerations

- Evaluate the complete message.
- Do not rely on individual keywords.
- Consider the surrounding context.
- Recognise mixed opinions when both positive and negative feelings are present.
- Identify sarcasm where project guidelines permit contextual interpretation.

## 3. Intent Annotation

Intent identifies what a person wants to achieve through their message.

Common intent categories include:

| Intent | Meaning |
|---|---|
| Information enquiry | Requesting information |
| Purchase enquiry | Asking about buying a product |
| Refund request | Asking for money to be returned |
| Cancellation | Requesting cancellation of a service or order |
| Complaint | Reporting dissatisfaction |
| Technical assistance | Requesting help with a technical problem |
| Delivery tracking | Asking about the location or arrival of an order |
| Account management | Requesting changes to account information |
| Discount enquiry | Asking about available discounts |
| Warranty enquiry | Asking about warranty coverage |

## 4. Difference Between Sentiment and Intent

Sentiment describes how the customer feels.

Intent describes what the customer wants to accomplish.

Example:

"I am disappointed with the delay. Please tell me when my package will arrive."

- Sentiment: Negative
- Intent: Delivery tracking

A message can express positive sentiment while requesting information, or negative sentiment while requesting a refund.

## 5. Handling Ambiguous Messages

Some messages require additional interpretation.

Examples:

**Sarcasm:**

"Wonderful! My internet stopped working again."

Likely sentiment: Negative.

**Mixed sentiment:**

"The laptop looks beautiful, but the battery is disappointing."

Sentiment: Mixed.

**Unclear intent:**

"That was something else!"

The annotator should use the project guidelines and available context. If the meaning remains unclear, escalate according to the annotation procedure.

## 6. Annotation Workflow

1. Read the entire message.
2. Identify the emotional tone.
3. Assign the appropriate sentiment label.
4. Identify the customer's main objective.
5. Assign the appropriate intent label.
6. Check both labels against the annotation guidelines.
7. Escalate unresolved ambiguity.

## 7. Quality Assurance Checklist

Before submitting an annotation:

- [ ] Did I read the complete message?
- [ ] Did I distinguish sentiment from intent?
- [ ] Did I consider both positive and negative opinions?
- [ ] Did I interpret sarcasm using context where permitted?
- [ ] Does the intent represent what the customer actually wants?
- [ ] Did I follow the project-specific annotation guidelines?
- [ ] Did I escalate unresolved ambiguity?

## 8. Key Takeaways

- Sentiment and intent are separate annotation dimensions.
- Positive, negative, neutral and mixed are common sentiment labels.
- Intent identifies the customer's objective.
- Context is important when handling sarcasm and ambiguous messages.
- Annotation decisions should follow documented guidelines rather than personal assumptions.

## 9. Practical Relevance to QA

Sentiment and intent annotation are similar to structured QA classification.

A QA tester identifies expected behaviour, compares actual behaviour and records evidence. An annotator identifies the meaning of a message and applies the correct label according to defined criteria.

Both activities require consistency, evidence-based decisions and clear documentation.
