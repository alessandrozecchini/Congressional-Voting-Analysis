# Congressional Voting Analysis using Data Mining Techniques

This project analyzes the [Congressional Voting Records dataset](https://archive.ics.uci.edu/dataset/105/congressional+voting+records) using multiple data mining techniques in order to investigate the relationship between voting behavior and political party affiliation.

The analysis follows the CRISP-DM methodology and combines both supervised and unsupervised learning approaches.

The project was developed using the **Weka** software environment.

---

## Technologies Used

- Weka
- CRISP-DM Methodology
- Decision Trees (C4.5 / J48)
- Rule-Based Classification (RIPPER / JRip)
- Association Rule Mining (Apriori)
- K-Means Clustering

---

## Table of Contents

- [Introduction](#Introduction)
- [Related Work](#Methodology)
- [Data Understanding](#Data-Understanding)
- [Data Preparation](#Data-Preparation)
- [Modeling](#Modeling)
- [Results](#Results)
- [Conclusions](#Conclusions)

---

## Introduction

The Congressional Voting Records dataset contains voting information for members of the U.S. House of Representatives on a set of key legislative issues.

The objective of this project is to analyze the relationship between voting behavior and political party affiliation using different data mining techniques.

The analysis provides both:
- **Descriptive insights** (understanding voting patterns)
- **Predictive analysis** (predicting party affiliation)

The results show that political affiliation can be predicted with very high accuracy using only a small subset of voting attributes, highlighting strong ideological polarization within the U.S. House of Representatives.

---

## Methodology

The project follows the **CRISP-DM** methodology and compares multiple data mining approaches in order to extract meaningful insights about political voting behavior and polarization.

The following techniques were applied:

- Decision Trees
- Rule-Based Classification
- Association Rules
- Clustering

---

## Data Understanding

The original dataset contains:

- 435 instances
- 2 classes (`Democrat` / `Republican`)
- Moderate class imbalance (61% vs 39%)
- 16 voting attributes
- Categorical attributes
- Missing values
- Binary voting values (`yes` / `no`)
- Supervised class labels

---

## Data Preparation

### Missing Values Treatment

Missing values were replaced using the most frequent value (mode) computed over the dataset.

This choice allowed the same preprocessed dataset to be used consistently across all techniques.

---

### Feature Selection

Two attributes (`immigration` and `water-project-cost-sharing`) were removed due to their very low information gain values.

The objective was to reduce noise and focus only on the most informative attributes.

---

## Modeling

### Decision Tree

A Decision Tree classifier was applied using **J48**, Weka’s implementation of the **C4.5 algorithm**, with **10-fold cross-validation**.

The model uses the **gain ratio** as splitting criterion and was evaluated using:

- Accuracy
- Precision
- Recall

---

### Rule-Based Classification

A rule-based classifier was implemented using **JRip**, Weka’s implementation of the **RIPPER algorithm**.

The objective was to identify whether a small set of interpretable rules could effectively predict political affiliation.

Evaluation metrics included:

- Accuracy
- Recall

---

### Association Rules

Association Rules were generated using the **Apriori algorithm**.

Parameters:
- Minimum support (`minsup`) = 0.55
- Minimum confidence (`minconf`) = 0.90

The objective was to identify strong co-occurrence patterns between voting behaviors.

---

### Clustering

Clustering was performed using the **K-Means algorithm**.

The objective was to investigate whether voting behavior naturally forms distinct groups without explicitly using party affiliation.

Two clusters were generated, corresponding to the expected number of political groups.

Party affiliation was excluded during clustering and used only for post-hoc interpretation.

Cluster quality was evaluated using **purity**.

---

## Results

### Decision Tree

![Decision Tree](images/DecisionTree.png)

The generated tree contains:
- 5 internal decision nodes
- 6 leaf nodes

The attribute `physician-fee-freeze` emerged as the root node, indicating strong ideological polarization around this issue.

Additional attributes such as:
- `synfuels-corporation-cutback`
- `mx-missile`
- `adoption-of-the-budget-resolution`

were used to refine classification in more ambiguous cases.

#### Performance

- Accuracy: **96.32%**
- Correctly classified instances: **419 / 435**

Class-level metrics:
- Democrats → Precision = 0.97, Recall = 0.97
- Republicans → Precision = 0.952, Recall = 0.952

---

### Rule-Based Classification

The resulting model consists of only two rules:

```text
If physician-fee-freeze = yes → Republican
Otherwise → Democrat
```

This result highlights strong ideological polarization associated with this specific vote.

#### Performance

- Accuracy: **95.63%**
- Correctly classified instances: **416 / 435**

Class-level metrics:
- Democrats → Recall = 0.959
- Republicans → Recall = 0.952

---

### Association Rules

Some strong co-occurrence rules were identified.

#### Example 1

```text
aid-to-nicaraguan-contras = yes
→ export-administration-act-south-africa = yes
```

- Confidence = 0.99
- Lift = 1.15
  
This rule highlights ideological coherence across foreign policy votes.

#### Example 2

```text
physician-fee-freeze = no
→ Class = Democrat
```

- Confidence = 0.98
- Lift = 1.60

In 98% of the cases, representatives voting `no` on `physician-fee-freeze` were Democrats.

---

### Clustering

![Clustering](images/Clustering.png)

K-Means produced two clusters containing:

- 53% of instances
- 47% of instances

This distribution differs from the original dataset distribution, where Democrats account for approximately 61% of representatives.

#### Clustering Evaluation

- Two balanced clusters
- Purity = 86.67%

The results suggest the presence of moderate or atypical voting behavior among some representatives.

The analysis also shows that clustering captures **behavioral similarity**, not necessarily institutional affiliation.

---

## Conclusions

This project demonstrates that data mining techniques can effectively model and explain political voting behavior.

Supervised classifiers achieved very high predictive performance, showing that party affiliation is strongly reflected in voting patterns.

The analysis also revealed that political affiliation can often be predicted using only a small subset of voting attributes.

Overall, the results confirm the usefulness of data mining techniques for political analysis and show how even relatively simple models can provide meaningful insights into complex political processes.
