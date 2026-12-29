# Steam Game Reception Prediction

Machine learning project investigating whether launch-time information can predict whether a Steam game is well received.

# Project Overview

This machine learning project investigates whether information related with a Steam game's release can predict whether the game would be well received by the players.

A game is classified as well recieved if at least 80% of its user reviews are positive.

The project compares traditional machine learning models and a neural network to investigate predictive performance using game metadata.

## Dataset
The project uses the Steam Games Dataset provided
by FronkonGames through Kaggle.

- Original observations: 154,221
- Original features: 46
- Minimum review threshold: 50
- Observations after filtering: 30,562
- Final predictive features: 65

Games with fewer than 50 reviews were excluded to
reduce the influence of very small review samples.

## Models
- Decision Tree
- Random Forest
- SVM
- Neural Network

## Final Model

The tuned Random Forest was selected as the primary
model for final evaluation.

### Final Test Results

| Metric | Score |

Accuracy | 0.6833 
Precision | 0.6832
Recall | 0.7964 
F1-score | 0.7354 
ROC-AUC | 0.7529 

The model was evaluated on 6,113 test observations.

## Key Findings 

- Release year was the most influential feature in the permutation importance analysis.

- Genre and category information improved Random Forest performance in ablation experiments.

- Removing release year reduced ROC-AUC from 0.7327 to 0.7087

- Chronological validation produced a ROC-AUC of 0.7004

- The model showed more difficulty identifying games that were not well received.

## Limitations

- The dataset is not a verified historical snapshot
of each game's launch information.

- Some metadata may have changed after release.

- Genre and category frequency filtering was performed
before the train/test split, and the test set was
examined during preliminary experimentation.

## Project Structure

- `data/` - Dataset files
- `notebooks/` - Exploratory analysis and modelling
- `figures/` - Generated visualisations
- `src/` - Supporting project code
- `decisions.md` - Methodological decisions and findings
- `requirements.txt` - Python dependencies

## Tech used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Conclusion

The results suggest that game metadata contains
useful information for predicting player reception.

The selected Random Forest achieved a test ROC-AUC
of 0.7529, although classification errors and
weaker chronological validation performance indicate
limitations in its predictive reliability.
