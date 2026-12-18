# 🚀 Build-RAGAI – Custom AI Agents & RAG with LangChain

## 📌 Overview

**Build-RAGAI** is a hands-on educational project focused on building **custom AI agents and Retrieval-Augmented Generation (RAG) pipelines** using **LangChain (Python)**.

The repository contains **code snippets, Jupyter notebooks, and end-to-end examples** that demonstrate how to build production-style AI systems using LLMs, vector databases, tools, and memory.

## 🎯 Key Learning Goals

* Build AI agents with **memory, tools, and reasoning**
* Implement **RAG pipelines** using multiple data sources
* Work with **vector databases** (FAISS, Pinecone, ChromaDB, MongoDB)
* Understand **LangChain Expression Language (LCEL)**
* Create **privacy-friendly local AI workflows**
* Explore **speech, image, and multimodal AI use cases**

---

## 🧱 Project Structure

```
Build-RAGAI/
│
├── src/
│   ├── langchain/
│   │   ├── codesnippets/
│   │   ├── notebooks/
│   │   └── packages/
│   │
│   ├── opai/              # Legacy OpenAI examples
│   └── transformers/     # HuggingFace Transformers examples
│
├── LICENSE
└── README.md
```

---

## 🧠 LangChain (Core Focus)

### 🔹 Code Snippets

Reusable Python components for agents and retrieval:

* `bufferwindow_memory.py` – Conversational memory (legacy)
* `chatopenai.py` – LLM chat wrapper (legacy)
* `multi_queryvector_retrieval.py` – Advanced multi-query retriever

---

### 🔹 Jupyter Notebooks

Step-by-step tutorials covering real-world use cases:

#### ✅ LangChain v1.0

* **DeepSeek Agent** – Memory, tools, web search, calculator

#### 🕰 Legacy (Preserved)

* RAG fundamentals
* Multi-source document loaders
* Custom agent tools
* Image & video generation
* LangSmith tracing
* MongoDB RAG
* FAISS, Pinecone & ChromaDB
* LangChain Runnables & Chains (LCEL)

---

### 🔹 End-to-End Examples

Production-ready scripts and demos:

* Agent-based RAG pipelines
* Streamlit chatbot
* Directory & PDF loaders
* FAISS retrievers
* Pinecone vector search integrations

---

## 🤖 OpenAI (Legacy)

Examples using the OpenAI Python SDK:

* Text-to-Speech (Whisper)
* RAG with Pinecone

> ⚠️ Uses older LangChain APIs

---

## 🧪 Transformers (HuggingFace)

Local and privacy-focused AI workflows:

* Text generation pipelines
* Whisper ASR demos
* CLI audio transcription tools
* Model fine-tuning with Accelerate

---

## ⚙️ Getting Started

### 🔧 Environment Setup

#### Unix / macOS

```bash
pip install virtualenv
virtualenv .venv
source .venv/bin/activate
```

#### Windows

```bash
pip install virtualenv
virtualenv .venv
.venv\Scripts\activate
```

---

### 📦 Dependency Management

This project uses **PDM**, but for **LangChain v1.0 notebooks**, creating notebook-specific environments is recommended.

```bash
pip install -U pdm
pdm install
```

Activate environment:

```bash
source .venv/bin/activate   # macOS/Linux
.venv\Scripts\activate      # Windows
```

---

### 📓 Jupyter Kernel Setup

* Open notebooks in VS Code or Jupyter
* Select Python interpreter from `.venv`
* Avoid using global Python environments

---

## 🪪 License

This project is licensed under the **MIT License**.
See the [LICENSE](./LICENSE) file for details.

---

## ⭐ Final Notes

This repository is ideal for:

* AI Engineers
* Python Developers
* RAG / LLM Enthusiasts
* LangChain learners
* Portfolio projects & experimentation

If you’re building real-world AI systems—this repo gives you the **practical foundation**.

