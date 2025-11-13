# 🦸‍♂️ Marvel Movie Scripts – Word2Vec Model

## 📘 Overview
This project demonstrates how to build and visualize a **Word2Vec model** using dialogues from **Marvel Cinematic Universe (MCU)** movie scripts.  
By training on text data from various Marvel movie scripts, we explore how word embeddings capture semantic relationships between characters, themes, and objects.

---

## 🧩 Project Objectives
- Preprocess multiple Marvel movie scripts.
- Train a **Word2Vec** model using `gensim`.
- Explore semantic relationships between characters and words.
- Visualize embeddings in **3D space** using PCA and Plotly.

---

## 🧠 Key Concepts
- **Word2Vec:** A neural network model that converts words into continuous vector representations, allowing similar words to have similar embeddings.
- **Tokenization:** Splitting text into smaller units (sentences, words).
- **PCA (Principal Component Analysis):** Used to reduce high-dimensional word vectors into 3D for visualization.
- **Visualization:** Plotting embeddings using `plotly.express`.

---

## 📂 Dataset
The project uses the following Marvel movie scripts (text files):
import kagglehub

# Download latest version
path = kagglehub.dataset_download("pdunton/marvel-cinematic-universe-dialogue")

print("Path to dataset files:", path)

---

## ⚙️ Requirements

Install dependencies before running the notebook:

```bash
pip install numpy pandas gensim nltk plotly scikit-learn
