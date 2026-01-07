# 🎾 Padel Match Outcome Predictor

A machine learning project to predict the outcome of padel matches using historical player and match data, with a focus on **probabilistic forecasting and model calibration**.

---

## Project Overview

This project aims to estimate the probability of winning a padel match based on player performance indicators and contextual match features.  
Rather than optimizing for raw accuracy, the goal is to produce **well-calibrated probability estimates** suitable for real-world decision making.

The project combines:
- domain knowledge from competitive padel,
- classical machine learning techniques,
- and rigorous model evaluation.

---

## Methodology

### 1. Data & Feature Engineering
- Constructed match-level datasets from historical results.
- Engineered features including:
  - player ranking differences,
  - recent performance trends,
  - matchup-related statistics.
- Performed data cleaning, normalization, and train-test splitting.

### 2. Modeling
- Trained a **Logistic Regression** classifier as an interpretable and well-calibrated baseline.
- Chosen deliberately to prioritize:
  - probability quality,
  - transparency,
  - robustness over small datasets.

### 3. Evaluation
Model performance was assessed using calibration-aware metrics:

- **ROC-AUC:** ~0.89  
- **Log Loss:** ~0.53  
- **Brier Score:** ~0.13  

These metrics ensure not only good ranking performance, but also reliable probability estimates.
<img width="717" height="692" alt="image" src="https://github.com/user-attachments/assets/7a269e33-6263-4caf-9377-790ad5c461af" />


---

## Results

The model demonstrates strong discriminative power while maintaining well-calibrated predictions, making it suitable for applications such as:
- match outcome forecasting,
- performance analysis,
- decision support systems.

---

## Author

Developed by a competitive padel player and physics student with a strong interest in machine learning and data-driven decision making.
