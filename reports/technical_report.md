# Technical Report

## Student Academic Performance Prediction System

**Course:** L5 Software Development (SOD)  
**Project:** Vacation Innovation Challenge — Project One  
**Student Name:** Mugabo Joseph  
**Class:** L5 SOD  
**Date:** 31 December 2026  

---

## 1. Introduction

### Project Objective
The objective of this project is to build a machine learning classification system that predicts whether a student is likely to PASS or FAIL using academic and attendance information.

### Problem Statement
Schools want to identify students who may be at risk of failing so they can offer support early. This system uses information such as attendance rate, study hours, previous score, assignment completion, and class participation to predict a student's final result (Pass or Fail).

### Scope
The project uses a synthetic dataset of 150 fictional student records (79 Pass, 71 Fail). It includes data loading, inspection, preprocessing, statistical analysis, visualization, model training, and model evaluation using a Decision Tree Classifier.

---

## 2. Dataset and Preprocessing
- **File:** `data/students.csv`
- **Type:** Synthetic (fictional) dataset created for educational demonstration.
- **Records:** 150 students (79 Pass, 71 Fail).
- **Missing values:** 0.
- **Duplicate rows:** 0.
- **Invalid values:** 0.

---

## 3. Model Development
- **Algorithm:** Decision Tree Classifier (`random_state=42`).
- **Train/test split:** 80% training (120 records) and 20% testing (30 records), `random_state=42`.

---

## 4. Model Evaluation Results

| Metric | Value |
|--------|-------|
| Accuracy | 0.6333 (63.33%) |
| Precision (Fail class) | 0.6923 (69.23%) |
| Recall (Fail class) | 0.5625 (56.25%) |

**Confusion matrix (`[Fail, Pass]`):** `[[9, 7], [4, 10]]`
- True Positives (Fail predicted as Fail): 9
- False Negatives (Fail predicted as Pass): 7
- False Positives (Pass predicted as Fail): 4
- True Negatives (Pass predicted as Pass): 10

---

## 5. Limitations & Conclusion
- The dataset is small (150 records) and synthetic, so results may not generalize to real students.
- Other factors such as motivation, health, teaching quality, and parental support are not included.
- The model achieved 63.33% accuracy (19 out of 30 correct). It serves as a useful educational demonstration but should not be used alone to make important decisions about students.

---

**End of Report**
