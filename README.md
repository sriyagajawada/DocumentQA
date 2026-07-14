 Document Question Answering System using RAG

 Overview

This project is an AI-powered **Document Question Answering System** built using **Retrieval-Augmented Generation (RAG)**. It allows users to upload documents (PDFs) and ask questions based on the uploaded content. The system retrieves relevant information from the documents and generates accurate answers using Large Language Models (LLMs).

The project combines document processing, vector search, embeddings, and LLM-based generation to provide context-aware responses.

---

 How It Works (RAG Pipeline)

1. **Document Upload**

   * Users upload PDF documents through the Streamlit interface.
   * The system loads and extracts text from the documents.

2. **Text Processing**

   * Documents are divided into smaller chunks using Recursive Character Text Splitter.
   * Chunking improves retrieval accuracy by creating meaningful text segments.

3. **Text Embeddings**

   * Text chunks are converted into numerical vectors using Hugging Face embedding models.
   * These embeddings capture the semantic meaning of the document content.

4. **Vector Storage**

   * FAISS (Facebook AI Similarity Search) is used to store and search document embeddings.
   * When a user asks a question, FAISS retrieves the most relevant document chunks.

5. **LLM Response Generation**

   * The retrieved context is passed to a Large Language Model.
   * Groq API is used to access fast inference with open-source LLM models.
   * The LLM generates a final answer based on the retrieved information.

---

 Technologies Used

### Frontend

* Streamlit

### Backend / AI Framework

* Python
* LangChain

### Large Language Models

* Groq API
* Llama 3.1 model for response generation

### Embedding Model

* Hugging Face Sentence Transformer models

### Vector Database

* FAISS

### Document Processing

* PyPDF
* LangChain Document Loaders

### Environment Management

* python-dotenv

---

## AI Model Approach

The project uses a combination of:

* **Hugging Face open-source embedding models**

  * Used for converting document text into semantic vectors.

* **Groq-hosted LLM**

  * Used for generating natural language answers from retrieved document context.
  * Provides faster inference compared to traditional API-based LLM execution.

The combination of embeddings + vector retrieval + LLM generation creates a complete RAG pipeline.

---

## Features

* Upload PDF documents
* Extract and process document content
* Generate semantic embeddings
* Perform similarity search using FAISS
* Ask questions related to uploaded documents
* Generate context-aware AI responses
* Secure API key handling using environment variables

---

## Project Workflow

```
PDF Document
      |
      ↓
Text Extraction
      |
      ↓
Text Chunking
      |
      ↓
Hugging Face Embeddings
      |
      ↓
FAISS Vector Database
      |
      ↓
User Question
      |
      ↓
Similarity Search
      |
      ↓
Groq LLM (Llama 3.1)
      |
      ↓
Generated Answer
```

---

## Installation and Setup

### Clone Repository

```bash
git clone <https://github.com/xxxxxxxxxx.git>
cd DocumentQA
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file:

```
GROQ_API_KEY=your_groq_api_key
```

### Run Application

```bash
streamlit run app.py
```

---

## Deployment

The application is deployed using **Streamlit Cloud**.

Deployment steps:

1. Push project code to GitHub.
2. Connect GitHub repository with Streamlit Cloud.
3. Add API keys securely using Streamlit Secrets.
4. Streamlit automatically installs dependencies and hosts the application.

---

## Future Enhancements

* Support multiple document formats (DOCX, PPT, TXT)
* Add conversation memory
* Improve retrieval using advanced vector databases
* Add user authentication
* Implement document summarization
