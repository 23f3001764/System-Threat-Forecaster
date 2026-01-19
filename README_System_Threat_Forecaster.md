# 🛡️ System Threat Forecaster  
### Can You Forewarn a System Before It’s Compromised?

## 🔗 Kaggle Competition

This project is based on the official Kaggle competition:

[Kaggle Competition: System Threat Forecaster – Can You Forewarn a System Before It’s Compromised?](https://www.kaggle.com/competitions/System-Threat-Forecaster)


This project focuses on building a machine learning model to predict the probability of a system getting infected by malware using telemetry data collected from antivirus software.

The dataset consists of system-level attributes such as OS version, hardware configuration, antivirus settings, and security states. The goal is to classify whether a machine is infected (`target = 1`) or not (`target = 0`).

---

## 📌 Problem Statement

Given telemetry data from antivirus software, predict whether a system will be infected by malware.

Each row represents a machine identified by a unique `MachineID` and various security, hardware, and OS attributes.

This is a binary classification problem.

---

## 📊 Dataset Description

### Files Provided

| File | Description |
|------|-------------|
| `train.csv` | Training dataset with labels |
| `test.csv` | Test dataset without labels |
| `sample_submission.csv` | Submission format |

---

### Target Column

- `target` → 1 if malware detected, else 0

---

### Important Features

Some important features include:

- Antivirus & Security: `ProductName`, `EngineVersion`, `IsSystemProtected`, `FirewallEnabled`
- OS Info: `OSVersion`, `OSBuildNumber`, `OSArchitecture`, `OSBranch`
- Hardware Info: `Processor`, `TotalPhysicalRAMMB`, `PrimaryDiskCapacityMB`
- Geo Info: `CountryID`, `CityID`, `RegionIdentifier`
- Dates: `DateAS`, `DateOS`

---

## 🧠 Approach

1. Data Cleaning & Preprocessing  
2. Handling Missing Values  
3. Encoding Categorical Variables  
4. Feature Selection  
5. Model Training (Logistic Regression, Random Forest, XGBoost, etc.)  
6. Model Evaluation  
7. Final Prediction on Test Set  

---

## 🛠️ Tools & Technologies

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- XGBoost  
- Matplotlib / Seaborn  

---

## 📈 Evaluation Metrics

- Accuracy  
- ROC-AUC  
- Precision, Recall, F1-Score  

---

## 📁 Project Structure

```
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
│
├── notebook/
│   └── System_Threat_Forecaster.ipynb
│
└── README.md
```

---

## 🚀 How to Run

1. Install dependencies:
```
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

2. Run the notebook:
```
jupyter notebook System_Threat_Forecaster.ipynb
```

---

## 👤 Author

Project by Sahil Raj  
System Threat Forecaster – Malware Prediction Challenge  

---

⭐ If you find this project useful, give it a star on GitHub!
