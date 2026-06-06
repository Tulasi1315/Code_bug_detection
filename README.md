# AI-Based Code Bug Detection System

## 📌 Project Overview
This project is a machine learning-based system that detects whether a given code snippet is correct or contains a bug. It uses NLP techniques to convert code into numerical features and applies a classification model to predict results.

---

## 🎯 Problem Statement
Manual debugging of code is time-consuming. This system automatically identifies potential bugs in code snippets using machine learning.

---

## ⚙️ Tech Stack
- Python  
- Scikit-learn  
- Pandas  
- NLP (TF-IDF Vectorization)  
- Machine Learning (SVM)  

---

## 🧠 How It Works
1. Code snippets are collected as dataset  
2. Text is converted into numerical features using TF-IDF (character n-grams)  
3. A Linear SVM model is trained on labeled data (bug / correct)  
4. Model predicts whether new code is buggy or correct  

---

## 📊 Model Pipeline
Code Snippet → TF-IDF Vectorizer → Feature Matrix → SVM Model → Prediction

---

## 🚀 How to Run
```bash
python main.py