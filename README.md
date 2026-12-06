# 📊 Customer Churn Prediction System

### 🚀 End-to-End Machine Learning Project | Python | Scikit-learn | Streamlit

A Machine Learning application that predicts whether a telecom customer is likely to leave a company (churn) based on their personal information, subscription details, and billing behavior.

The project follows an end-to-end Machine Learning workflow, from data analysis and preprocessing to model training, evaluation, saving, and deployment through a local Streamlit web application.

---

## 🎯 Project Overview

Customer churn is a major challenge for telecommunications companies. Identifying customers who are likely to leave helps businesses take proactive steps to improve customer retention.

This project uses historical customer data to build a classification model that predicts customer churn.

**Key Objectives:**
- 🔍 Analyze customer behavior and identify churn patterns.
- 🧹 Clean and preprocess raw customer data.
- ⚙️ Build a leakage-safe Machine Learning pipeline.
- 🤖 Train and compare multiple classification algorithms.
- 📈 Evaluate model performance using classification metrics.
- 💾 Save the trained model for future predictions.
- 🌐 Build an interactive Streamlit application.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🐍 Python | Programming language |
| 🧮 Pandas | Data manipulation |
| 🔢 NumPy | Numerical computing |
| 📊 Matplotlib | Data visualization |
| 🎨 Seaborn | Statistical visualization |
| 🤖 Scikit-learn | Machine Learning |
| 💾 Joblib | Model serialization |
| 🌐 Streamlit | Interactive web application |
| 🔧 Git & GitHub | Version control |

---

## 📂 Project Structure

```text
customer-churn-prediction/
│
├── 📁 data/
│   └── 📁 raw/
│
├── 📁 models/
│   └── customer_churn_model.pkl
│
├── 📁 notebooks/
│   └── 01_data_collection.ipynb
│
├── 📁 reports/
│
├── 📁 src/
│
├── 📄 app.py
├── 📄 main.py
├── 📄 requirements.txt
├── 📄 README.md
└── 📄 .gitignore
```

---

## 📊 Dataset Information

**Dataset:** IBM Telco Customer Churn Dataset

The dataset contains customer information related to demographics, subscribed services, account information, and billing details.

| Attribute | Description |
|---|---|
| Total Records | 7,043 |
| Total Original Features | 21 |
| Target Variable | Churn |
| Problem Type | Binary Classification |
| Target Classes | Yes / No |

**Target Variable:**
- 🟢 `0` – Customer will stay.
- 🔴 `1` – Customer will churn.

---

## 🔄 Machine Learning Workflow

The following steps were performed during the project:

1. 📥 **Data Collection** – Loaded the IBM Telco Customer Churn dataset.
2. 🔎 **Data Understanding** – Examined data types, features, and target distribution.
3. 📊 **Exploratory Data Analysis** – Analyzed customer behavior and churn patterns.
4. 🧹 **Data Cleaning** – Handled missing values and corrected data types.
5. ⚙️ **Feature Engineering** – Explored additional features to understand customer behavior.
6. 🎯 **Feature Selection** – Examined feature relationships and relevance.
7. ✂️ **Train-Test Split** – Split the dataset using stratified sampling.
8. 🤖 **Model Building** – Trained multiple classification algorithms.
9. 📈 **Model Evaluation** – Compared models using classification metrics.
10. 🏆 **Hyperparameter Tuning** – Optimized the Random Forest model.
11. 💾 **Model Saving** – Saved the complete preprocessing and prediction pipeline.
12. 🌐 **Streamlit Application** – Developed an interactive customer churn prediction interface.

---

## 🤖 Models Implemented

The following classification algorithms were trained and evaluated:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Tuned Random Forest Classifier

### 🏆 Final Model Comparison

The following results were obtained on the test dataset:

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7381 | 0.5043 | 0.7834 | 0.6136 | 0.8417 |
| Decision Tree | 0.7346 | 0.5000 | 0.8075 | 0.6176 | 0.8308 |
| Random Forest | 0.7658 | 0.5438 | 0.7299 | 0.6233 | 0.8416 |
| **Tuned Random Forest** | **0.7651** | **0.5422** | **0.7380** | **0.6251** | **0.8401** |

**Selected Model:** Tuned Random Forest Classifier

The tuned Random Forest achieved the highest F1 score among the evaluated models, balancing precision and recall.

---

## 🌐 Streamlit Application

An interactive web application was developed using Streamlit.

**Application Features:**

- 👤 Enter customer personal information.
- 📦 Select subscription and service details.
- 💳 Enter billing information.
- 🔮 Generate churn predictions.
- 📈 View estimated churn probability.
- ✅ Identify customers predicted to stay or churn.

### ▶️ Run the Application

After installing the dependencies and placing the trained model in the `models/` directory, execute:

```bash
streamlit run app.py
```

The application will open in your default browser.

---

## ⚙️ Installation and Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/sameerkulkarni216/customer-churn-prediction.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd customer-churn-prediction
```

### 3️⃣ Create a Virtual Environment

```bash
python -m venv .venv
```

### 4️⃣ Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

### 5️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 6️⃣ Run the Streamlit Application

```bash
streamlit run app.py
```

---

## 📌 Key Learnings

Through this project, I gained practical experience in:

- Exploratory Data Analysis and data preprocessing.
- Feature engineering and feature selection.
- Building end-to-end Scikit-learn pipelines.
- Preventing data leakage during model training.
- Classification model evaluation and comparison.
- Hyperparameter tuning using GridSearchCV.
- Model serialization using Joblib.
- Building interactive ML applications using Streamlit.
- Version control and project management using Git and GitHub.

---

## 🔮 Future Improvements

- 📊 Add an interactive customer analytics dashboard.
- 🎯 Improve prediction calibration and decision thresholds.
- 🧪 Add automated model testing.
- ☁️ Deploy the application to a cloud platform.
- 📈 Add model monitoring and performance tracking.

---

## 👨‍💻 Author

**Sameer Kulkarni**

🔗 **GitHub:** [@sameerkulkarni216](https://github.com/sameerkulkarni216)

📁 **Project Repository:** [Customer Churn Prediction](https://github.com/sameerkulkarni216/customer-churn-prediction)

---

⭐ If you find this project interesting, consider giving the repository a star!
