# Project Decisions Log

## Dataset Choice

Dataset:
Steam Games Dataset

Reason:
Large dataset, relevant to gaming, suitable for binary classification.

## Target 

Only games that have at least 50 reviews are included.


A game is classified as well recived if:

positive review ratio >= 0.80

This is because a threshold of 0.80 produces a balanced class distribution (55.3% positive class) while representing a strong player reception

## Dataset Screening Test

Dataset size:
154,221 games

Filter:
Minimum 50 reviews

Rows after filtering:
30,562

Target:
well_received = positive review ratio >= 0.80

Class balance:
55.3% positive class

Baseline:
50.6%

Quick Decision Tree:
61.8% accuracy

Conclusion:
Steam dataset passed screening criteria and will be retained.

## Feature Engineering

Included Features
- Log transformed price
- Release year
- Release month
- Number of supported languages
- Required age
- Achievement count
- Platform support
- Genres
- Categories

Excluded Features
- Positive
- Negative
- Estimated owners
- Peak CCU
- Recommendations
- Average playtime forever
- Average playtime two weeks
- Median playtime forever
- Median playtime two weeks

Reason:
These features are not available at launch and would introduce target leakage.

An is_free feature was added to distinguish free-to-play games from paid games because the log transformation reduces visibility of this distinction.

## EDA Findings

Raw Price Distribution: The price variable is heavily right-skewed, with most games concentrated at lower prices and small number of very expensive games, being the outliers. A log transformation was applied to reduce skewness before modelling it.

Log Price Distribution: Applying a log transformation reduced the impact of extreme prices, hence making the values more spread out and the distribution easier for the models to handle.

Positive Review Ratio: Most games have high review ratios. A threshold of 0.80 was selected to define a well-recieved game as it represents strong reception while maintaining a balanced class distribution.

Release Year Distribution: Most games in the filtered dataset were released between 2016 and 2025. I kept release year as a feature because game reception may vary across different periods of Steam's growth.

Baseline Comparison: Two baselines were considered:

- Random baseline: 50.6%
- Majority-class baseline: 55.3%

The initial decision tree achieved 61.8% accuracy, outperforming both baselines.

Test Set (notes): A preliminary decision tree was evaluated on the test set during screening. No modelling decisions after the screening stage will use test-set performance. Model seelction and tuning will use cross-validation on training set only.

Filtering: Games with less than 50 reviews were removed to reduce noise from poorly reviewed or rarely reviewed titles. Results will apply to games that have at least 50 reviews.

Class Imbalance: Class weighting and SMOTE were not used because the target distribution (55.3% vs 44.7%) showed mild imbalance.

## Baseline Modelling Results

Dummy: 
Accuracy = 0.501 
F1 = 0.548 
AUC = 0.495

Decision Tree
Accuracy = 0.636 
F1 = 0.695
AUC = 0.668

Random Forest 
Accuracy = 0.677
F1 = 0.724
AUC = 0.734

 Random Forest outperformed both the Dummy Classifier and Decision Tree across all metrics.

 Random Forest Tuning

 Randomised hyperparameter search was performed using ROC-AUC as the optimisation metric.

  # Random Forest Tuning

 Best parameters:

 - max_depth = 15
 - max_features = 0.3
 - min_samples_leaf = 6
 - n_estimators = 485

 Best ROC-AUC: 0.735

 The tuned model only marginally improved on the default Random Forest(ROC-AUC = 0.734), suggesting the baseline model already provided near optimal performance.

 # SVM Tuning

 Best Parameters:

 - C = 1.329
 - gamma = 0.071

 Best ROC-AUC: 0.730

 The SVM performed competitively but did not outperform the Random Forest.

 {'accuracy': 0.6810250878334045, 'auc': 0.7367310523986816, 'loss': 0.5959733724594116}

 ## Neural Network Hyperparameter Tuning

Four neural network configurations were evaluated
using different hidden-layer sizes, dropout rates
and learning rates.

### Best Configuration

Experiment 2:
- Hidden neurons: 64
- Dropout: 0.4
- Learning rate: 0.001
- Epochs completed: 38

### Validation Results

Accuracy: 0.6810
ROC-AUC: 0.7391
Loss: 0.5943

### Comparison With Initial Network

Initial AUC: 0.7367
Tuned AUC: 0.7391

The tuned network achieved a small increase in
validation AUC.

### Learning Curve Observations

Training loss decreased consistently throughout training.

Validation loss initially decreased but plateaued
during later epochs.

This suggested possible overfitting, although
early stopping helped limit unnecessary training.

### Conclusion

Experiment 2 was selected based on its validation AUC.

The improvement was small and was observed on a
single validation split, so further evaluation is
needed before drawing broader conclusions.

## Feature-Set Ablation Results

Three progressively larger feature groups were evaluated
using the tuned Random Forest.

Five-fold stratified cross-validation was used.

### Experiment 1: Numeric + Binary

Features: 10
Accuracy: 0.6235
F1: 0.6898
ROC-AUC: 0.6643

### Experiment 2: Numeric + Binary + Genres

Features: 22
Accuracy: 0.6541
F1: 0.7132
ROC-AUC: 0.7087

### Experiment 3: All Features

Features: 65
Accuracy: 0.6758
F1: 0.7278
ROC-AUC: 0.7352

### Findings

Adding genre features increased ROC-AUC from
0.6643 to 0.7087.

Adding category features further increased ROC-AUC
to 0.7352.

The complete feature set improved ROC-AUC by 0.0709
compared with the numerical and binary feature set.

### Conclusion

The experiments suggest that genres and categories
provide additional predictive information beyond
numerical and binary launch metadata.

The complete feature set achieved the strongest
performance across all three metrics.

### Limitations

The same tuned Random Forest configuration was
reused across feature sets.

Hyperparameters were originally selected using
the complete feature set.

Rare genre and category labels were filtered
before the train/test split. This preprocessing
decision should be revisited before final evaluation.

## Error Analysis Results

Cross-validated predictions were generated using
the tuned Random Forest on the training dataset.

### Overall Results

Total predictions: 24,449
Incorrect predictions: 7,927
Error rate: 32.42%
Accuracy: 67.58%

### Near-Threshold Analysis

Games within 0.05 of the 0.80 threshold:
- Games: 5,906
- Error rate: 46.00%

Games further from the threshold:
- Games: 18,543
- Error rate: 28.10%

Difference: 17.90 percentage points.

### Findings

The Random Forest made substantially more errors
for games with review ratios close to 0.80.

The highest error rate occurred in the 0.70–0.80
interval, where approximately 57.34% of predictions
were incorrect.

The results suggest that games approaching the
well-received threshold from below are particularly
challenging to classify.

### Interpretation

The binary target assigns different labels to games
with similar review ratios on opposite sides of 0.80.

This may contribute to classification difficulty,
particularly for borderline games.

### Limitations

The analysis is observational and does not establish
why individual predictions were incorrect.

Error rates for intervals containing very few games
should be interpreted cautiously.

The results were obtained from cross-validated
training predictions rather than the final test set.

## Permutation Feature Importance

Investigate which predictive features contribute most to the tuned
Random Forest's classification performance.

## Release-Year Robustness Test

Investigate whether the Random Forest's predictive performance
depends heavily on release-year information.

## Temporal Robustness Analysis

Investigating whether Random Forest generalises to games released in later years.

Tuned Random Forest was trained on games released up to 2022 and evaluated games released between 2023 and 2025.

The model ended up achieving:

- Accuracy: 0.6955
- F1 Score: 0.7905
- ROC-AUC: 0.7004

The chronological ROC-AUC was lower than the previous random split validation ROC-AUC (0.7327)

The model achieved relatively high recall for well-recieved games (0.87), but substantially lower recall for not-well received games (0.36).

The validation set also contained a higher proportion of well received games (66.05%) than the chronological training set (51.80%).

These findings suggest that the model maintains its predictive ability across release periods, despite its performance being weaker under chronological validation.

The difference cannot be attributed solely to temporal effects because the evaluation datasets and class distributions differ.

## Prediction Distribution Findings

The chronological validation set contained 66.05% well-received games and 33.95% not-well received games.

However, Random Forest predicted 79.29% of games as well as recieved and only 20.71% as not well recieved.

This indicates that the model tended to overpredict positive reception during chronological validation.

The result is consistent with the classification report, where recall was considerably higher for well received games (0.87) than for not well received games (0.36).

Although the model maintained some ability to distinguish between the classes, its performance suggests limitations when identifying games that recieve less favourable reviews.

## Final Model Selection

The tuned Random Forest was selected as the primary model for
final evaluation.

It achieved a cross-validation ROC-AUC of approximately 0.7352,
compared with 0.7302 for the tuned SVM.

Although the tuned neural network achieved a validation ROC-AUC
of 0.7391, this result was obtained using a different validation
procedure and was not directly comparable.

The Random Forest was selected because it demonstrated competitive
predictive performance and had undergone additional feature ablation,
permutation importance, error analysis and temporal robustness testing.

The model's limitations, including reduced performance under
chronological validation and its tendency to overpredict positive
reception, will be considered when interpreting the final results.

## Final Evaluation Findings 

The tuned Random Forest achieved the following results on the test set of 6,113 games:

- Accuracy: 0.6833
- Precision: 0.6832
- Recall: 0.7964
- F1-score: 0.7354
- ROC-AUC: 0.7529

The model showed useful discrimination between well received and not-well received games.

Recall was higher for well received games than for not well received games, indicating that the model was more succesful at idenfiying positive reception.

Final ROC-AUC was higher than the earlier cross validation result of 0.7352 (approximately).

However, the final test results should be interpreted with caution because the test set was examined during preliminary experimentation.

## Final Model Selection

The tuned Random Forest was selected as the primary model for the final evaluation.

The model achieved a cross validation ROC-AUC 0f 0.7352, compared to 0.7302 for the tuned SVM.

Despite the tuned neural network achieving a validation ROC-AUC of 0.7391, it was evaluated using a different validation method and was not directly comparable.

The Random Forest was selected because it demonstrated competitve predictive performance and had undergone feature ablation, permutation importance, error analysis and temporal robustness testing.

## Final Model Evaluation

The selected Random Forest was trained usinf 24,449 observations and evaluated on 6,113 test observations.

Final results:

- Accuracy: 0.6833
- Precision: 0.6832
- Recall: 0.7964
- F1-score: 0.7354
- ROC-AUC: 0.7529

Confusion matrix:

- True negatives: 1,486
- False positives: 1,248
- False negatives: 688
- True positives: 2,691

The model showed useful discrimination between well received and not well received games.

However, as mentioned prior it produced more false positives than false negatives, indicating that it has more difficulty identifying games that were not well received.

## Feature Importance and Robustness

Permutation importance identified release year as the most important feature, followed by log transformed price and then Steam Cloud support.

Removing release year reduced validation ROC-AUC from 0.7327 to 0.7087.

Chronological validation was conducted by training on games released up to 2022 and evaluating on games released between 2023-2025.

Temporal validation results:

- Accuracy: 0.6955
- F1-score: 0.7905
- ROC-AUC: 0.7004

The model demonstrated weaker discrimination under
chronological validation than under random validation.

## Data Quality and Limitations

The final training feature matrix contained no missing values.

All 55 retained genre and category indicators met the
1% frequency threshold in the training data.

No obvious post-release variables were identified by
the feature-name leakage audit.

However, several limitations remain:

- Genre and category frequency filtering was originally
  performed before the train/test split.
- The test set was examined during preliminary analysis.
- The dataset does not guarantee that all recorded metadata
  reflects information available at each game's launch.
- The 50-review minimum restricts the population to which
  the findings are most directly applicable.
- Chronological validation revealed weaker performance
  and a tendency to overpredict positive reception.

These limitations should be acknowledged when interpreting
the project's conclusions.