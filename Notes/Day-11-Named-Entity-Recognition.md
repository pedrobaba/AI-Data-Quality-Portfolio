# Day 11 – Named Entity Recognition (NER)

## Learning objectives

By the end of this lesson, I learned how to:

- Explain Named Entity Recognition (NER).
- Identify entities in sentences and assign appropriate labels.
- Recognise PERSON, LOCATION, ORGANIZATION, DATE, TIME, MONEY, and PRODUCT.
- Identify complete entity boundaries without including unnecessary surrounding words.
- Distinguish organizations from locations.
- Detect missing entities in an annotation.
- Review annotation quality using a QA approach.

## 1. What is Named Entity Recognition?

Named Entity Recognition is a Natural Language Processing (NLP) task that identifies named entities in text and classifies them into predefined categories.

An entity is a meaningful item such as a person's name, place, organization, date, time, monetary amount, or product.

### Example

Sentence:

> Sogo travelled from Osogbo to Lagos on Monday to attend a meeting at Microsoft.

| Entity | Label |
|---|---|
| Sogo | PERSON |
| Osogbo | LOCATION |
| Lagos | LOCATION |
| Monday | DATE |
| Microsoft | ORGANIZATION |

## 2. Common NER labels

| Label | Meaning | Example |
|---|---|---|
| PERSON | A person's name | Amaka |
| LOCATION | A geographical place | Abuja |
| ORGANIZATION | A company or institution | Microsoft |
| DATE | A calendar date or day | 20 October 2026 |
| TIME | A time of day | 10:30 AM |
| MONEY | A monetary amount | ₦250,000 |
| PRODUCT | A named product | iPhone 17 |

The exact label set may differ between annotation projects. Always follow the project's annotation guidelines.

## 3. Entity boundaries

Entity boundaries determine exactly which words belong to an entity.

Example:

> Tunde travelled to the University of Ibadan yesterday.

Correct:
- Tunde = PERSON
- University of Ibadan = ORGANIZATION

Incorrect:
- to the University of Ibadan = ORGANIZATION

Do not include prepositions such as "to", "from", or "in" unless the annotation guidelines specifically require them.

## 4. Organizations versus locations

Some names can be ambiguous without context.

Example:

> Jordan met representatives of Apple in California.

- Jordan = PERSON
- Apple = ORGANIZATION
- California = LOCATION

Example:

> The Central Bank of Nigeria opened a new office in Abeokuta.

- The Central Bank of Nigeria = ORGANIZATION
- Abeokuta = LOCATION

Capture the complete organization name.

## 5. Dates, times and money

Example:

> The company paid ₦425,000 on 18 November 2026 at 9:30 AM.

- ₦425,000 = MONEY
- 18 November 2026 = DATE
- 9:30 AM = TIME

Remember:
- A calendar date is DATE.
- A clock time is TIME.
- A currency amount is MONEY.
- "Noon" is generally a TIME expression, while "Friday" is a DATE expression. Follow the project's specific label definitions.

## 6. Missing entities

An annotation is incomplete when valid entities in the sentence are left out.

Example:

> Ngozi bought a Samsung Galaxy phone in Enugu for ₦320,000 on Monday.

Complete annotation:
- Ngozi = PERSON
- Samsung Galaxy = PRODUCT
- Enugu = LOCATION
- ₦320,000 = MONEY
- Monday = DATE

A reviewer must check the entire sentence, not only the entities already highlighted.

## 7. Common NER errors

1. Including prepositions in entity boundaries.
2. Confusing an organization with a location.
3. Confusing DATE with TIME.
4. Assigning the wrong entity label.
5. Missing valid entities.
6. Guessing when context is insufficient.
7. Failing to capture the full organization or product name.

## 8. NER annotation quality checklist

- [ ] Every identifiable entity has been reviewed.
- [ ] Entity boundaries are complete and accurate.
- [ ] Each entity has the correct label.
- [ ] Organization names are not incorrectly labelled as locations.
- [ ] Dates and times are distinguished correctly.
- [ ] Monetary amounts are labelled MONEY.
- [ ] Product names are captured when required.
- [ ] No valid entity has been omitted.
- [ ] Unclear cases are checked against guidelines or escalated.

## 9. Connection to software QA

NER annotation can be evaluated like a software test.

| QA concept | NER equivalent |
|---|---|
| Test input | Original sentence |
| Expected result | Correct entities and labels |
| Actual result | Annotated entities |
| Defect | Wrong, missing, or incomplete entity |
| QA review | Checking labels and boundaries |
| Escalation | Reporting unresolved ambiguity |

### Example defect report

**Title:** Incorrect entity boundary in location annotation

**Input:** "I travelled to Lagos yesterday."

**Expected:** Lagos = LOCATION

**Actual:** to Lagos = LOCATION

**Defect:** The annotation incorrectly includes the preposition "to".

**Impact:** Inconsistent entity boundaries can reduce annotation quality and affect downstream NLP model performance.

## 10. Day 11 key takeaway

Accurate NER requires more than recognising names. A good annotator must identify every relevant entity, capture its exact boundary, apply the correct label, and follow annotation guidelines consistently.
