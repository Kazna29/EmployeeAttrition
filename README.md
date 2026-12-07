# Attrition Sense: A Real-Time HR Attrition Explainable System

An interactive **Streamlit** dashboard that analyses HR data, predicts which employees are at risk of leaving, and **explains each prediction** using SHAP. HR teams can also simulate retention actions (for example, a pay rise) and see how an employee's attrition risk changes.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Tech Stack](#tech-stack)
4. [How It Works](#how-it-works)
5. [Expected Input Data](#expected-input-data)
6. [Project Structure](#project-structure)
7. [Installation and Usage](#installation-and-usage)
8. [Dashboard Walkthrough](#dashboard-walkthrough)
9. [Limitations and Future Work](#limitations-and-future-work)
---

## Project Overview

Employee attrition is costly, and most prediction models only output a score without saying *why*. Attrition Sense combines:

- **Descriptive analytics:** KPI cards, filters and 3D visualisations of the workforce.
- **Predictive analytics:** a Random Forest classifier trained on the uploaded data.
- **Explainable AI:** SHAP waterfall plots and plain-language driver breakdowns for each employee.
- **Prescriptive analytics:** a what-if simulator and rule-based recommendations for HR action.

The app works with an uploaded CSV and detects the important columns (attrition, salary, department, gender, age, employee ID) automatically, so it is not tied to a single dataset layout.

## Key Features

- **CSV upload:** no pre-trained model files are needed. The model is trained on the uploaded data when the file is loaded.
- **Automatic column detection** for attrition status, salary/income, department, gender, age and employee ID.
- **Date feature engineering:** columns with `date`, `dob` or `birth` in the name are parsed. A hire date produces `TenureDays` and a date of birth produces `CalculatedAge`.
- **Global sidebar filters** by Department and Gender.
- **KPI cards:** total headcount, attrition rate, average monthly pay, average employee age.
- **3D Talent Attrition Mapping:** an interactive 3D scatter plot of salary, tenure and age, coloured by attrition.
- **Key Attrition Drivers:** top 10 feature importances from the Random Forest.
- **Individual Retention Simulator:**
  - Select any employee by ID.
  - Adjust their salary with a slider and change other categorical or low-cardinality features with dropdowns.
  - See the original vs. simulated **risk score** and the change between them.
- **SHAP waterfall plot** showing how each feature pushes the prediction up or down.
- **Decision Factor Breakdown:** the top 3 risk drivers with rule-based recommendations (compensation review, workload and work-life balance, travel/distance, or a targeted management intervention).
- **Intervention status** message showing whether the simulated change lowers or raises attrition risk.

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3 |
| Web app | Streamlit |
| Data handling | pandas, NumPy |
| Machine learning | scikit-learn (`RandomForestClassifier`, `LabelEncoder`, `train_test_split`) |
| Explainability | SHAP |
| Visualisation | Plotly Express, Matplotlib |

## How It Works

1. **Upload:** the user uploads an HR CSV. Fully empty columns are dropped.
2. **Preprocessing:** date columns are converted and engineered into tenure and age features.
3. **Column detection:** columns are matched by keywords, for example `attrition`, `left`, `turnover`, `exit`, `termd` or `employmentstatus` for the target.
4. **Target creation:** values such as `yes`, `1`, `true`, `left`, `terminated` and `voluntarily terminated` are treated as attrition (1). Everything else is 0.
5. **Feature preparation:** ID, name, surname, email, zip and date columns are removed. Text columns are label-encoded, and missing numeric values are filled with 0.
6. **Model training:** an 80/20 stratified train-test split is made and a `RandomForestClassifier` (100 trees, `class_weight="balanced"`, `random_state=42`) is trained.
7. **Explanation:** SHAP computes the contribution of each feature to the selected employee's risk score.
8. **Simulation:** edited feature values are passed back into the model to compare the new risk score with the original.

## Expected Input Data

A CSV with one row per employee and a column showing whether the employee left. Common examples are the IBM HR Analytics dataset and similar HR datasets.

For best results the file should include:

| Purpose | Example column names |
|---|---|
| Attrition (target) | `Attrition`, `Left`, `Turnover`, `Exit`, `Termd`, `EmploymentStatus` |
| Employee identifier | `EmployeeNumber`, `EmpID`, `Employee Code` |
| Salary | `MonthlyIncome`, `Salary`, `Pay` |
| Department (optional filter) | `Department`, `Dept` |
| Gender (optional filter) | `Gender`, `Sex` |
| Age / dates (optional) | `Age`, `DOB`, `DateofHire` |

## Project Structure

```text
├── app.py                  # Main application script (e.g., Streamlit, Flask, or FastAPI)
├── attrition_model.pkl     # Trained machine learning model for predicting employee attrition
├── clean_hr_data.csv       # Preprocessed and cleaned HR dataset used for training/testing
├── encoders.pkl            # Saved encoders (e.g., OneHotEncoder, LabelEncoder) for preprocessing categorical data
├── model_features.pkl      # Saved list or dictionary of feature names used during model training
└── README.md
```

## Installation and Usage

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd AttritionSense
   ```
2. **Create and activate a virtual environment (optional)**
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```
3. **Install dependencies**
   ```bash
   pip install streamlit pandas numpy plotly scikit-learn shap matplotlib
   ```
4. **Run the app**
   ```bash
   streamlit run app.py
   ```
5. Open the local URL shown in the terminal (usually `http://localhost:8501`) and upload your HR CSV.

## Dashboard Walkthrough

1. **Upload HR Data (CSV).**
2. **Use the sidebar filters** to focus on departments or genders.
3. **Read the KPI cards** for a quick workforce summary.
4. **Explore the 3D mapping** to see where attrition clusters by pay, tenure and age.
5. **Check Key Attrition Drivers** to see which features the model relies on most.
6. **Pick an employee in the Retention Simulator**, change salary or other features, and watch the risk score and SHAP explanation update.
7. **Read the decision factors and recommendations** to decide what HR action to take.

## Limitations and Future Work

- The model is **retrained every time** a file is uploaded or the page reruns. Caching it with `st.cache_resource` would make the app faster.
- The train-test split is created, but **test-set metrics** (accuracy, precision, recall, F1, ROC-AUC) are not yet shown in the dashboard.
- Column detection is keyword-based, so unusual column names may not be recognised. A manual column-mapping option would help.
- Risk scores depend on the quality and size of the uploaded data. Treat predictions as decision support, not as a final judgement about any individual.
- Using attributes such as gender in analysis needs care to avoid unfair or biased decisions.
- Possible improvements: model comparison (XGBoost, Logistic Regression), saving and loading trained models, downloadable reports, and a department-level risk heatmap.
