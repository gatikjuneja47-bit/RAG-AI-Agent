# PDF RAG Agent

An interactive Retrieval-Augmented Generation (RAG) web app that lets you upload PDF documents and chat with them using an AI agent backed by vector search and conversation memory.

## Features
- **Multi-PDF Upload:** Upload one or more PDF files directly through the Streamlit interface and process them on demand.
- **Semantic Search:** Splits documents into overlapping chunks and indexes them in an in-memory vector store using Google Gemini embeddings.
- **Agentic Retrieval:** Uses a LangChain agent with a custom `retrieve_context` tool to fetch the top 3 relevant document chunks for each query.
- **Conversation Memory:** Maintains thread-based chat context across follow-up questions with LangGraph's `InMemorySaver`.

## Tech Stack
- **Frontend:** Streamlit
- **Orchestration & Memory:** LangChain, LangGraph
- **LLM:** Groq (`openai/gpt-oss-20b`)
- **Embeddings:** Google Generative AI (`gemini-embedding-2-preview`)
- **Document Loading & Vector Store:** `PyPDFDirectoryLoader`, `RecursiveCharacterTextSplitter`, `InMemoryVectorStore`

## Setup & Usage

1. **Install dependencies:**
   ```bash
   pip install streamlit python-dotenv langchain langchain-community langchain-text-splitters langchain-google-genai langchain-groq langgraph pypdf

## Prerequisites (For New Users)

## Before running the app, make sure you have the following set up:

### 1. API Keys (`.env` file)
Create a file named `.env` in the same directory as `5_rag_agent.py` and add your **Google Gemini** and **Groq** API keys:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
GROQ_API_KEY=your_groq_api_key_here
