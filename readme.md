# 🚢 **Titanic Survival Prediction**
### *Machine Learning Classification Project*

> Predicting passenger survival on the Titanic using **Logistic Regression** and **Python**

---

## ✨ **Project Overview**
The **Titanic Survival Prediction** project is a classic **binary classification** problem in machine learning.  
The goal is to predict whether a passenger **survived or not** based on key features such as **age, gender, and passenger class**.

This project covers the **end-to-end ML pipeline**, from raw data to model evaluation.

---

## 🎯 **Objective**
Build a machine learning model that predicts:
- **1 → Survived**
- **0 → Not Survived**

using real-world passenger data.

---

## 📊 **Dataset**
📌 Source: **Kaggle – Titanic: Machine Learning from Disaster**

**Key Features Used**
- Age  
- Sex  
- Pclass  
- Fare  
- Embarked  

---

## 🔁 **Project Workflow**

### 🧩 **1. Data Collection**
- Dataset imported from **Kaggle**
- Loaded using **Pandas**

---

### 🛠️ **2. Data Preprocessing**

#### ✔ Handling Missing Values
- Dropped **`Cabin`** column (too many missing values)
- Filled missing **Age** values using **mean**
- Filled missing **Embarked** values using **mode**

#### ✔ Encoding Categorical Data
- `Sex`  
  - Male → `0`  
  - Female → `1`
- `Embarked`  
  - S → `0`  
  - C → `1`  
  - Q → `2`

#### ✔ Feature Selection
Removed irrelevant columns:
- `PassengerId`
- `Name`
- `Ticket`

---

### 📈 **3. Data Visualization**
Used **Matplotlib** and **Seaborn** to analyze:
- Survival vs Gender
- Survival vs Passenger Class

📊 Count plots were used to identify survival patterns.

---

### 🔀 **4. Train–Test Split**
- **80%** Training Data  
- **20%** Testing Data  
(using `train_test_split`)

---

## 🤖 **Machine Learning Model**

### 🧠 Algorithm Used
**Logistic Regression**  
✔ Ideal for **binary classification** problems

### 🏋️ Training
- Model trained on cleaned & processed data

### 📏 Evaluation
- Accuracy Score used for evaluation
- Achieved **~80% accuracy**
- Indicates good generalization without overfitting

---

## 🧰 **Tech Stack**

| Category | Tools |
|--------|------|
| Language | Python |
| Environment | Google Colab |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| ML Library | Scikit-Learn |

---

## 📌 **Results**
✅ Model successfully predicts survival outcomes  
📊 Test Accuracy: **~80%**

---

## 🚀 **Future Enhancements**
- Implement advanced models:
  - Random Forest
  - SVM
  - XGBoost
- Hyperparameter tuning
- Feature engineering
- Cross-validation

---

## 📁 **Project Structure**
📦 Titanic-Survival-Prediction
├── 📓 titanic_survival_prediction.ipynb
├── 📄 README.md
└── 📂 dataset
└── titanic.csv

yaml
Copy code

---

## 🙏 **Acknowledgements**
- Kaggle for the dataset
- Scikit-Learn documentation

---

## 👤 **Author**
### **Ankush Rana**
🎓 CSE (AI & ML) Student  
💡 Aspiring Machine Learning Engineer  

---

⭐ **If you found this project useful, give it a star!**