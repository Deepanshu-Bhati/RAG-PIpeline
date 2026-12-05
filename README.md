# PDF-Based RAG Application

A Retrieval-Augmented Generation (RAG) application that allows users to upload PDF documents and ask questions based on their content. The application retrieves relevant information from the uploaded documents using semantic similarity search and generates contextual answers using a Large Language Model (LLM).

## 🚀 Features

- **PDF Document Loading:** Extracts text from PDF documents.
- **Text Chunking:** Splits large documents into smaller, manageable chunks using LangChain text splitters.
- **Text Embeddings:** Converts document chunks into numerical vector representations using Sentence Transformers.
- **Vector Database:** Stores and manages document embeddings using ChromaDB.
- **Semantic Search:** Retrieves the most relevant document chunks based on the user's query.
- **LLM Integration:** Uses Groq-powered LLMs through LangChain to generate contextual responses.
- **Context-Aware Answers:** Generates answers based on retrieved document content rather than relying solely on the LLM's pretrained knowledge.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | RAG pipeline and LLM integration |
| LangChain Core | Core abstractions and components |
| LangChain Text Splitters | Document chunking |
| LangChain Groq | Groq LLM integration |
| Sentence Transformers | Generating text embeddings |
| ChromaDB | Vector database |
| PyMuPDF / PyPDF | PDF text extraction |
| NumPy | Numerical operations |
| uv | Python dependency and environment management |

## 🏗️ RAG Architecture

The application follows a Retrieval-Augmented Generation pipeline consisting of two major stages.

### 1. Document Ingestion Pipeline

When a PDF is uploaded, the application processes it through the following steps:

1. **PDF Loading:** Extracts text and document content from the uploaded PDF.
2. **Text Splitting:** Divides the extracted text into smaller chunks to maintain meaningful context.
3. **Embedding Generation:** Converts each chunk into a vector using Sentence Transformers.
4. **Vector Storage:** Stores the generated embeddings, original text chunks, and metadata in ChromaDB.

### 2. Query and Retrieval Pipeline

When a user submits a question:

1. **Query Embedding:** Converts the user's query into a vector using the same embedding model.
2. **Similarity Search:** Searches ChromaDB for the most relevant document chunks.
3. **Context Retrieval:** Retrieves the top relevant chunks based on similarity scores.
4. **LLM Processing:** Passes the retrieved context and user query to the Groq-powered LLM through LangChain.
5. **Answer Generation:** Generates a response grounded in the retrieved document content.

## 🔄 Workflow

```text
             PDF Upload
                 |
                 v
          PDF Text Extraction
                 |
                 v
            Text Chunking
                 |
                 v
          Embedding Generation
                 |
                 v
              ChromaDB
                 |
                 |
       -----------------------
                 |
             User Query
                 |
                 v
          Query Embedding
                 |
                 v
         Semantic Retrieval
                 |
                 v
        Relevant Document Chunks
                 |
                 v
          LangChain + Groq LLM
                 |
                 v
          Contextual Answer
```

## 📦 Installation and Setup

### Prerequisites

- Python 3.13
- uv package manager
- Groq API key

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd RAG
```

### 2. Create and Activate Virtual Environment

```bash
uv sync
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from [Groq Console](https://console.groq.com/keys).

### 4. Run the Application

Use the appropriate Python script or Jupyter Notebook to execute the document ingestion and retrieval pipeline.

## 📂 Project Structure

```text
RAG/
│
├── data/
│   ├── pdf/                 # Input PDF documents
│   └── text_files/          # Extracted text
│
├── vector_store/            # ChromaDB storage
│
├── notebook/
│   ├── document.ipynb       # Document processing
│   └── pdfLoader.ipynb      # PDF loading and extraction
│
├── src/                     # Core application modules
│
├── .env                     # Environment variables
├── .gitignore
├── pyproject.toml           # Project dependencies
├── uv.lock                  # Dependency lock file
└── README.md
```

## 💡 Example Use Case

**Input:** Upload a PDF containing personal, financial, academic, or business information.

**User Query:**

"What are the key points discussed in this document?"

**Processing:**

- The query is converted into an embedding.
- ChromaDB retrieves the most relevant document chunks.
- LangChain passes the retrieved context to the Groq LLM.
- The LLM generates a contextual response.

**Output:** A natural-language answer based on the uploaded PDF.

## 🔐 Security

- Store API keys in environment variables.
- Never commit `.env` files to version control.
- Avoid storing sensitive documents in publicly accessible locations.
- Validate document uploads before processing.

## 🎯 Project Objective

The objective of this project is to build an intelligent document-question-answering system that combines vector search and Large Language Models to make information retrieval from lengthy PDF documents faster, easier, and more effective.

---

**Core Technologies:** Python | LangChain | Groq | Sentence Transformers | ChromaDB | RAG