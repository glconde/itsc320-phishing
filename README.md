# Phishing Email Detection

A machine learning project that classifies emails as **phishing** or **legitimate** using Python and scikit-learn.  
Implements data preprocessing, feature extraction, model training, and evaluation to demonstrate an end-to-end ML workflow for realistic phishing detection.

---

## 🧠 Overview
This project explores classical machine learning techniques for identifying phishing emails using a synthetic dataset with high variability.  
The dataset includes diverse message subjects, bodies, and URLs with intentional noise such as typos and overlapping patterns, reflecting real-world challenges in phishing detection.

---

## ⚙️ Tech Stack
- **Python 3.x**
- **pandas**, **numpy**
- **scikit-learn** (MultinomialNB – Naive Bayes)
- **matplotlib**, **seaborn**
- **Jupyter Notebook**

---

## 📈 Key Steps
1. **Data Preparation** – Cleaned and preprocessed email text data from `phishing_dataset.csv`.  
2. **Feature Extraction** – Applied TF-IDF vectorization for subject and body text features.  
3. **Model Training** – Trained a Naive Bayes (MultinomialNB) classifier for binary classification.  
4. **Evaluation** – Generated confusion matrix and classification report.  
5. **Result Export** – Saved prediction outputs to `phishing_predictions.csv` for review.

---

## 📊 Results
The Naive Bayes classifier achieved approximately **85% accuracy** on test data,  
with balanced precision and recall across phishing and legitimate samples.  
This demonstrates a generalizable model that performs well on noisy, real-world email data.

---

## 🚀 Usage
Clone the repository and open the notebook:
```bash
git clone https://github.com/glconde/itsc320-phishing.git
cd phishing-detection
jupyter notebook Phishing_Detection_Group1.ipynb


👤 Primary Author (Group1)
George Conde