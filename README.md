# Naive Bayes – Spam Detection Classifier

## 📌 Description
This project implements a **Naive Bayes classifier** from scratch to detect **spam** and **ham** (non-spam) emails.  
Using **Bayes’ Theorem**, the model calculates the probability of an email being spam based on its word frequencies and classifies messages accordingly.

This project demonstrates the practical use of **probability**, **statistics**, and **machine learning fundamentals** in solving a **binary classification** problem.

---

## 🧩 Features
- Implements **Naive Bayes** classification algorithm from scratch.
- Uses word-level probabilities to classify emails.
- Calculates:
  - Prior probabilities (`P(Spam)` & `P(Ham)`).
  - Conditional probabilities of words given each class.
  - Final likelihood scores for classification.
- Handles unseen words using **Laplace smoothing**.
- Includes unit tests to verify model correctness.

---

## 📊 Mathematical Overview
The **Naive Bayes** classifier applies **Bayes' Theorem**:

\[
P(Spam|Email) = \frac{P(Email|Spam) \cdot P(Spam)}{P(Email)}
\]

Since `P(Email)` is the same for both classes, we compare:

\[
P(Spam|Email) \propto P(Email|Spam) \cdot P(Spam)
\]
\[
P(Ham|Email) \propto P(Email|Ham) \cdot P(Ham)
\]

The class with the **higher probability** determines the prediction.

---


