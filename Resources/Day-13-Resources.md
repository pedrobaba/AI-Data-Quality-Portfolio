# Day 13 – Learning Resources

## Topic
Gold Labels and Inter-Annotator Agreement

The following resources support further study of annotation quality, agreement measurement and evaluation.

### 1. Cohen's Kappa

**Scikit-learn – Cohen's Kappa**

https://scikit-learn.org/stable/modules/generated/sklearn.metrics.cohen_kappa_score.html

Useful for understanding and calculating Cohen's Kappa using Python.

### 2. Classification metrics

**Scikit-learn – Model Evaluation**

https://scikit-learn.org/stable/modules/model_evaluation.html

Provides explanations and practical examples of evaluation metrics.

### 3. Data annotation and datasets

**Hugging Face – Datasets Documentation**

https://huggingface.co/docs/datasets/

Useful for understanding datasets, data processing and working with labelled examples.

### 4. Evaluation workflows

**Hugging Face – Evaluate Documentation**

https://huggingface.co/docs/evaluate/

Introduces evaluation tools and metrics that can support quality measurement.

### 5. Annotation and data quality

**NIST – AI Risk Management Framework**

https://www.nist.gov/itl/ai-risk-management-framework

Provides a broader framework for understanding AI quality, risk management and trustworthy AI practices.

## Recommended study activities

1. Practise calculating percentage agreement with 10, 20 and 100 examples.
2. Explore Cohen's Kappa using the Scikit-learn documentation.
3. Create a small dataset containing gold labels and two annotators' predictions.
4. Compare annotator agreement against gold-label accuracy.
5. Record disagreements and explain how a QA reviewer should resolve them.

## Key learning reminder

Percentage agreement measures consistency. Cohen's Kappa accounts for chance agreement. Gold-label accuracy measures how closely annotations match approved reference labels.

These measurements provide different information and should not be treated as interchangeable.
