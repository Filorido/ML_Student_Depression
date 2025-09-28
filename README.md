# Predictive Analysis of Depression in Students using Machine Learning

This project explores the use of **Machine Learning algorithms** to predict depression among students, based on a dataset containing academic, behavioral, and psychological features. The goal is to assist educational institutions in early identification and intervention strategies.

## 📚 Project Overview

Depression is a growing issue among students and often remains undiagnosed. Traditional diagnosis methods rely on subjective assessments. This project leverages machine learning to build predictive models that can identify at-risk individuals with greater accuracy and scalability.

The project was developed as part of the Master's Degree in Engineering and Computer Science – Course: *Machine Learning & Deep Learning (2024/2025)* by **Filippo Ridolfi**.

## 🔍 Problem Statement

Early identification of depression can be critical in mitigating long-term mental health consequences. The main objective is to:

- Develop models to predict depression risk using structured data.
- Compare model performances with emphasis on **Recall**, to minimize false negatives.

## 🧠 Methodology

1. **Data Preprocessing**  
   - Cleaning missing values
   - Encoding categorical features (Label & One-Hot Encoding)
   - Standardization

2. **Dimensionality Reduction**  
   - PCA to retain 95% of variance with ~12 principal components

3. **Model Training**  
   - Models used:
     - K-Nearest Neighbors (K=20)
     - Random Forest (n=50)
     - Support Vector Machine (RBF kernel, C=1.0)
   - K-Fold Cross Validation (K=5)

4. **Evaluation Metrics**
   - Accuracy
   - Precision
   - Recall (main focus)
   - Confusion Matrix

## 📊 Dataset

- 📁 Source: [Kaggle - Student Depression Analysis](https://www.kaggle.com/code/hajraamir21/student-depression-analysis)
- 📈 Size: 27,898 entries, 18 features
- 🎯 Target variable: `Depression` (binary)

### Main Features

- Demographics: Age, Gender, City
- Academic & Work: CGPA, Study Pressure, Work/Study Hours
- Behavioral: Sleep Duration, Dietary Habits
- Psychological: Financial Stress, Suicidal Thoughts, Family History

## 📈 Model Results (Test Set)

| Model         | Accuracy | Precision | Recall  | False Positives | False Negatives |
|---------------|----------|-----------|---------|------------------|------------------|
| KNN (k=20)     | 82.72%   | 82.86%    | 88.46%  | 591              | 373              |
| Random Forest  | 84.28%   | 85.39%    | 87.90%  | 486              | 391              |
| SVM (C=1.0)    | **84.56%**   | 84.79%    | **89.38%**  | 518              | **343**              |

> 🏆 **SVM** achieved the best balance between accuracy and minimizing false negatives.

## ✅ Conclusions

- All three models are viable for depression prediction.
- **SVM is the best-performing model**, especially in recall, making it suitable for sensitive mental health applications.
- Further improvements can be made by expanding the dataset and including more psychological and social variables.

## 🔗 References

- [SimSensei – USC ICT](https://ict.usc.edu/?s=SimSensei)
- [Nature – AI & Mental Health](https://www.nature.com/articles/s41586-021-03819-2)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Kaggle Dataset](https://www.kaggle.com/code/hajraamir21/student-depression-analysis)

## 👨‍💻 Author

**Filippo Ridolfi**  
Master’s Degree in Engineering and Computer Science  
Academic Year: 2024/2025

