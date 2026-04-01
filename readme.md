# 🔍 Anomaly Detection System

## 📌 Overview
This project focuses on detecting anomalies in highly imbalanced data using machine learning techniques. The dataset contains a large number of normal observations (~99%) and a very small percentage of anomalies (~1%), making it a challenging classification problem.

The goal is to accurately identify rare anomaly cases while maintaining a balance between precision and recall.

---

## 🚀 Key Features
- Handles **highly imbalanced dataset**
- Performs **data preprocessing and feature engineering**
- Uses **multiple ML models** for comparison
- Applies **class weighting instead of oversampling**
- Implements **threshold tuning** for better F1-score
- Uses **ensemble learning** for improved performance

---

## 📊 Dataset
- ~1.6 million rows
- Features: `X1, X2, X3, X4, X5`
- Target:
  - `0` → Normal
  - `1` → Anomaly

⚠️ Dataset is highly imbalanced (~99% normal, ~1% anomaly)

---

## 🔧 Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost, LightGBM, CatBoost

---

## 🧠 Workflow

### 1. Data Loading
- Loaded training and test data using Pandas
- Verified dataset structure and size

---

### 2. Exploratory Data Analysis (EDA)
- Checked feature distributions
- Identified skewness and extreme values
- Observed class imbalance in target variable

---

### 3. Data Quality Checks
- No missing values found
- Verified data types
- Analyzed feature variability

---

### 4. Feature Engineering
- Converted target to numeric format
- Extracted date-based features (year, month, day)
- Applied log transformation on skewed features (X3, X4)
- Removed unnecessary columns

---

### 5. Handling Class Imbalance
- Used **class weights** instead of SMOTE (due to large dataset)
- Ensured model focuses on minority class (anomalies)

---

### 6. Model Training
Baseline Models:
- Logistic Regression
- Decision Tree

Advanced Models:
- Random Forest
- XGBoost
- CatBoost

---

### 7. Evaluation Metrics
Due to class imbalance:
- Accuracy is misleading ❌
- Used:
  - Precision
  - Recall
  - F1-score ✅

---

### 8. Threshold Tuning
- Default threshold (0.5) is not optimal
- Tuned threshold to maximize F1-score
- Achieved best performance around ~0.94 threshold

---

### 9. Ensemble Learning
- Combined predictions from:
  - XGBoost
  - Random Forest
  - CatBoost
- Used weighted averaging
- Improved overall stability and performance

---

## 📈 Results

| Model          | Accuracy | F1 Score |
|---------------|---------|---------|
| Logistic Reg  | ~95%    | ~0.25   |
| Decision Tree | ~93%    | ~0.20   |
| Random Forest | ~96%    | ~0.31   |
| XGBoost       | ~97%    | ~0.38   |
| Ensemble      | ~99%    | ~0.73 🔥 |

---

## 📊 Final Model Performance
- High accuracy (~99%)
- Significant improvement in F1-score (~0.73)
- Better balance between precision and recall
- Strong anomaly detection capability

---

## 📌 Key Learnings
- Class imbalance requires special handling
- Accuracy is not reliable for imbalanced datasets
- Threshold tuning can significantly improve performance
- Ensemble models improve generalization

---

## ⚠️ Challenges
- Highly imbalanced data
- Large dataset size (~1.6M rows)
- Handling extreme feature values

---

## 🔮 Future Improvements
- Try deep learning approaches (Autoencoders)
- Use anomaly-specific models (Isolation Forest)
- Deploy model using API (Flask/FastAPI)
- Real-time anomaly detection system

---

## 👨‍💻 Author
**Krushna Yeole**