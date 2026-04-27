# Review Usefulness Prediction with Text Analytics

## Project Overview
This project analyzes app review text and metadata to understand what makes reviews useful and to predict whether a newly posted review is likely to be useful.

The analysis covers three main goals:
- identify how review characteristics (for example review length and rating) relate to helpfulness,
- find linguistic and behavioral patterns that differentiate useful vs less useful reviews,
- build predictive models for usefulness classification.

## Dataset
Data is stored in the `classdata/` folder and includes multiple app review sources such as Skype, WeChat, WhatsApp, Telegram, and IMO.

## Methods Used
- data cleaning and feature engineering
- time-adjusted thumbs-up handling
- VADER sentiment analysis
- TF-IDF keyword extraction
- supervised modeling and model comparison

## Modeling Results
The notebook compares three models:
- Logistic Regression
- Random Forest
- Gradient Boosting

Reported performance summary from the notebook:
- Gradient Boosting: Accuracy `0.7601`, ROC-AUC `0.8400` (best)
- Random Forest: Accuracy `0.7475`, ROC-AUC `0.8230`
- Logistic Regression: Accuracy `0.7313`, ROC-AUC `0.8063`

## Repository Contents
- `group1_project_code.ipynb`: Main analysis and modeling notebook
- `classdata/`: Review datasets used for the project
- `Project Report.pdf`: Final written report
- `Text Analytics Presentation.pptx`: Presentation file (kept locally; excluded from git due GitHub file-size limit)

## How to Run
1. Open `group1_project_code.ipynb` in Jupyter or VS Code.
2. Ensure the `classdata/` folder is present at the project root.
3. Install required libraries used in the notebook (pandas, numpy, scikit-learn, nltk, matplotlib/seaborn, etc.).
4. Run cells in order.
