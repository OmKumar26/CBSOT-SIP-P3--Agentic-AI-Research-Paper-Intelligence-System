# 🧠 Agentic Research Paper Intelligence System

An **Agentic AI-powered Research Paper Intelligence System** that enables intelligent exploration of research papers using Large Language Models (LLMs), semantic search, and autonomous tool selection. Built with **LangChain Agents**, **Sentence Transformers**, **FAISS**, and **Google Gemini**, the system can understand user queries, decide which tools to use, and generate meaningful insights from research papers.

---

## 📌 Project Overview

Traditional research paper assistants rely on a fixed Retrieval-Augmented Generation (RAG) pipeline. This project extends that approach by implementing an **Agentic AI architecture**, where an intelligent agent dynamically selects the appropriate tools based on the user's query.

The system performs tasks such as semantic search, research paper summarization, keyword extraction, and paper comparison through autonomous tool orchestration.

---

## 🚀 Features

- 📄 Research Paper Semantic Search
- 🤖 Agentic AI using LangChain Agents
- 🧠 Autonomous Tool Selection
- 📝 Research Paper Summarization
- 🔑 Keyword Extraction using KeyBERT
- 📊 Paper Comparison
- 🔍 Vector Search using FAISS
- 📚 Sentence Embeddings with Sentence Transformers
- 💬 Google Gemini LLM Integration

---

## 🏗️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Notebook | Jupyter Notebook / Google Colab |
| LLM | Google Gemini |
| Agent Framework | LangChain |
| Embeddings | Sentence Transformers |
| Vector Database | FAISS |
| Summarization | Hugging Face Transformers |
| Keyword Extraction | KeyBERT |
| Dataset | Hugging Face Datasets |

---

## ⚙️ Agentic AI Workflow

```text
                User Query
                     │
                     ▼
             LangChain Agent
                     │
     ┌───────────────┼────────────────┐
     │               │                │
Semantic Search  Summarization  Keyword Extraction
     │               │                │
     └───────────────┼────────────────┘
                     │
              Paper Comparison
                     │
                     ▼
              Final Response
```

The agent intelligently determines which tool(s) to invoke based on the user's request, executes them, and combines the outputs into a coherent response.

---

## 📂 Dataset

This project uses the **ML-ArXiv-Papers** dataset available through the Hugging Face Datasets library.

**Dataset Link:**

https://huggingface.co/datasets/CShorten/ML-ArXiv-Papers

The dataset is automatically downloaded when the notebook is executed. No manual download is required.

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/OmKumar26/CBSOT-SIP-P3-Agentic-AI-Research-Paper-Intelligence-System.git

cd Agentic-AI-Research-Paper-Intelligence-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Agentic_AI_Research_Paper_Intelligence_System.ipynb
```

---

## ▶️ Usage

1. Install the required dependencies.
2. Configure your Google Gemini API key.
3. Run the notebook cells sequentially.
4. The agent will:
   - Load the research paper dataset
   - Generate embeddings
   - Build the FAISS index
   - Execute semantic search
   - Summarize papers
   - Extract keywords
   - Compare research papers
   - Generate intelligent responses using Agentic AI

---

## 📁 Repository Structure

```
Agentic-Research-Paper-Intelligence-System/
│
├── Coding_Blocks_Research_Paper_Intelligence_System.ipynb
├── requirements.txt
└── README.md
```

---

## 🎯 Future Enhancements

- Multi-document reasoning
- Citation recommendation
- Research trend analysis
- Methodology extraction
- Interactive web interface
- Multi-agent collaboration

---

## 📖 Learning Outcomes

This project demonstrates practical implementation of:

- Agentic AI
- Large Language Models (LLMs)
- LangChain Agents
- Semantic Search
- Vector Databases (FAISS)
- Sentence Embeddings
- Research Paper Intelligence Systems
- Retrieval-Augmented AI Concepts

---

## 📜 License

This project is intended for educational and learning purposes.
