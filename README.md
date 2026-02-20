# EnhancedTF_IDF-model-

An advanced NLP framework that elevates the traditional **TF-IDF** algorithm. This project integrates adaptive weighting and refined preprocessing to deliver high-precision document summaries and robust text categorization.

---

## 💡 Overview

While standard TF-IDF is excellent for keyword frequency, it often misses the nuance of context. **EnhancedTF-IDF** addresses this by applying a dynamic weighting layer and a rigorous cleaning pipeline, ensuring that the most semantically significant terms—not just the most frequent—drive the results.

## ✨ Key Features

- **Intelligent Summarization:** Automatically distills lengthy articles into concise highlights while maintaining the original intent.
- **Advanced Feature Engineering:** Uses optimized TF-IDF scores to create "cleaner" vectors for machine learning models.
- **Modular Preprocessing:** A built-in pipeline for:
  - **Tokenization:** Breaking text into manageable units.
  - **Stopword Filtering:** Removing "noisy" words that dilute data.
  - **Stemming:** Reducing words to their root forms for better consistency.
- **Performance Analytics:** Built-in support for evaluating model success via **Precision**, **Recall**, and **F1-score**.

---

## 🛠️ How It Works

The engine follows a linear logic flow to transform raw text into actionable data:

1.  **Refinement:** Cleans and standardizes input documents.
2.  **Scoring:** Calculates importance using an augmented TF-IDF formula with dynamic weights.
3.  **Extraction:** Identifies top-tier sentences for summary generation.
4.  **Vectorization:** Maps text to numerical space for classification (compatible with **SVM**, **Naive Bayes**, etc.).

---

## 💻 Tech Stack

- **Language:** Python 3.x
- **Data Science:** `Pandas`, `NumPy`
- **Machine Learning:** `Scikit-learn`
- **Linguistics:** `NLTK`
- **Visualization:** `Matplotlib`, `Seaborn`

---

## 📊 Dataset & Compatibility

The model has been benchmarked against industry-standard datasets, including:

- **BBC News Archive**
- **20 Newsgroups**
- **Custom Corpora**

**Supported File Types:** `.txt`, `.csv`

---

## 📈 Results

By minimizing vector noise and focusing on contextual cues, this model achieves significantly higher classification accuracy and more readable summaries compared to baseline TF-IDF implementations.

