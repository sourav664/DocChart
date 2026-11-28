# DocChat – Multi-Agent RAG System


[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-Framework-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-FF6F61?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![Docling](https://img.shields.io/badge/Docling-Document%20Processing-5B6CFF?style=for-the-badge)](https://docling-project.github.io/docling/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Database-FF6F00?style=for-the-badge)](https://www.trychroma.com)
[![Gradio](https://img.shields.io/badge/Gradio-UI-F97316?style=for-the-badge&logo=gradio&logoColor=white)](https://www.gradio.app)
[![RAG](https://img.shields.io/badge/RAG-Hybrid%20Retrieval-8A2BE2?style=for-the-badge)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)


An AI-powered document assistant that uses Retrieval-Augmented Generation (RAG) and LangGraph multi-agent workflows to answer questions from uploaded documents.

## Project Overview

The following diagram illustrates the complete workflow of the Multi-Agent RAG system, including document processing, retrieval, research, verification, and response generation.

![Multi-Agent RAG Project Overview](project-overview_rag.png)

## Key Features

- **Document Processing:** Extract content from PDF, DOCX, TXT, and Markdown files using Docling.
- **Hybrid Retrieval:** Combine BM25 and vector search to retrieve relevant document chunks.
- **Research Agent:** Generate queries and retrieve relevant information.
- **Verification Agent:** Evaluate generated answers and trigger additional research when necessary.
- **Self-Correction:** Improve answer reliability through iterative research and verification.
- **Gradio Interface:** Interact with documents through a user-friendly interface.
- **Document Caching:** Use SHA-256 hashing to avoid processing duplicate documents.

## Tech Stack

- Python 3.11
- LangChain
- LangGraph
- Docling
- ChromaDB
- Gradio
- OpenAI LLM

## Installation

```bash
git clone https://github.com/sourav664/DocChart.git

python3.11 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

## Run the Application

```bash
python app.py
```

Open the application at:

`http://127.0.0.1:5000`

## Project Goal

Demonstrate how hybrid retrieval, multi-agent collaboration, document research, and answer verification can work together to build a more reliable RAG application.

## 🌟 About Me

Hi there! I'm **Sourav Raj**, a **Data Enthusiast** who loves exploring data, building practical solutions, and making working with data enjoyable and engaging!

Feel free to connect on LinkedIn or explore my other projects.

🔗 LinkedIn: https://www.linkedin.com/in/sourav664