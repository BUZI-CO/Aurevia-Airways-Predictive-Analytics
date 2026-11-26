# Aurevia – Airline Customer Recommendation Analysis

## Project Overview

A predictive analytics project examining the factors that
influence whether passengers would recommend Aurevia,
a fictional airline.

This repository documents the technical workflow, from
dataset preparation to predictive modeling, model
evaluation, and identification of key customer
recommendation drivers.

**Tools & Technologies:** SAS Viya | SAS Model Studio | Excel

[View Full Project Portfolio](INSERT_PORTFOLIO_LINK)

---

## 1. Data Acquisition and Preparation

Generated a synthetic dataset of 100,000 airline customer
reviews containing passenger characteristics, service
ratings, and customer recommendation outcomes.

[aurevia_airways_reviews.zip](https://github.com/user-attachments/files/35478488/aurevia_airways_reviews.zip)

<img width="959" height="548" alt="Screenshot 2026-11-27 035543" src="https://github.com/user-attachments/assets/99a9c924-b2ba-446c-af59-9d89b27fb59c" />


---

## 2. Data Exploration

Examined the dataset and its variables to establish
their suitability for predictive modeling, using
customer recommendation as the target variable.

<img width="911" height="418" alt="Screenshot 2026-11-27 040552" src="https://github.com/user-attachments/assets/b9774d7b-a760-4911-a947-0017aadbe0e5" />


---

## 3. Predictive Model Development

Developed six predictive modeling pipelines in SAS Viya
Model Studio using logistic regression to predict whether
a passenger would recommend the airline.

<img width="959" height="504" alt="Screenshot 2026-11-21 152923" src="https://github.com/user-attachments/assets/2054fac6-2661-40d6-917e-d689b6cbbbda" />

<img width="959" height="503" alt="Screenshot 2026-11-27 043347" src="https://github.com/user-attachments/assets/ed42b88e-c823-4bf4-868a-b68a78315e63" />

<img width="959" height="506" alt="Screenshot 2026-11-27 043402" src="https://github.com/user-attachments/assets/5cd7bcd8-87eb-4102-b2ad-c637732b9e45" />

<img width="957" height="500" alt="Screenshot 2026-11-27 043420" src="https://github.com/user-attachments/assets/0170ddae-a603-4a77-8280-cf7a2eb4981b" />

<img width="959" height="505" alt="Screenshot 2026-11-27 043437" src="https://github.com/user-attachments/assets/129a98ae-a9f0-4ec9-a683-3a8dac0e9b79" />

<img width="956" height="507" alt="Screenshot 2026-11-27 043452" src="https://github.com/user-attachments/assets/eb4569d1-9028-48e5-bf25-0bc22ac2c8be" />


---

## 4. Model Comparison and Evaluation

Compared model performance to identify the most effective
model for predicting customer recommendations.

The selected model achieved the following results:

| Performance Metric | Result |
|---|---:|
| Classification Accuracy | 94.75% |
| Misclassification Rate | 5.25% |
| KS Statistic | 0.8851 |

<img width="959" height="504" alt="Screenshot 2026-11-21 142846" src="https://github.com/user-attachments/assets/bf8afa83-93f4-4e53-83af-486197f6a169" />


---

## 5. Variable Importance

Identified 14 influential factors associated with
customer recommendation decisions, providing insights
into potential opportunities for improving the
passenger experience.

<img width="725" height="296" alt="Screenshot 2026-11-21 212106" src="https://github.com/user-attachments/assets/12ab6683-9a96-4848-b24e-f86eb2d4725d" />

[Parameter Estimates Aurevia.csv](https://github.com/user-attachments/files/35480819/Parameter.Estimates.Aurevia.csv)


---

## 6. Model Interpretation

Interpreted the selected model's results to translate
predictive insights into potential business
recommendations for airline management.

<img width="844" height="305" alt="Screenshot 2026-11-27 042239" src="https://github.com/user-attachments/assets/3ff712ac-1d74-4b3d-b3bc-fdfb7b7016b2" />

<img width="844" height="307" alt="Screenshot 2026-11-27 042341" src="https://github.com/user-attachments/assets/759c3ab8-9da4-4b3f-a53c-09f626b5d6af" />

<img width="846" height="307" alt="Screenshot 2026-11-27 042415" src="https://github.com/user-attachments/assets/4f499002-2410-4943-8abb-50080804b52c" />


[score_code_Logistic Regression.zip](https://github.com/user-attachments/files/35481033/score_code_Logistic.Regression.zip)


---

## Data Source

This project utilizes synthetic airline customer data
created for predictive analytics and educational purposes.
Aurevia is a fictional airline.
