# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application

**Using uv (recommended):**
```bash
./run.sh
```

**Using Python venv (alternative):**
```bash
# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install chromadb anthropic sentence-transformers fastapi uvicorn python-multipart python-dotenv

# Run the server
cd backend && python -m uvicorn app:app --reload --port 8000
```

### Environment Setup
Create `.env` file from example:
```bash
cp .env.example .env
# Add your ANTHROPIC_API_KEY to the .env file
```

## Architecture Overview

### RAG System Flow
1. **Document Ingestion**: Course documents in `/docs/` are processed on startup
2. **Vector Storage**: ChromaDB stores document embeddings using Sentence Transformers
3. **Query Processing**: User queries trigger semantic search to find relevant chunks
4. **AI Generation**: Claude API generates responses using retrieved context
5. **Session Management**: Conversation history maintained per session

### Core Components

**RAGSystem** (`backend/rag_system.py`): Main orchestrator coordinating all components
- Manages document processing, vector search, and AI generation
- Handles session management and tool integration

**VectorStore** (`backend/vector_store.py`): ChromaDB interface for semantic search
- Stores course metadata and content chunks as embeddings
- Performs similarity search with configurable result limits

**AIGenerator** (`backend/ai_generator.py`): Claude API integration
- Builds prompts with retrieved context and conversation history
- Manages tool-based interactions with search capabilities

**DocumentProcessor** (`backend/document_processor.py`): Text chunking and parsing
- Splits documents into overlapping chunks (default: 800 chars, 100 overlap)
- Extracts course structure (title, sections, lessons)

### API Endpoints

- `POST /api/query`: Process user queries with RAG
  - Request: `{"query": string, "session_id": optional string}`
  - Response: `{"answer": string, "sources": array, "session_id": string}`

- `GET /api/courses`: Get course catalog statistics
  - Response: `{"total_courses": int, "course_titles": array}`

### Configuration (`backend/config.py`)

Key settings:
- `ANTHROPIC_MODEL`: claude-sonnet-4-20250514
- `EMBEDDING_MODEL`: all-MiniLM-L6-v2
- `CHUNK_SIZE`: 800 characters
- `CHUNK_OVERLAP`: 100 characters
- `MAX_RESULTS`: 5 search results
- `MAX_HISTORY`: 2 conversation turns

### Frontend
Static HTML/CSS/JS served from `/frontend/` directory
- Communicates with backend via `/api/` endpoints
- Maintains session for conversation continuity

## Project Structure

```
/backend/               # FastAPI application
  app.py               # Main API server and endpoints
  rag_system.py        # RAG orchestration logic
  vector_store.py      # ChromaDB operations
  ai_generator.py      # Claude API integration
  document_processor.py # Document parsing and chunking
  config.py            # Configuration settings
/frontend/             # Web interface
/docs/                 # Course material documents
```

## Dependencies

Python 3.13+ required. Main packages:
- FastAPI + Uvicorn (web framework)
- ChromaDB 1.0.15 (vector database)
- Anthropic 0.58.2 (Claude API)
- Sentence-Transformers 5.0.0 (embeddings)
- Always explain each step to help me lear how to code
- Use uv to run python files