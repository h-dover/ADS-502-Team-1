# Predicting Airline Passenger Satisfaction Using Classification Models

**ADS-502 Applied Data Mining - Final Team Project**
University of San Diego, M.S. in Applied Data Science

## Project Overview

Airlines compete strongly on customer experience, and satisfied passengers are more likely to fly with the same airline again. In this project, we use the Airline Passenger Satisfaction survey data to:

1. Predict whether a passenger is **satisfied** or **neutral/dissatisfied** from flight details and service ratings.
2. Identify the **service factors that drive satisfaction**, so that an airline knows where to focus its improvements.

## Team Members

| Name | Role |
|---|---|
| Abhisek Barik | Model building, tuning and evaluation; visualizations |
| Heather Dover | Exploratory Data Analysis, report writing (section 4), presentation (slides 5-8) |
| Ikra Jama | Dataset description, outline development, data cleaning and preprocessing, data visualization, and presentation development |
| Kassandra Munoz | Data mining methodology, classification model descriptions, model evaluation and interpretation, report writing (Sections 5 and 6), and notebook documentation |

## Data

- **Source:** [Airline Passenger Satisfaction (Kaggle)](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)
- **Files:** `train.csv` (103,904 passengers) and `test.csv` (25,976 passengers)
- **Target:** `satisfaction` (satisfied vs. neutral or dissatisfied)
- **Predictors:** passenger information (gender, customer type, age), trip information (type of travel, class, flight distance, departure and arrival delays) and 14 service ratings on a 0-5 scale (for example, inflight wifi, online boarding, seat comfort and cleanliness)

The data files are not stored in this repository. See [`data/README.md`](data/README.md) for download instructions.

## Repository Structure

```
airline-passenger-satisfaction/
├── README.md                     <- project overview (this file)
├── requirements.txt              <- Python packages needed to run the notebooks
├── data/
│   └── README.md                 <- how to download train.csv and test.csv
├── notebooks/
│   └── 04_modeling_and_evaluation.ipynb   <- model building, tuning and evaluation
├── reports/
│   └── Modeling_and_Evaluation.pdf        <- PDF export of the modeling notebook
└── figures/                      <- charts used in the report
```

Notebooks from the other project sections (data cleaning, exploratory data analysis and preprocessing) will be added to the `notebooks/` folder with the prefixes `01_`, `02_` and `03_`.

## Methods

- **Preprocessing:** the row index and `id` columns removed, categorical variables encoded, 310 missing arrival delays in the training set (83 in the test set) filled with the training median.
- **Baseline:** always predict "neutral or dissatisfied" (56.1% accuracy).
- **Models:** Logistic Regression, Decision Tree, Random Forest and Gradient Boosting (`HistGradientBoostingClassifier`).
- **Tuning:** grid search with 3-fold stratified cross-validation on the training set, using the F1-score.
- **Evaluation:** accuracy, precision, recall, F1-score and ROC-AUC on the separate test set, confusion matrices, ROC curves and a training vs. test accuracy check for overfitting.
- **Key factors:** permutation importance, random forest feature importance and logistic regression coefficients.

## Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| Baseline (all negative) | 0.561 | - | 0.000 | 0.000 | 0.500 |
| Logistic Regression | 0.871 | 0.869 | 0.833 | 0.850 | 0.926 |
| Decision Tree | 0.952 | 0.957 | 0.933 | 0.945 | 0.985 |
| Random Forest | 0.964 | 0.973 | 0.944 | 0.958 | 0.995 |
| **Gradient Boosting** | **0.965** | **0.976** | **0.943** | **0.959** | **0.996** |

**Gradient Boosting is the best model.** It misclassifies only 914 of the 25,976 test passengers. Random Forest is almost tied, and both clearly beat Logistic Regression, which shows that the relationships between the service ratings and satisfaction are non-linear.

![Model comparison](figures/model_comparison.png)

### Key Factors Driving Satisfaction

1. **Type of travel:** business travelers are much more likely to be satisfied (58.3%) than personal travelers (10.2%).
2. **Online boarding:** satisfaction rises from about 12-14% for ratings of 1-3 to 87.2% for a rating of 5.
3. **Inflight wifi service:** a rating of 5 goes with 99.1% satisfaction, compared with about 25% for ratings of 2-3.
4. **Customer type:** loyal customers are about twice as likely to be satisfied as disloyal customers (47.7% vs. 23.7%).
5. **Travel class:** Business class passengers are far more satisfied (69.4%) than Economy (18.6%) or Economy Plus (24.6%).

![Permutation importance](figures/permutation_importance.png)

**Recommendation:** to improve satisfaction, especially for personal travelers and Economy passengers, the airline should focus first on the digital experience (online boarding and inflight wifi), because these services have the strongest link to satisfaction.

## How to Run

1. Clone this repository:
   ```
   git clone https://github.com/<your-username>/airline-passenger-satisfaction.git
   cd airline-passenger-satisfaction
   ```
2. Install the required packages:
   ```
   pip install -r requirements.txt
   ```
3. Download `train.csv` and `test.csv` from Kaggle and place them in the `data/` folder.
4. Open and run the notebook:
   ```
   jupyter notebook notebooks/04_modeling_and_evaluation.ipynb
   ```
   The notebook takes about 3-4 minutes to run on a normal laptop, mostly for the grid search.

To run it in **Google Colab**, upload the notebook, upload the two CSV files to the session, and change `DATA_PATH` in the first code cell to the folder that holds the files.

## Tools

Python 3, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook
