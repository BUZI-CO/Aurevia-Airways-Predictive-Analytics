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

[View Project](INSERT_PORTFOLIO_LINK)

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

Developed eight predictive modeling pipelines in SAS Viya
Model Studio using logistic regression, decision trees and gradient boosting to predict whether
a passenger would recommend the airline.

<img width="957" height="507" alt="Screenshot 2026-12-12 185434" src="https://github.com/user-attachments/assets/0328c18a-5f40-4846-a3ce-e44d81577c47" />

<img width="959" height="506" alt="Screenshot 2026-12-12 185449" src="https://github.com/user-attachments/assets/dd270dba-5514-4852-a93c-a6c2bc995787" />

<img width="958" height="504" alt="Screenshot 2026-12-12 185504" src="https://github.com/user-attachments/assets/ac53d861-55fe-489b-b631-5b957bcb9300" />

<img width="959" height="506" alt="Screenshot 2026-12-12 185524" src="https://github.com/user-attachments/assets/02bfffad-93d7-44c5-97e8-c291c3126c2c" />

<img width="959" height="504" alt="Screenshot 2026-12-12 185549" src="https://github.com/user-attachments/assets/7155b998-4d29-4d21-b9a4-b96735c30027" />

<img width="958" height="503" alt="Screenshot 2026-12-12 185616" src="https://github.com/user-attachments/assets/916728d1-2a37-4cd2-b38e-87f072ace62e" />

<img width="959" height="505" alt="Screenshot 2026-12-12 185639" src="https://github.com/user-attachments/assets/517d4bbf-1685-4562-9e9e-fadc3d9935eb" />

<img width="959" height="504" alt="Screenshot 2026-12-12 185658" src="https://github.com/user-attachments/assets/a7c1bdf7-7776-41df-ad3c-75e9aa2ef683" />


---

## 4. Model Comparison and Evaluation

Compared model performance to identify the most effective
model for predicting customer recommendations.

The selected model achieved the following results:

| Performance Metric | Result |
|---|---:|
| Classification Accuracy | 97.1% |
| Misclassification Rate | 2.9% |
| KS Statistic | 0.9315 |

<img width="957" height="509" alt="Screenshot 2026-12-12 181621" src="https://github.com/user-attachments/assets/4457e688-c676-4c74-b6ad-f11bfa3f17fb" />


---

## 5. Variable Importance

Identified the top 5 influential factors associated with
customer recommendation decisions, providing insights
into potential opportunities for improving the
passenger experience.

<img width="910" height="455" alt="Screenshot 2026-12-12 153556" src="https://github.com/user-attachments/assets/adf70eb1-922a-424d-b296-257b75f28e70" />

<img width="910" height="457" alt="Screenshot 2026-12-12 153629" src="https://github.com/user-attachments/assets/739f5b54-44a1-4a84-ac01-e2ac052c1855" />

<img width="910" height="458" alt="Screenshot 2026-12-12 153702" src="https://github.com/user-attachments/assets/a4c14a2c-8010-47ac-bde5-47ac72f1c827" />

<img width="908" height="455" alt="Screenshot 2026-12-12 153726" src="https://github.com/user-attachments/assets/33b41b25-481b-4fc6-a49b-a595476c308a" />

<img width="910" height="457" alt="Screenshot 2026-12-12 153751" src="https://github.com/user-attachments/assets/7c7d1719-cd82-4238-80eb-da4b52f12512" />


---

## 6. Model Interpretation

Interpreted the selected model's results to translate
predictive insights into potential business
recommendations for airline management.

<img width="846" height="306" alt="Screenshot 2026-12-12 185904" src="https://github.com/user-attachments/assets/80c5f2ca-a6b1-4d11-86c8-8ba7d8901445" />

<img width="848" height="306" alt="Screenshot 2026-12-12 185925" src="https://github.com/user-attachments/assets/66f71ac4-1368-477f-8378-47946eb6c329" />

<img width="847" height="307" alt="Screenshot 2026-12-12 185946" src="https://github.com/user-attachments/assets/e8a7228d-4002-4e30-8953-b62431039afd" />

<img width="846" height="306" alt="Screenshot 2026-12-12 190015" src="https://github.com/user-attachments/assets/615740ed-c6b7-4c47-9b90-747ada290fa8" />

<img width="846" height="307" alt="Screenshot 2026-12-12 190033" src="https://github.com/user-attachments/assets/70238a52-5f53-4ae5-a9ec-5b3dab40551d" />


[score_code_Gradient Boosting (2).zip](https://github.com/user-attachments/files/36257564/score_code_Gradient.Boosting.2.zip)



---

## Data Source

This project utilizes synthetic airline customer data
created for predictive analytics and educational purposes.
Aurevia is a fictional airline.
