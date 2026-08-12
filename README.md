# 🛡️ YouTube Comment Spam Classification

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-yellow)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green)

## 📌 Project Overview
This project focuses on Natural Language Processing (NLP) and Machine Learning to automatically classify YouTube comments as either **Spam** (promotional links, sub-for-sub requests, scams) or **Ham** (legitimate, normal user comments). 

The dataset used contains comments from the popular music video *"Shakira - Waka Waka (This Time for Africa)"*. The dataset is collected from: (https://archive-beta.ics.uci.edu/dataset/380/youtube+spam+collection) The goal is to build, train, and compare three different classification models:
1. **Logistic Regression** (Traditional ML)
2. **XGBoost** (Advanced Ensemble ML)
3. **LSTM** (Deep Learning via PyTorch)

---

## 📊 Exploratory Data Analysis (EDA)
Before training the models, we performed EDA to understand the dataset's characteristics:
* **Class Distribution:** We visualized the balance between Spam (1) and Ham (0) comments.
* **Comment Lengths:** We discovered that Spam comments tend to have a significantly higher character count due to the inclusion of URLs, promotional text, and repetitive phrasing, whereas Ham comments are usually short phrases (e.g., "Love this song!").

---

## 📈 Comparative Analysis of Models
We evaluated the models using **Classification Reports (Precision, Recall, F1-Score)**, **Confusion Matrices**, and **ROC-AUC Curves**.

| Model | Architecture Type | Feature Extraction | Performance Summary |
|-------|-------------------|--------------------|---------------------|
| **Logistic Regression** | Linear ML Classifier | TF-IDF | **Excellent Baseline.** Very fast to train and highly interpretable. Performs surprisingly well because spam vocabulary (e.g., "subscribe", "http") is very distinct. |
| **XGBoost** | Tree-based Ensemble | TF-IDF | **Highly Robust.** Handles non-linear relationships in the text data better than Logistic Regression. Usually achieves the highest accuracy and F1-score on tabular/TF-IDF text data. |
| **LSTM (Long Short-Term Memory)** | Recurrent Neural Network | Tokenization + Embeddings | **Context-Aware.** Unlike TF-IDF, LSTM understands the *sequence* and context of words. While it requires more computational power and time to train, it is highly effective at identifying disguised or complex spam patterns. |

**Conclusion:** For simple YouTube spam, **Logistic Regression** and **XGBoost** are highly efficient and accurate. However, as spammers use more conversational and complex sentences to bypass filters, the **LSTM** model becomes the most future-proof solution due to its sequence awareness.

---

## 🚀 Beginner-Friendly Guide to Run the Project

If you are new to Python or Machine Learning, follow these steps to run the project on your local machine!

### 1. Prerequisites
Make sure you have **Python** installed on your computer. You can download it from [python.org](https://www.python.org/).

### 2. Clone the Repository
Open your terminal (Command Prompt or PowerShell on Windows, Terminal on Mac/Linux) and run:
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME

3. Create a Virtual Environment (Highly Recommended)

# Create the virtual environment named '.venv'
python -m venv .venv

# Activate the virtual environment
# On Windows:
.venv\Scripts\activate
# On Mac/Linux:
source .venv/bin/activate

4. Install Dependencies
pip install pandas numpy scikit-learn xgboost torch torchvision torchaudio nltk matplotlib seaborn

5. Run the Code
python your_script_name.py
