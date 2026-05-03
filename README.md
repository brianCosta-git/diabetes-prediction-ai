# 🏥 Diabetes Risk Prediction AI
### Bridging Clinical Expertise with Machine Learning 💊💻

---

## 📝 Project Overview
This project focuses on developing a predictive model to assess the likelihood of diabetes in patients based on demographic data and clinical biomarkers. As a professional with a background in **Pharmacy** and **Software Engineering**, this study bridges the gap between clinical knowledge and Data Engineering to create an efficient screening tool.

The model analyzes key factors such as **HbA1c levels**, **Blood Glucose**, and **BMI** to provide a rapid risk assessment, invaluable for pharmaceutical triage and early clinical intervention.

---

## 🛠️ Technologies & Algorithms

*   **Language:** Python
*   **Libraries:** `Pandas`, `Scikit-Learn`, `Seaborn`, `Matplotlib`
*   **Model:** **Random Forest Classifier**

> **Why Random Forest?** This "ensemble" learning method was chosen for its robustness and ability to handle both categorical and numerical data effectively. By combining 100 different decision trees, the model reduces the risk of overfitting and provides a more reliable prediction compared to a single tree.

---

## 📊 Dataset Insights
The dataset used (from the CDC/BRFSS sources) includes **100,000 records** with features such as:

*   **Clinical Markers:** HbA1c level, Blood Glucose, Hypertension, Heart Disease.
*   **Demographics:** Age, Gender, BMI.
*   **Lifestyle Factors:** Smoking History.

---

## 📈 Performance Results

The model achieved an outstanding **Accuracy of 97.06%**.

| Metric | Score |
| :--- | :--- |
| **Precision** | 95% (Positive diabetes detection) |
| **Recall (Sensitivity)** | 69% (True positive identification) |
| **F1-Score** | 0.80 (Balanced screening) |

### 🖼️ Feature Importance Visualization
![Feature Importance](feature_importance.png)

---

## 🚀 Practical Simulation & Deployment
A core feature of this repository is the **Diagnostic Simulation Function**. This allows a user to input a new patient's data and receive:

1.  **A Binary Prediction:** (Diabetes Risk Detected vs. Low Risk)
2.  **A Probability Score:** (The model's confidence percentage)

This functionality demonstrates the practical utility of the code for real-world health screening applications.
