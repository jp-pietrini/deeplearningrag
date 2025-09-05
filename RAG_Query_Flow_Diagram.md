# RAG Chatbot Query Flow Diagram

## User Query Processing Flow

```mermaid
graph TD
    %% Frontend Layer
    U[User] -->|Types query| FE[Frontend<br/>index.html]
    FE --> JS[script.js]
    JS -->|POST /api/query| API[FastAPI Server<br/>app.py:8000]
    
    %% API Layer
    API -->|Extract query & session_id| QR[QueryRequest<br/>Model]
    QR --> RS[RAGSystem<br/>rag_system.py]
    
    %% RAG Processing
    RS --> SM[SessionManager<br/>session_manager.py]
    SM -->|Store query| SH[Session History]
    
    RS --> VE[Vector Search]
    VE --> VS[VectorStore<br/>vector_store.py]
    VS -->|Semantic search| CB[(ChromaDB<br/>Vector Database)]
    CB -->|Return similar chunks| VS
    VS -->|Relevant contexts| RS
    
    %% AI Generation
    RS --> AG[AIGenerator<br/>ai_generator.py]
    AG -->|Build prompt with context| CL[Claude API<br/>Anthropic]
    CL -->|Generated answer| AG
    AG --> RS
    
    %% Response Flow
    RS -->|Answer + Sources| QRP[QueryResponse<br/>Model]
    QRP --> API
    API -->|JSON Response| JS
    JS -->|Display in chat| FE
    FE -->|Shows result| U

    %% Styling
    classDef frontend fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef backend fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef storage fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef external fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    
    class U,FE,JS frontend
    class API,QR,RS,SM,VE,VS,AG,QRP backend
    class CB,SH storage
    class CL external
```

## Detailed Step-by-Step Flow

### 1. **User Interface Layer** (Frontend)
   - User enters query in chat interface (`index.html`)
   - JavaScript (`script.js:45`) captures the input
   - Sends POST request to `/api/query` endpoint

### 2. **API Gateway** (`backend/app.py`)
   - FastAPI server receives request at port 8000
   - Validates request using `QueryRequest` Pydantic model
   - Extracts query text and optional session_id

### 3. **RAG System Orchestration** (`backend/rag_system.py`)
   - Main coordinator for the entire query process
   - Manages session history via `SessionManager`
   - Orchestrates search and generation pipeline

### 4. **Vector Search Phase**
   - **DocumentProcessor** chunks documents into searchable segments
   - **VectorStore** (`vector_store.py`) performs semantic search:
     - Converts query to embeddings using Sentence Transformers
     - Searches ChromaDB for similar document chunks
     - Returns top K most relevant contexts

### 5. **Context Retrieval**
   - ChromaDB returns relevant course material chunks
   - Each chunk includes:
     - Text content
     - Metadata (course, lesson, chunk_id)
     - Similarity score

### 6. **AI Generation** (`backend/ai_generator.py`)
   - Builds prompt combining:
     - User query
     - Retrieved context chunks
     - Session history (if exists)
   - Sends to Claude API (Anthropic)
   - Receives AI-generated response

### 7. **Response Processing**
   - RAG System packages:
     - Generated answer
     - Source references
     - Session ID
   - Returns `QueryResponse` model

### 8. **Client Display**
   - JavaScript receives JSON response
   - Updates chat interface with:
     - AI answer
     - Source citations
   - Maintains session for follow-up questions

## Key Components

| Component | Purpose | Location |
|-----------|---------|----------|
| **Frontend** | User interface | `/frontend/` |
| **FastAPI** | REST API server | `backend/app.py` |
| **RAGSystem** | Query orchestration | `backend/rag_system.py` |
| **VectorStore** | Semantic search | `backend/vector_store.py` |
| **ChromaDB** | Vector database | Embedded database |
| **AIGenerator** | LLM integration | `backend/ai_generator.py` |
| **SessionManager** | Conversation history | `backend/session_manager.py` |

## Data Flow Summary

1. **Input**: User query string
2. **Processing**: Query → Embeddings → Vector Search → Context Retrieval
3. **Generation**: Context + Query → LLM → Answer
4. **Output**: Formatted response with sources