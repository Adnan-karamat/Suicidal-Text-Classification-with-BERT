# Suicidal-Text-Classification-with-BERT
Fine-tuned BERT-based model for suicidal intent detection in social media text. Includes preprocessing, model training, evaluation, and visualization. Part of my research in suicidal prediction using NLP.
# 🧠 Suicidal Text Classification with BERT

This repository contains an implementation of a **BERT-based suicidal text classification model**, developed as part of my ongoing research on mental health prediction using Natural Language Processing (NLP).  
The notebook demonstrates how transformer-based architectures can detect **suicidal intent and mental health cues** in social media text, enabling early intervention and awareness tools.

---

## 🔍 Overview

- **Model Used:** BERT (Bidirectional Encoder Representations from Transformers)
- **Objective:** Detect suicidal or non-suicidal intent in social media posts
- **Framework:** PyTorch + Transformers (Hugging Face)
- **Dataset:** Custom/preprocessed dataset containing labeled mental health-related tweets
- **Language:** Python 3  
- **Environment:** Kaggle Notebook / Jupyter Notebook

---

## 📊 Key Features

✅ Text preprocessing and cleaning  
✅ Tokenization using BERT tokenizer  
✅ Model fine-tuning for binary classification  
✅ Training and validation loop implementation  
✅ Evaluation with accuracy, precision, recall, F1-score  
✅ Visualization of metrics and predictions  

---

## 🧩 Model Architecture


The architecture leverages **contextual embeddings from BERT**, fine-tuned on the suicidal text dataset for precise classification.

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/adnankaramat/Suicidal-Text-Classification-with-BERT.git
   cd Suicidal-Text-Classification-with-BERT
jupyter notebook classification-sucidal-with-bert.ipynb
pip install transformers torch pandas numpy matplotlib scikit-learn
