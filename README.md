# 🔎 Information Retrieval of Text Documents Using TF-IDF and Cosine Similarity

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![GUI](https://img.shields.io/badge/GUI-Tkinter%20%7C%20CustomTkinter-green)
![Algorithm](https://img.shields.io/badge/Algorithm-TF--IDF%20%2B%20Cosine%20Similarity-orange)

A desktop-based **Information Retrieval System** that implements **TF-IDF (Term Frequency–Inverse Document Frequency)** and **Cosine Similarity** to retrieve the most relevant text documents based on user search queries.

The system is developed using **Python** with an interactive **Tkinter & CustomTkinter** graphical interface, allowing users to search news articles efficiently through an intuitive desktop application.

---

## 📖 Overview

Searching large collections of text documents manually can be time-consuming. This project addresses that challenge by implementing an Information Retrieval (IR) system that ranks documents according to their similarity to a user's query.

The dataset consists of news articles related to activities of the **Data Science Study Program, Universitas Pembangunan Nasional "Veteran" Jawa Timur**, collected from:

🔗 https://sada.upnjatim.ac.id/category/berita/

The retrieval process applies:

- **TF-IDF** to calculate the importance of words within documents.
- **Cosine Similarity** to measure the similarity between the user's query and every document in the collection.
- Documents are then ranked from the most relevant to the least relevant.

---

## ✨ Features

- 🔍 Search news articles using free-text queries
- 📊 TF-IDF weighting implementation
- 📈 Cosine Similarity ranking
- 🖥 Modern desktop GUI using Tkinter & CustomTkinter
- 📄 Display ranked retrieval results
- ⚡ Fast document searching
- 🎯 Query-based relevance scoring

---

## 🛠 Technologies Used

| Technology | Description |
|------------|-------------|
| Python | Programming Language |
| Tkinter | Desktop GUI |
| CustomTkinter | Modern GUI Components |
| Pandas | Data Processing |
| NumPy | Numerical Computation |
| Scikit-learn | TF-IDF & Cosine Similarity |
| NLTK | Text Preprocessing |

---


## 📂 Dataset

The dataset contains news articles published on the official website of the **Data Science Study Program** at **Universitas Pembangunan Nasional "Veteran" Jawa Timur**.

Source:

https://sada.upnjatim.ac.id/category/berita/

---

## 📊 Algorithms

### TF-IDF (Term Frequency – Inverse Document Frequency)

TF-IDF is used to measure how important a word is in a document relative to the entire document collection. Frequently occurring terms in a document receive higher weights, while commonly occurring terms across many documents receive lower weights.

---

### Cosine Similarity

Cosine Similarity measures the similarity between the query vector and each document vector. The similarity score ranges from **0 to 1**, where:

- **1** → Completely similar
- **0** → Completely different

Documents with higher similarity scores are ranked higher in the search results.

---

## 📚 Scientific Publication

This project has been published in the **Seminar Nasional Teknologi dan Sistem Informasi (SITASI) 2022**.

**Title**

> *TEMU KEMBALI INFORMASI BERITA KEGIATAN PROGRAM STUDI MENGGUNAKAN ALGORITMA PEMBOBOTAN TF-IDF DAN COSINE SIMILARITY*

📄 Paper:

https://sitasi.upnjatim.ac.id/index.php/sitasi/article/view/309

---
