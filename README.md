# 📧 Email Spam Detection using TF-IDF & XGBoost

A machine learning model that classifies emails as **Spam** or **Ham (not spam)** using TF-IDF text vectorization and an XGBoost classifier, achieving **98.2% accuracy**.

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Future Improvements](#-future-improvements)
- [Author](#-author)
- [Acknowledgments](#-acknowledgments)

---

## 🔎 Overview

Spam emails clutter inboxes and can carry phishing or scam content. This project builds a text classification pipeline that reads raw email text, cleans it, converts it into numerical features with **TF-IDF**, and trains an **XGBoost** classifier to automatically flag spam.

## 📊 Dataset

- **File used:** `emails.csv`
- **Columns:** `text` (raw email content) and `spam` (label — `1` = spam, `0` = ham)
- **Source:** [Spam Email Dataset – Kaggle](https://www.kaggle.com/datasets/jackksoncsie/spam-email-dataset)

> ⚠️ The dataset file is **not included** in this repo. Download `emails.csv` and place it in the project root before running the notebook.

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data Handling | Pandas, NumPy |
| Text Features | scikit-learn (`TfidfVectorizer`) |
| Model | XGBoost (`XGBClassifier`) |
| Evaluation | scikit-learn (`accuracy_score`, `confusion_matrix`, `classification_report`) |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

## 🔁 Project Workflow

1. **Data Loading** — Read `emails.csv` into a Pandas DataFrame.
2. **Text Cleaning:**
   - Convert all email text to lowercase.
   - Remove duplicate rows.
   - Strip special characters/punctuation using regex, keeping only words and whitespace.
3. **Feature/Target Split** — `X` = email text, `y` = spam label.
4. **TF-IDF Vectorization** — Convert raw text into numerical feature vectors with `TfidfVectorizer`.
5. **Train-Test Split** — 70/30 split (`random_state=42`).
6. **Model Training** — Fit an `XGBClassifier` on the TF-IDF features.
7. **Evaluation** — Generate predictions and assess performance with accuracy, a confusion matrix, and a classification report.
8. **Visualization:**
   - Confusion matrix heatmap
   - Spam vs. Ham class distribution bar chart
   - XGBoost accuracy bar chart

## 📈 Results

| Model | Accuracy |
|---|---|
| XGBoost (TF-IDF features) | **98.2%** |

The confusion matrix and classification report (precision, recall, F1-score) in the notebook give a more detailed breakdown of how well the model distinguishes spam from legitimate emails.

## 📂 Project Structure

```
email-spam-detection/
├── code.ipynb                # Main notebook: cleaning, TF-IDF, XGBoost model, evaluation
├── requirements.txt          # Python dependencies
├── README.md                 # Project documentation (this file)
└── .gitignore                # Files/folders excluded from version control
```

> 💡 Tip: consider renaming `code.ipynb` to something more descriptive, like `Email_Spam_Detection.ipynb`, before pushing to GitHub.

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/<your-username>/email-spam-detection.git
cd email-spam-detection
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Add the dataset**

Place `emails.csv` (with `text` and `spam` columns) in the project root folder.

**4. Run the notebook**
```bash
jupyter notebook code.ipynb
```

## 🔮 Future Improvements

- Try other models (Naive Bayes, SVM, Logistic Regression) for comparison
- Use n-grams or word embeddings instead of plain TF-IDF
- Tune XGBoost hyperparameters with `GridSearchCV`
- Handle class imbalance explicitly (e.g., with class weights or SMOTE)
- Deploy as a simple web app or API for real-time email scoring

## 👤 Author

- **Zaid Qasim**

## 🙏 Acknowledgments

- Dataset: [Spam Email Dataset – Kaggle](https://www.kaggle.com/datasets/jackksoncsie/spam-email-dataset)
