# Spaceship Titanic: Machine Learning Project

A machine learning project based on Kaggle's Spaceship Titanic competition. It covers exploratory data analysis, feature engineering, missing-value handling, preprocessing, model comparison, neural network experiments, and a leakage-safe HistGradientBoosting classifier.

## Results

- Kaggle public score: **0.80406**
- Best leakage-safe validation accuracy in the project: **81.48%**
- Five-fold cross-validation mean accuracy: **81.19%**

## Project contents

- `spaceship_titanic_complete_project.ipynb`: Complete notebook containing the analysis, experiments, model evaluation, and submission workflow.

## Dataset

The project uses the [Kaggle Spaceship Titanic competition](https://www.kaggle.com/competitions/spaceship-titanic). Download `train.csv` and `test.csv` from Kaggle and update the file paths in the notebook before running it.

## Libraries

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, and TensorFlow.

## Note

The notebook includes exploratory experiments as well as the final leakage-safe modeling workflow. Some exploratory cells compare approaches developed during the project; the leakage-safe pipeline is the more reliable validation baseline.