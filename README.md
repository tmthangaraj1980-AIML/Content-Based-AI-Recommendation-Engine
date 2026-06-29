# Tech Stack Recommender: Content-Based AI Recommendation Engine

## 📌 Project Overview
This project demonstrates a content-based recommendation system that suggests career paths based on user skills. It uses **TF-IDF vectorization** and **Cosine Similarity** to match user input with job role attributes.

## 🎯 Problem Statement
Modern learners and professionals face choice overload when deciding which career paths or technologies to pursue. Without guidance, they struggle to align their skills with relevant job roles. Existing solutions often rely on large datasets of user behavior, which are unavailable in early stages.

## 🎯 Objective
- Accept user skills/preferences as input  
- Transform them into weighted vectors using TF-IDF  
- Apply Cosine Similarity to match user profiles with job role attributes  
- Output the Top-N most relevant career paths  

## ⚙️ Tech Stack
- Python  
- Pandas  
- Scikit-learn  
- Jupyter Notebook  

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/DECODELABS_PROJECT3.git


2. Navigate to the project folder:

bash
cd DECODELABS_PROJECT3
Create and activate a virtual environment:

3. bash
python -m venv .venv
.venv\Scripts\activate   # Windows
source .venv/bin/activate # Mac/Linux
Install dependencies:

4. bash
pip install -r requirements.txt
Launch Jupyter Notebook:

5. bash
jupyter notebook

6. Open AI_reccommand.ipynb and run the cells step by step.

| JobRole | Skills | SimilarityScore |
| --- | --- | --- |
| Cloud Architect | Cloud Computing AWS Azure GCP Automation | 0.60 |
| Data Scientist | Python SQL Machine Learning Data Analysis | 0.21 |
| DevOps Engineer | AWS Docker Kubernetes CI/CD Automation | 0.14 |