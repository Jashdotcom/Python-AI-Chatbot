# Python AI Chatbot

A Python-based AI chatbot project that uses **Retrieval-Augmented Generation (RAG)** to work with document-based information. The project combines PDF processing, text embeddings, vector storage, and retrieval to support context-aware question answering.

## Overview

Traditional chatbots generate responses primarily from the information they have learned during training. A RAG-based chatbot can retrieve relevant information from an external document collection and use that information when generating responses.

This project explores that approach by combining document processing, embedding generation, vector database storage, and retrieval-based answer generation.

## Features

- **PDF Processing:** Process PDF documents and prepare their content for retrieval.
- **Text Embeddings:** Convert text into numerical vector representations.
- **Vector Database:** Use ChromaDB for storing and working with vector data.
- **Semantic Retrieval:** Retrieve relevant information based on a user's query.
- **AI-Powered Responses:** Generate answers using retrieved document context.
- **Python Backend:** Built using Python and Django-related components.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Django | Backend framework |
| ChromaDB | Vector database |
| Sentence Transformers | Text embedding generation |
| PyPDF | PDF text extraction |
| OpenAI Python SDK | AI model integration |
| SQLite | Database |

## Project Structure

```text
Python-AI-Chatbot/
│
├── AI/
├── Documents/
├── chatbot/
├── chroma_db/
├── chromadb/
│
├── app.py
├── manage.py
├── embedding.py
├── pdf_processor.py
├── rag_answer.py
├── rag_ingest.py
├── retrieve.py
├── vector_db.py
│
├── requirements.txt
└── .gitignore
```

## How It Works

The project follows a document-based retrieval workflow:

1. **Document Input:** PDF documents are provided as the knowledge source.
2. **Text Extraction:** Document content is extracted and prepared for processing.
3. **Embedding Generation:** Text is converted into vector embeddings.
4. **Vector Storage:** Embeddings are stored in ChromaDB.
5. **Query Processing:** A user's question is converted into a representation suitable for retrieval.
6. **Context Retrieval:** Relevant document information is retrieved.
7. **Answer Generation:** Retrieved context is used to generate an AI response.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Jashdotcom/Python-AI-Chatbot.git
```

### 2. Navigate to the project directory

```bash
cd Python-AI-Chatbot
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

If your AI model integration requires an API key, configure it through environment variables. Never commit API keys or other secrets to GitHub.

### 6. Run database migrations

```bash
python manage.py migrate
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open the local development address:

```text
http://127.0.0.1:8000/
```

*Note: These are the standard Django startup steps. Verify the required environment variables, document setup, and actual application entry point before following the instructions.*

## Learning Outcomes

Through this project, I explored:

- Python backend development.
- Working with PDF documents.
- Text embeddings and semantic search.
- Vector databases and ChromaDB.
- Retrieval-Augmented Generation (RAG).
- Connecting AI components in a Python application.

## Future Improvements

- Improve document upload and processing workflows.
- Add support for additional document formats.
- Improve retrieval accuracy.
- Add conversation history.
- Implement user authentication and document management.
- Add automated tests and error handling.

## Author

**Jash Mistry**

- GitHub: [@Jashdotcom](https://github.com/Jashdotcom)

---

*Built as a learning project to explore Python, backend development, and Retrieval-Augmented Generation.*
