🏥 Diabetes Risk Prediction using Machine Learning
📝 Project Overview
This project focuses on developing a predictive model to assess the likelihood of diabetes in patients based on demographic data and clinical biomarkers. As a professional with a background in Pharmacy and Health Sciences, this study bridges the gap between clinical knowledge and Data Engineering to create an efficient screening tool.

The model analyzes key factors such as HbA1c levels, blood glucose, and BMI to provide a rapid risk assessment, which can be invaluable for pharmaceutical triage and early clinical intervention.

🛠️ Technologies & Algorithms
Language: Python

Libraries: Pandas, Scikit-Learn, Seaborn, Matplotlib.

Model: Random Forest Classifier

Why Random Forest? This "ensemble" learning method was chosen for its robustness and ability to handle both categorical and numerical data effectively. By combining 100 different decision trees, the model reduces the risk of overfitting and provides a more reliable prediction compared to a single tree.

📊 Dataset Insights
The dataset used (from the CDC/BRFSS sources) includes 100,000 records with features such as:

Clinical Markers: HbA1c level, Blood Glucose, Hypertension, Heart Disease.

Demographics: Age, Gender, BMI.

Lifestyle Factors: Smoking History.

📈 Performance Results
The model achieved an outstanding Accuracy of 97.06%.

Key Metrics:
Precision: 95% for positive diabetes detection.

Recall (Sensitivity): 69% for the diabetes class, indicating a strong ability to identify true positive cases in a clinical setting.

F1-Score: 0.80, showing a solid balance between precision and recall for high-risk patients.

🚀 Practical Simulation & Deployment
A core feature of this repository is the Diagnostic Simulation Function. This allows a user to input a new patient's data and receive:

A Binary Prediction (Diabetes Risk Detected vs. Low Risk).

A Probability Score (The model's confidence percentage).

This functionality demonstrates the practical utility of the code for real-world health screening applications.