📰 Aggregating News Content to Detect News Types Using Machine Learning

MSc Dissertation Project – Rajesh Vanjari

📘 Abstract

This project presents an automated machine learning system designed to classify news articles into predefined categories based on textual content. The solution integrates natural language processing (NLP), feature engineering, and supervised learning techniques to reduce manual effort, enhance content organisation, and support intelligent news filtering.

🎯 Research Objectives

Collect and preprocess news data

Perform NLP cleaning and tokenization

Extract features using TF-IDF and Bag-of-Words

Train multiple machine learning classifiers

Evaluate performance and identify the best model

📂 Dataset

Dataset: UCI News Aggregator
File: uci-news-aggregator.csv
Size: ~97 MB
Source: UCI Machine Learning Repository

🧠 Methodology
1. Preprocessing

Cleaning text

Tokenization

Stopword removal

Lemmatization

Train-test split

2. Feature Engineering

TF-IDF (Unigram + Bigram)

Bag-of-Words (BOW)

Sparse vector representations

3. Models Trained

Logistic Regression

Support Vector Machine (SVM)

Naive Bayes

Random Forest

4. Evaluation

Accuracy

Precision

Recall

F1-score

Confusion matrix

📊 Key Results

SVM with TF-IDF achieved the highest accuracy

Naive Bayes performed well with low computation time

Bigram features improved category differentiation

Full evaluation results available in the /results folder

📁 Repository Structure
news-type-classification-ml/
│
├── notebooks/
│   ├── Rajesh_FPR_Code_Final.ipynb
│   ├── Rajesh_FPR_Code_Progress.ipynb
│   └── Rajesh_IPR_Code.ipynb
│
├── data/
│   └── uci-news-aggregator.csv
│
├── results/
│   ├── BOW_Unigram_Result.csv
│   ├── BOW_Bigram_Result.csv
│   ├── TF_Unigram_Result.csv
│   └── TF_Bigram_Result.csv
│
├── docs/
│   ├── IPR_Rajesh.docx
│   ├── Rajesh.drawio
│   └── Rajesh_Plan.xlsx
│
└── README.md

🛠️ Technologies Used

Python

Scikit-learn

NLTK / spaCy

Pandas & NumPy

Jupyter Notebook

Matplotlib / Seaborn

🚀 How to Run This Project
1️⃣ Clone the repository
git clone https://github.com/rajeshvanjari04/news-type-classification-ml.git
cd news-type-classification-ml

2️⃣ Install dependencies

(If you create requirements.txt)

pip install -r requirements.txt

3️⃣ Open the notebook
jupyter notebook notebooks/Rajesh_FPR_Code_Final.ipynb

4️⃣ Run cells in order

Preprocessing

Feature extraction

Model training

Evaluation

📄 Dissertation

The full dissertation and diagrams are in the /docs folder.

👤 Author

Rajesh Vanjari
MSc Advanced Computer Science
University of Hertfordshire
