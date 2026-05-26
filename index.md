# ANALYSIS OF CONGRESSIONAL VOTING RECORDS DATASET USING DIFFERENT DATA MINING TECHNIQUES

## INTRODUCTION
This project focuses on the Congressional Voting Records dataset, which contains voting information for members of the US House of Representatives on a set of key legislative issues.
Data Mining Techniques allow to discovery of hidden patterns.
The aim of the project is to analyze the relationship between voting behavior and party affiliation.
It provides both descriptive (what happened) and predictive (what will happen) analysis.

## RELATED WORK
This project applies the CRISP-DM methodology to the dataset.
The main objectives of this project consist in applying and compare multiple data mining techniques and extracting meaningful insights about voting behavior and political polarization.
Different data mining techniques have been applied:
- decision trees
- rule-based classification
- association rules
- clustering
  
## DATA UNDERSTANDING
The original dataset contained:
- 435 instances
- 2 classes (democrat / republican)
- Moderate class imbalance (61% vs 39%)
- 16 voting attributes
- Categorical attributes
- Presence of Missing values
- Binary voting values (“yes” / “no”) with additional missing entries
- Supervised Dataset (each record is associated with a known class)

## DATA PREPARATION
### MISSION VALUES TREATMENT
Missing values replaced with the most frequent value (mode) computed over the dataset.
This choice was motivated by the intention to use the same dataset across all techniques (in fact different techniques treat missing values in different ways).

### FEATURE SELECTION
2 attributes removed (*immigration* and *water-project-cost-sharing*) due to their information gain close to 0.
The aim of this choice was to reduce the noise and focusing on the most informative attributes.
![Attributes removed](images/InfGain.png)

## MODELING
### DECISION TREE
Application of the decision tree classifier (J48, Weka’s implementation of the C4.5 algorithm) to the dataset with the 10-fold
cross-validation).
Split condition → Binary split (two partitions only).
Criterio for the best split → The C4.5 algorithm is based on a top-down greedy strategy (locally chooses the best split).
It is based on the gain ratio (Information gain/Split Information).
Stop splitting a node when all its records belong to the same class.
The metrics for model evaluation are accuracy , precision and recall.

### RULE-BASED CLASSIFIER
Application of a rule-based classifier using JRip, Weka’s implementation of the RIPPER algorithm.
The model consists in building a set of If - then rules explicitly designed to predict a target class.
The aim was to identify whether a small set of rules could consistently lead to specific class outcomes while remaining easy to interpret.
Metrics for evaluation are accuracy, precision and recall.

### ASSOCIATION RULES
Application of Association Rules using Apriori algorithm.
Minimum support (minsup) of 0.55 (a combination of elements have to happen at least 55% of times).
Confidence threshold (minconf) of 0.9 (in 90% of the cases, when if is true, so then is true).

### CLUSTERING
Application of Clustering using K-Means.
The aim was to investigate whether voting behavior naturally forms distinct groups without explicitly using party affiliation as a guiding attribute.
The k-means algorithm was applied using two clusters, corresponding to the expected number of political group.
K-means was applied to categorical voting data (even if usually is used for numerical attributes).
Party affiliation was excluded from the clustering process and used only for post-hoc interpretation of the results.
Use of purity as an external measures for clustering validation.

## RESULTS
### DECISION TREE
![Decision Tree](images/DecisionTree.png)
5 internal decision nodes and 6 leaves nodes.
physician-fee-freeze as root (strong polarization on this topic, representatives who voted “no” are almost exclusively
classified as Democrats).
Other attributes, synfuels-corporation-cutback, mx -missile and adoption-of-the-budget-resolution appear in deeper levels of the tree to refine the classification in more ambiguous cases.
Overall accuracy of 96.32%, (419 instances out of 435 correctly classified).
For democrats both precision and recall are 0.97.
For Republicans, precision and recall are slightly lower but still very high, both equal to 0.952.

### RULE-BASED CLASSIFIER
The resulting model consists of only two rules:
If *physician-fee-freeze* = yes, then Class = Republican. Otherwise, Class = Democrat.
Strong ideological polarization associated with this specific vote.
Accuracy of 95.63% (416 instances out of 435 correctly classified).
For Democrats recall is 0.959 (nearly all Democratic representatives are correctly identified).
For Republicans recall is 0.952

### ASSOCIATION RULES
Some strong rules revealing co-occurence have been identified:
*aid-to-nicaraguan-contras* = yes 257 -> *export-administration-act-south-africa* = yes 254     conf (0.99) lift:(1.15)
This rule highlights a ideological coherence between votes and don’t explicitly involve party affiliation.
Representatives supporting one foreign policy measure are extremely likely to support others as well.
*physician-fee-freeze* = no 258 -> Class = democrat 253     conf (0.98) lift:(1.6)
This rule instead highlights a link between vote and party affiliation.
In 98% of the cases who vote no to *physician-fee-freeze* are Democrats.

### CLUSTERING
Two clusters produced containing 53% and 47% of the instances, respectively (with training set).
This distribution differs from the original class distribution, where Democratic representatives account for approximately
61% of the dataset.
Two clusters both containing 50% of the instances and a purity of 86,67% (with Classes to cluster evaluation).
Probably presence of moderate or atypical voting behavior, where some representatives vote in a manner more aligned with the opposing ideological group.
The fact that clustering does not reproduce the original class distribution exactly highlights that clustering captures
behavioral similarity, not institutional affiliation.

## CONCLUSIONS
This project demonstrates that data mining techniques can effectively model and explain political voting behavior.
Supervised classifiers achieved high predictive performance, showing that party affiliation is strongly reflected in voting
patterns.
These analyses highlighted that an individual's political affiliation can be predicted by considering only a few attributes, in some cases even just one is sufficient.
Overall, the results confirm the usefulness of data mining for political analysis and suggest that even relatively simple
models can provide meaningful insights into complex political processes.
