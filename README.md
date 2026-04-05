# HW3 - Disparate Impact Audit on COMPAS

## Purpose of the Analysis
This project conducts a fairness audit on two classification models built from the cleaned COMPAS dataset: logistic regression and gradient-boosted tree. The analysis evaluates disparity by race, sex, and intersectional subgroups using AIR, ME, SMD, FPR, and FNR.

## Python Libraries Used
- pandas
- numpy
- matplotlib
- statsmodels
- scikit-learn
- solas-ai-disparity

## Instructions for Reproducing the Results
1. Open the Jupyter Notebook file.
2. Install the required Python libraries if needed.
3. Run the notebook from top to bottom.
4. The notebook will load the cleaned COMPAS dataset, train the models, compute fairness metrics, generate plots, and produce the compliance memo.
