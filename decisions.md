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

## EDA Findings

Raw Price Distribution: The price variable is heavily right-skewed, with most games concentrated at lower prices and small number of very expensive games, being the outliers. A log transformation was applied to reduce skewness before modelling it.

Log Price Distribution: Applying a log transformation reduced the impact of extreme prices, hence making the values more spread out and the distribution easier for the models to handle.

Positive Review Ratio: Most games have high review ratios. A threshold of 0.80 was selected to define a well-recieved game as it represents strong reception while maintaining a balanced class distribution.

Release Year Distribution: Most games in the filtered dataset were released between 2016 and 2025. I kept release year as a feature because game reception may vary across different periods of Steam's growth.