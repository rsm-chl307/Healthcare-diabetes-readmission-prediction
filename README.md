# Healthcare-diabetes-readmission-prediction
A classification-based predictive modeling project that identifies high-risk diabetic patients likely to be readmitted within 30 days after hospital discharge, using real-world U.S. hospital inpatient data. The project focuses on feature engineering, model interpretability, and healthcare decision-oriented evaluation.

## Dataset Description  
### Diabetes 130-US Hospitals for Years 1999–2008

### Data Source
- **Dataset name**: Diabetes 130-US Hospitals for Years 1999–2008  
- **Repository**: UCI Machine Learning Repository  
- **URL**: https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008  
- **Number of instances**: 101,766 hospital encounters  
- **Number of features**: 47 variables  
- **Time period**: 1999–2008  

The dataset was collected from 130 U.S. hospitals and integrated delivery networks over a ten-year period. It contains de-identified inpatient records of patients diagnosed with diabetes and is commonly used for healthcare analytics and predictive modeling tasks.

---

### Dataset Overview
Each record in the dataset represents a **single inpatient hospital encounter** and satisfies the following conditions:
1. The encounter corresponds to an inpatient admission.
2. A diagnosis of diabetes was recorded during the encounter.
3. The length of hospital stay ranges from 1 to 14 days.
4. Laboratory tests and medication administration occurred during the stay.

The dataset includes a combination of **demographic information, clinical diagnoses, laboratory results, medication usage, and healthcare utilization history**, enabling comprehensive analysis of patient outcomes and hospital readmission patterns.

---

### Column Descriptions

### Column Descriptions

| Column Name | Data Type | Description |
|------------|----------|-------------|
| encounter_id | Identifier | Unique identifier for each hospital encounter. |
| patient_nbr | Identifier | Unique identifier for each patient across encounters. |
| race | Categorical | Patient race (Caucasian, African American, Hispanic, Asian, Other). |
| gender | Categorical | Patient gender (Male, Female, Unknown/Invalid). |
| age | Categorical | Age group in 10-year intervals (e.g., [50–60)). |
| weight | Categorical | Patient weight in pounds; contains many missing values. |
| admission_type_id | Categorical | Type of admission (e.g., emergency, urgent, elective). |
| discharge_disposition_id | Categorical | Discharge destination or outcome (e.g., home, expired). |
| admission_source_id | Categorical | Source of admission (e.g., physician referral, emergency room). |
| time_in_hospital | Integer | Number of days between admission and discharge. |
| payer_code | Categorical | Payer type (e.g., Medicare, Medicaid, private insurance). |
| medical_specialty | Categorical | Medical specialty of the admitting physician. |
| num_lab_procedures | Integer | Number of laboratory tests performed. |
| num_procedures | Integer | Number of non-laboratory procedures performed. |
| num_medications | Integer | Number of distinct medications administered. |
| number_outpatient | Integer | Outpatient visits in the year prior to admission. |
| number_emergency | Integer | Emergency visits in the year prior to admission. |
| number_inpatient | Integer | Inpatient visits in the year prior to admission. |
| diag_1 | Categorical | Primary diagnosis code (ICD-9, first three digits). |
| diag_2 | Categorical | Secondary diagnosis code (ICD-9, first three digits). |
| diag_3 | Categorical | Tertiary diagnosis code (ICD-9, first three digits). |
| number_diagnoses | Integer | Number of diagnoses recorded for the encounter. |
| max_glu_serum | Categorical | Maximum glucose serum test result or not measured. |
| A1Cresult | Categorical | Hemoglobin A1c test result or not measured. |
| metformin | Categorical | Metformin prescription status (up, down, steady, no). |
| repaglinide | Categorical | Repaglinide prescription status. |
| nateglinide | Categorical | Nateglinide prescription status. |
| chlorpropamide | Categorical | Chlorpropamide prescription status. |
| glimepiride | Categorical | Glimepiride prescription status. |
| acetohexamide | Categorical | Acetohexamide prescription status. |
| glipizide | Categorical | Glipizide prescription status. |
| glyburide | Categorical | Glyburide prescription status. |
| tolbutamide | Categorical | Tolbutamide prescription status. |
| pioglitazone | Categorical | Pioglitazone prescription status. |
| rosiglitazone | Categorical | Rosiglitazone prescription status. |
| acarbose | Categorical | Acarbose prescription status. |
| miglitol | Categorical | Miglitol prescription status. |
| troglitazone | Categorical | Troglitazone prescription status. |
| tolazamide | Categorical | Tolazamide prescription status. |
| examide | Categorical | Examide prescription status. |
| citoglipton | Categorical | Citoglipton prescription status. |
| insulin | Categorical | Insulin prescription status. |
| glyburide-metformin | Categorical | Combined glyburide-metformin prescription status. |
| glipizide-metformin | Categorical | Combined glipizide-metformin prescription status. |
| glimepiride-pioglitazone | Categorical | Combined glimepiride-pioglitazone prescription status. |
| metformin-rosiglitazone | Categorical | Combined metformin-rosiglitazone prescription status. |
| metformin-pioglitazone | Categorical | Combined metformin-pioglitazone prescription status. |
| change | Categorical | Indicates whether diabetic medication was changed. |
| diabetesMed | Categorical | Indicates whether any diabetes medication was prescribed. |
| readmitted | Categorical (Target) | Readmission outcome: <30, >30, or No readmission. |
---

### Target Variable
The outcome variable used for classification is:

| Variable | Description |
|---------|-------------|
| `readmitted` | Indicates whether the patient was readmitted after discharge: `<30` (within 30 days), `>30` (after 30 days), or `NO` (no readmission). |

This variable is commonly transformed into a binary target for predictive modeling tasks focused on **30-day hospital readmission risk**.

---

### Notes on Missing Values
Several variables contain missing values, notably `weight`, `race`, and certain laboratory measurements. In a healthcare context, missingness may carry informative value and should be handled carefully during feature engineering and model development.
