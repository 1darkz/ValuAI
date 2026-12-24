# ValuAI
A complete end-to-end machine learning project that predicts house sale prices using structured data.  
Includes data cleaning, exploratory analysis, feature engineering, model training, evaluation, and explainability.

---

## 🎯 Project Goal
Predict the **MEDV** (median home value in $1000s) of houses based on property characteristics such as:
- CRIM: per capita crime rate by town
- ZN: proportion of residential land zoned for lots over 25,000 sq.ft.
- INDUS: proportion of non-retail business acres per town
- CHAS: Charles River dummy variable (1 if tract bounds river; 0 otherwise)
- NOX: nitric oxides concentration (parts per 10 million)
- RM: average number of rooms per dwelling
- AGE: proportion of owner-occupied units built prior to 1940
- DIS: weighted distances to five Boston employment centres
- RAD: index of accessibility to radial highways
- TAX: full-value property-tax rate per $10,000
- PTRATIO: pupil-teacher ratio by town
- B: The result of the equation B=1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town
- LSTAT: % lower status of the population

The target variable is **MEDV**: median value of owner-occupied homes in $1000s.

This project uses modern ML techniques and emphasizes interpretability and clean engineering practices.

---

## ✔️ Key Features

### **1. Data Cleaning and preprocessing**
- Check for missing values
- Remove duplicate rows
- Remove outliers using the IQR technique (excluding the binary `CHAS`)
- Feature scaling with `StandardScaler`

### **2. Exploratory Data Analysis (EDA)**
- Visualize data distributions
- Identify correlations
- Detect outliers

### **3. Feature Engineering**
- Log transformations for skewed features (`LOG_CRIM`, `LOG_DIS`)
- Polynomial features (`LSTAT_2`)
- Interaction terms (`RM_LSTAT`, `RM_TAX`)
- Feature scaling

### **4. Model Training**
Trained and compared:
- Linear Regression  
- Lasso / Ridge  
- Random Forest  
- XGBoost  
- CatBoost  
- Hyperparameter tuning with `RandomizedSearchCV` 

### **5. Model Evaluation**
Metrics Included:
- R2
- MSE
- Residual analysis
- Train vs test performance

### **6. Model Explainability**
Using **SHAP values**:
- Top contributing features  
- Individual prediction explanations  
- Summary plots 

---

## 🚀 How to run

### **1. Install dependencies**

```bash
pip install -r requirements.txt
```

### **2. Get the dataset**
Download the classic Boston Housing dataset and save it as:

```
data/raw/boston.csv
```

(The dataset is not included in the repo. Notebooks expect the columns `CRIM`–`LSTAT` plus `MEDV`.)

### **3. Run the notebooks in order**
1. `notebooks/01_eda.ipynb` — exploratory analysis and cleaning
2. `notebooks/03_feature_engineering.ipynb` — builds `data/processed/boston_engineered.csv`
3. `notebooks/02_modeling.ipynb` — trains, evaluates, and explains the models (requires the output of step 2)

The modules in `src/` (`preprocess.py`, `train.py`, `evaluate.py`, `utils.py`) contain the reusable pipeline functions used by the notebooks.


---

## 📈 Results Summary
- Best Model: CatBoost Regressor
- Achieved R2: 0.76
- Achieved MSE: 4.04
- Most important features:
    - RM
    - AGE
    - LSTAT

---

### 🛠 Technologies Used
- Python
- Pandas / Numpy
- Scikit-learn
- XGBoost
- CatBoost
- Matplotlib / Seaborn
- SHAP
- Jupyter Notebook

### 📌 Future Improvements
- Deploy model with Streamlit or FastAPI
- Add prediction intervals
- Implement automated ML pipelines with MLflow
- Improve hyperparameter optimization with Optuna

--- 

### 📄 Dataset
This project uses the classic **Boston Housing** dataset (Harrison & Rubinfeld, 1978), with 13 explanatory features (`CRIM`–`LSTAT`) and the target `MEDV`.

Dataset is not included in the repo. Place it at `data/raw/boston.csv` before running the notebooks.

---

### 🤝 Contributions
Contributions are welcome! Please open an issue or submit a pull request.

---

### 📧 Contact 
If you want help improving this project or turning it into a portfolio piece, feel free to reach out.

---

### 📝 License
This project is licensed under the MIT License - see the LICENSE file for details.