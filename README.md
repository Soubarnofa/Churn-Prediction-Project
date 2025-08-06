# 🔁 Customer Churn Prediction Project

This project predicts whether a customer is likely to churn using Machine Learning models. The project uses Python, Pandas, Scikit-learn, and Streamlit for deployment, making it easy to test and interact with the model through a web interface.

---

## 🎯 Project Objective

To build an end-to-end ML project that:

- Analyzes customer data and identifies key patterns
- Builds a predictive model to forecast churn
- Deploys the model using a **Streamlit web app** so stakeholders can test it in real-time

---

## 🧾 Project Structure

| File/Folder Name                  | Description |
|----------------------------------|-------------|
| `01_DATA_PROCESS_CHURN_PREDICTION.ipynb` | Data cleaning and preprocessing |
| `02_cleaned_telecom_churn.csv`   | Final cleaned dataset |
| `03_Statistics_&_ML_Model.ipynb` | EDA, feature selection, model training & evaluation |
| `04_churn_model.pkl`             | Trained and saved ML model using `pickle` |
| `05_churn_prediction_app.py`     | Streamlit app for churn prediction |
| `06_Telco_customer_churn.xlsx`   | Raw input dataset |
| `07_screenshot1.png`             | Screenshot of Streamlit interface |
| `08_screenshot2.png`             | Screenshot of prediction output |
| `README.md`                      | Project documentation |

---

## 🔍 ML Workflow Summary

1. **Data Collection**
   - Source: `Telco_customer_churn.xlsx`
   - Contains customer service, contract, internet usage, and demographic info

2. **Data Cleaning & Preprocessing**
   - Handled missing values, encoded categorical features, and feature engineering

3. **Exploratory Data Analysis (EDA)**
   - Distribution plots, churn correlation, box plots

4. **Model Building**
   - Algorithms used: Logistic Regression, Random Forest, and XGBoost
   - Model selected: `Random Forest Classifier` (best performance)
   - Accuracy: ~82% on test set

5. **Model Evaluation**
   - Confusion matrix, precision, recall, F1-score

6. **Model Deployment**
   - Trained model saved as `04_churn_model.pkl` using `pickle`
   - Deployed via `Streamlit` using `05_churn_prediction_app.py`

---

## 🚀 Run the Project Locally

Follow these steps to run the project on your local machine.

 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Churn-Prediction-Project.git
cd Churn-Prediction-Project

 2️⃣ Create Virtual Environment
python -m venv env
env\Scripts\activate         # On Windows
source env/bin/activate      # On Mac/Linux

3️⃣ Install Dependencies
pip install -r requirements.txt
pip freeze > requirements.txt

4️⃣ Run the Streamlit App
streamlit run 05_churn_prediction_app.py







