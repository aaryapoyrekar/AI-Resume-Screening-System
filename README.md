# 🧠 AI-Based Resume Screening & Job Matching System

An end-to-end **Machine Learning + NLP project** that automatically screens resumes against job descriptions, ranks candidates based on relevance, identifies **skill overlap and missing skills**, and supports **PDF resume uploads with CSV report generation**.

This project simulates a real-world **Applicant Tracking System (ATS)** used in HR tech.

---

## 🚀 Features

- 📄 Resume parsing from structured data and uploaded PDF files  
- 🧹 Text cleaning & NLP preprocessing  
- 🔢 TF-IDF vectorization for text representation  
- 📐 Cosine similarity–based resume–job matching  
- 🧠 Skill overlap & missing skill gap analysis (explainable AI)  
- 📊 Candidate ranking with match percentage  
- 📁 Exportable CSV reports for recruiters  
- 🔐 Secure Kaggle dataset access using Google Colab Secrets  

---

## 🏗️ Project Architecture

Here you go 👍 — clean, README-ready Markdown format (works perfectly on GitHub):

Resume / PDF Upload
--->
Text Extraction & Cleaning
--->
TF-IDF Vectorization
--->
Cosine Similarity Matching
--->
Skill Overlap & Gap Analysis
--->
Candidate Ranking
--->
CSV Export / Dashboard-Ready Output

---

## 🛠️ Tech Stack

- **Language:** Python  
- **NLP:** NLTK  
- **ML:** Scikit-learn  
- **Vectorization:** TF-IDF  
- **Similarity Metric:** Cosine Similarity  
- **PDF Parsing:** pdfplumber  
- **Data Handling:** Pandas, NumPy  
- **Environment:** Google Colab  

---

## 📊 Datasets Used

- **Resume Dataset:** Resume Entities for NER (JSON-based resumes)  
- **Job Description Dataset:** Data Scientist Jobs Dataset (CSV)  

Datasets are accessed programmatically using the **Kaggle API with Colab Secrets** for secure authentication.

---

## ⚙️ Workflow Steps

1. **Dataset Loading & Authentication**
   - Secure Kaggle API access via Colab Secrets
   - Download resume and job description datasets

2. **Text Preprocessing**
   - Lowercasing, punctuation removal
   - Stopword removal
   - Lemmatization

3. **Text Vectorization**
   - TF-IDF with unigrams and bigrams
   - Shared feature space for resumes and jobs

4. **Resume–Job Matching**
   - Cosine similarity calculation
   - Resume ranking by match score

5. **Skill Analysis (Standout Feature)**
   - Extract predefined technical skills
   - Identify matched and missing skills

6. **PDF Resume Support**
   - Upload resume PDFs
   - Extract and preprocess text
   - Match against job descriptions

7. **Result Export**
   - Generate CSV reports with:
     - Resume index
     - Match score
     - Matched skills
     - Missing skills

---

## 📈 Sample Output

**Resume Index:** 12  
**Match Score:** 41.87%

### ✅ Matched Skills
- Python
- Data Analysis
- Pandas

### ❌ Missing Skills
- SQL
- Machine Learning
- Tableau

---

## 🧪 How to Run (Google Colab)

1. Open the notebook in **Google Colab**
2. Add the following secrets in Colab:
   - `KAGGLE_USERNAME`
   - `KAGGLE_KEY`
3. Run cells step by step:
   - Dataset download
   - Preprocessing
   - Vectorization
   - Matching & skill analysis
4. (Optional) Upload a PDF resume to test real-world usage
5. Download the generated CSV report

---

## 📌 Resume Description (Use This)

**AI-Based Resume Screening & Job Matching System**  
- Built an end-to-end NLP-based resume screening system using TF-IDF and cosine similarity  
- Implemented explainable skill overlap and missing skill gap analysis  
- Added PDF resume upload support with automated text extraction  
- Generated recruiter-ready CSV reports for candidate shortlisting  

---

## 🔮 Future Enhancements

- Streamlit web interface for recruiters  
- Sentence-BERT embeddings for semantic matching  
- Job-role-specific skill taxonomies  
- Model performance visualization dashboard  

---

## 👤 Author

**Aarya Poyrekar**  
Computer Science & Engineering (AI & ML)  
📌 Major Machine Learning Project | Resume-Grade ATS System

---

⭐ If you find this project useful, consider starring the repository!
