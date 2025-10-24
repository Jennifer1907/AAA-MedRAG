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
```

---

## 🧬 Thank you
Special thanks to:
European Society for Vascular Surgery (ESVS) for the open access 2024 AAA Guideline.
LangChain and Groq teams for enabling modular and efficient RAG development.
Mentors and collaborators at Albert Einstein College of Medicine
