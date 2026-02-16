# 🧠 Mental Health Sentiment Analysis
**A Multi-Class Classification Project using NLP and Logistic Regression**

---

## 🎯 Purpose & Objective
The goal of this project is to analyze social media statements and classify them into one of seven mental health categories:

* **Anxiety**
* **Bipolar**
* **Depression**
* **Normal**
* **Personality Disorder**
* **Stress**
* **Suicidal**

By leveraging **Natural Language Processing (NLP)**, this tool provides a baseline system for identifying emotional distress in text. It serves as a resource for research, screening, and promoting mental health awareness.

> [!CAUTION]
> ### ⚠️ Disclaimer
> This project is for **educational and research purposes only**.
> * It is **not** a clinical diagnostic tool.
> * If you or someone you know is in crisis, please contact professional medical services or a crisis hotline immediately.

---

## 📊 The Data Science Process

### 1️⃣ Data Cleaning & Inspection
* **Original Dataset Size:** 53,043 entries
* **Missing Values:** We identified and removed **362 rows** where the statement column was empty to maintain feature integrity.
* **Duplicates:** Duplicate statements were purged to prevent the model from overfitting on repetitive social media reposts.
* **Visualization:** Missing data was mapped to ensure dataset integrity before training.

### 2️⃣ Exploratory Data Analysis (EDA)
We observed a significant **class imbalance** within the dataset:

| Category Type | Classes |
| :--- | :--- |
| **Majority Classes** | Normal, Depression |
| **Minority Classes** | Personality Disorder, Stress |

**Impact:** This imbalance required the use of `class_weight='balanced'` during model training to ensure the model didn't become biased toward the majority categories.

### 3️⃣ Text Preprocessing (NLP)
Raw text was converted into a machine-readable format through these steps:
1.  **Lowercasing:** Normalizing all text for consistency.
2.  **Contraction Expansion:** Converting "I'm" → "I am".
3.  **Cleaning:** Removing URLs, punctuation, and special characters.
4.  **Lemmatization:** Reducing words to their root form (e.g., "feeling" and "felt" → "feel").

### 4️⃣ Vectorization (TF-IDF)
We used **TF-IDF** (Term Frequency–Inverse Document Frequency) to transform text into numerical features.
* **N-grams:** Used unigrams and bigrams to capture context (e.g., "not happy").
* **Feature Limit:** Vocabulary was capped at the **top 5,000** most relevant words to optimize performance.

---

## 🚀 Model Performance
We trained a **Logistic Regression** model utilizing `class_weight='balanced'`.

### 📈 Results
* **Overall Accuracy:** `74.10%`

### 🔍 Key Insights
* **High Performance:** The model excels at identifying **Normal** statements (**89% F1-score**).
* **Challenges:** The model struggles with **Personality Disorder** (**45% F1-score**) due to:
    1.  Data sparsity (rarity in the dataset).
    2.  Significant vocabulary overlap with **Depression**.

---

## 🖼️ Sample Application Outputs

### ✅ Normal Prediction
![Normal Prediction](images/Normal.png)

### 😰 Anxiety Prediction
![Anxiety Prediction](images/Anxiety.png)

### ⚡ Stress Prediction
![Stress Prediction](images/Stress.png)