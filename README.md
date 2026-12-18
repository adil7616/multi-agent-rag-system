# silver-octo-enigma
An AI-powered Multi-Agent Retrieval-Augmented Generation (RAG) system built with Python, Flask, Streamlit, CrewAI, and ChromaDB. Upload documents, perform semantic search, retrieve relevant context, and generate accurate, context-grounded answers using LLMs with source tracking and answer verification.


# Multi-Agent RAG System

An intelligent **Retrieval-Augmented Generation (RAG)** application that allows users to upload documents and interact with their content through natural language queries. The system combines semantic search, vector databases, Large Language Models (LLMs), and multi-agent orchestration to deliver context-aware and source-grounded responses.

### Key Features

- **Multi-format Document Processing:** Supports PDF, DOCX, DOC, TXT, Markdown, RTF, and JSON files.
- **Intelligent Text Chunking:** Implements sentence-aware recursive chunking with overlapping text segments.
- **Semantic Search:** Uses Sentence Transformers (`all-MiniLM-L6-v2`) to generate dense embeddings.
- **Vector Database:** Stores document embeddings and metadata in persistent ChromaDB.
- **Multi-Agent Architecture:** Uses CrewAI to coordinate three specialized agents:
  - Researcher – Retrieves relevant information from the knowledge base.
  - Writer – Generates answers based on retrieved evidence.
  - Verifier – Checks generated responses for unsupported claims.
- **LLM Integration:** Supports local Hugging Face Transformers, GGUF models, and the Hugging Face Inference API.
- **REST API:** Flask-powered backend for document ingestion, retrieval, querying, and document management.
- **Interactive Interface:** Streamlit-based interface for uploading documents and chatting with the knowledge base.
- **Source Tracking:** Provides source filenames and similarity scores for retrieved information.

### Technology Stack

Python | Flask | Streamlit | CrewAI | ChromaDB | Sentence Transformers | Hugging Face Transformers | REST APIs

### How It Works

The system follows two main workflows:

1. **Document Ingestion:** Upload documents → Extract text → Split into overlapping chunks → Generate embeddings → Store in ChromaDB.
2. **Question Answering:** Receive query → Perform semantic retrieval → Generate context-grounded answer → Verify answer → Return response with source information.

The application also includes a deterministic fallback workflow when the full CrewAI orchestration is unavailable, ensuring the core RAG functionality remains usable.

### Project Objective

To build a practical, modular, and extensible AI-powered knowledge assistant that combines Retrieval-Augmented Generation with multi-agent collaboration to improve document understanding, information retrieval, and answer reliability.
