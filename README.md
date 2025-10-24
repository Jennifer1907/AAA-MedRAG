# 🩺 AAA_AI_Assistant  
> **Retrieval-Augmented AI Assistant for Abdominal Aortic Aneurysm (AAA) Management**

![AAA_AI_Assistant Banner](https://img.shields.io/badge/RAG-Powered-blueviolet?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![LangChain](https://img.shields.io/badge/Built%20with-LangChain-orange?style=flat-square)
![Groq LLM](https://img.shields.io/badge/LLM-Groq-lightgrey?style=flat-square)

---

## 🧠 Overview

**AAA_AI_Assistant** is an open-source **Retrieval-Augmented Generation (RAG)** system built to assist clinicians, researchers, and students in making evidence-based decisions for **Abdominal Aortic Aneurysm (AAA)** management.  

This project integrates the **European Society for Vascular Surgery (ESVS) 2024 AAA Guidelines** into an interactive, explainable AI assistant capable of answering guideline-specific questions, suggesting interventions, and summarizing recommendations — all with **traceable, verifiable sources**.

---

## ⚙️ Features

- 🩻 **Guideline-grounded reasoning** — responses strictly based on *ESVS 2024 AAA Guidelines*.  
- 🔍 **RAG architecture** — combines semantic retrieval (FAISS) with Groq LLM-powered synthesis.  
- 🧩 **Modular pipeline** — each step (load → chunk → embed → retrieve → generate) is fully reproducible.  
- 💡 **Transparent citations** — each answer includes linked guideline sections for auditability.  
- 🧪 **Jupyter-friendly** — designed for reproducible research and clinical NLP prototyping.  
- 🧱 **Extensible** — can easily be adapted for other vascular or cardiology domains.  

---

## 🧬 Architecture

```mermaid
graph TD
A[📄 ESVS AAA PDF] --> B[🧩 LangChain Document Loader]
B --> C[🧠 Semantic Chunker]
C --> D[🪄 Embeddings via HuggingFace]
D --> E[💾 FAISS Vector Store]
E --> F[🔍 Retriever]
F --> G[🗣️ Groq LLM Composer]
G --> H[📤 Structured Response with Citation]

**## 🚀 Getting Started**
1️⃣ Clone the repository
git clone https://github.com/ha-nguyen/AAA_AI_Assistant.git
cd AAA_AI_Assistant
2️⃣ Create environment
python -m venv venv
source venv/bin/activate  # (Linux/Mac)
venv\Scripts\activate     # (Windows)
3️⃣ Install dependencies
pip install -r requirements.txt
4️⃣ Run the Jupyter notebook
jupyter notebook AAA_AI_Assistant.ipynb

## 🧩 Directory Structure
AAA_AI_Assistant/
│
├── data/
│   └── ESVS_2024_AAA_Guideline.pdf     # Reference document
│
├── notebooks/
│   └── AAA_RAG_Workflow.ipynb          # Main notebook
│
├── modules/
│   ├── loader.py                       # PDF loader & cleaner
│   ├── embedder.py                     # Embedding functions
│   ├── retriever.py                    # FAISS vector retrieval
│   └── generator.py                    # Groq LLM-based response
│
├── requirements.txt
└── README.md
🩸 Example Query
User:
“What are the indications for elective repair of abdominal aortic aneurysm in men and women?”

Assistant:
According to ESVS 2024 Guideline Section 4.2:
Elective repair is recommended for men with AAA ≥55 mm.
For women, ≥50 mm or rapidly expanding aneurysm (>10 mm/year).
Citation: ESVS 2024 AAA Guideline, Page 32.

🧑‍💻 Tech Stack
Component	Description
LangChain	Framework for RAG pipeline construction
FAISS	Local vector store for semantic retrieval
Groq LLM	Fast inference for large language models
PyPDFLoader / HuggingFace Embeddings	Document ingestion & encoding
Jupyter Notebook	Interactive environment for research and debugging

🧭 Roadmap
 Build end-to-end RAG pipeline
 Integrate ESVS 2024 AAA Guideline
 Add prompt evaluation metrics (faithfulness, context relevance)
 Extend to other vascular diseases (carotid, peripheral artery)
 Deploy via Gradio/Streamlit clinical interface

🧾 Citation
If you use this work, please cite:
Ha Nguyen. (2025). AAA_AI_Assistant: Retrieval-Augmented AI Assistant for Abdominal Aortic Aneurysm Management.
GitHub Repository: https://github.com/ha-nguyen/AAA_AI_Assistant

🫀 Acknowledgments
Special thanks to:
European Society for Vascular Surgery (ESVS) for the open access 2024 AAA Guideline.
LangChain and Groq teams for enabling modular and efficient RAG development.
Mentors and collaborators at Albert Einstein College of Medicine
