# Medical Insurance Cost Prediction 🏥💸

[![View on GitHub](https://img.shields.io/badge/GitHub-View_Repository-blue?logo=github)](https://github.com/shahed-dev01/Decision-Tree-Regression)
**Repository:** [https://github.com/shahed-dev01/Decision-Tree-Regression](https://github.com/shahed-dev01/Decision-Tree-Regression)

## Overview
This machine learning project predicts individual medical insurance charges based on personal health and demographic data. It utilizes a **Decision Tree Regression** model built with Scikit-Learn to understand the mathematical relationship between a patient's profile (like age, BMI, and smoking habits) and their expected medical costs.

## Dataset
The dataset contains information on various beneficiaries. 
* **Target Variable (`y`):** `charges` (Continuous numerical value in USD)
* **Features (`X`):**
  * `age`: Age of the primary beneficiary.
  * `sex`: Gender (encoded).
  * `bmi`: Body Mass Index, providing an understanding of body weights that are relatively high or low relative to height.
  * `children`: Number of children covered by health insurance / Number of dependents.
  * `smoker`: Smoking status (1 = Yes, 0 = No).
  * `region`: The beneficiary's residential area in the US (converted into dummy variables: `region_northeast`, `region_northwest`, `region_southeast`, `region_southwest`).

## Tech Stack
* **Language:** Python 3.x
* **Data Manipulation:** Pandas
* **Machine Learning:** Scikit-Learn (`DecisionTreeRegressor`, `train_test_split`, metrics)
* **Data Visualization:** Matplotlib (for plotting the Decision Tree)

## Project Workflow
1. **Data Preprocessing:** Categorical variables (like `region`) were transformed into numerical formats using One-Hot Encoding (`pd.get_dummies()`).
2. **Data Splitting:** The dataset was split into an 80% training set and a 20% testing set to ensure the model could be evaluated on unseen data.
3. **Model Training:** A `DecisionTreeRegressor` was initialized and fitted to the training data.
4. **Evaluation:** The model's performance was measured using Mean Absolute Error (MAE) and the R-squared score.
5. **Visualization:** The underlying logic of the Decision Tree was visualized using Scikit-Learn's `plot_tree` function to interpret how the model makes decisions (e.g., identifying `smoker` status as the primary splitting criteria).
6. **Inference:** The trained model was used to predict the insurance charge for a brand-new, hypothetical user profile.

## Results & Performance
The baseline Decision Tree model achieved the following metrics on the testing set:
* **R-squared ($R^2$) Score:** `0.7345` (The model explains ~73.4% of the variance in insurance charges).
* **Mean Absolute Error (MAE):** `$3346.80` (On average, the model's predictions are off by roughly $3,346).

## How to Run:->
1. Clone this repository:
   ```bash
   git clone [https://github.com/shahed-dev01/Decision-Tree-Regression.git](https://github.com/shahed-dev01/Decision-Tree-Regression.git)
