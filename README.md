# ARc_4.1
RAG Application 
---------------------------------------------------------------------------------------------------------------------------------------------------

# Arc 4.1 – AI Chat Assistant

Arc 4.1 is a **production-ready AI chat application** with **Retrieval-Augmented Generation (RAG)** support. It is built for real-time conversations, document-aware responses, and a clean, developer-friendly workflow.

---

## Project Structure
```bash
arc-4.1/
├── backend/ # FastAPI backend (Python)
└── frontend/ # React + TypeScript frontend
```

The backend handles model interaction, streaming responses, and RAG logic.  
The frontend provides a responsive and intuitive chat interface.


graph TD
    %% Client Layer
    subgraph Client ["Client Layer (Frontend)"]
        UI["React 18 + TypeScript Component UI"]
        TW["Tailwind CSS + CSS Variables (Dark/Light Theme)"]
        State["React State / Session Management"]
        SSE_Client["Fetch / EventSource (SSE Stream Handler)"]
    end

    %% API Gateway Layer
    subgraph Gateway ["API / Control Layer (Backend)"]
        FastAPI["FastAPI Engine (ASGI Server)"]
        CORS["CORS Middleware (Port 3000 / 5173)"]
        Router["API Route Handlers (/chat/stream)"]
    end

    %% RAG & Vector Engine Layer
    subgraph RAG_Engine ["RAG Engine (Vector & Embeddings)"]
        DocIngest["Document Parser & Text Chunker"]
        EmbedModel["Embedding Model: all-MiniLM-L6-v2 (384-dim)"]
        ChromaDB[("ChromaDB Vector Store (./chroma_db)")]
    end

    %% External Intelligence Services
    subgraph External_Services ["External Intelligence APIs"]
        Tavily["Tavily Web Search API (Live Internet Context)"]
        OpenRouter["OpenRouter LLM API (gemma-3-1b / kimi-k2)"]
    end

    %% Data & Control Flow Connections
    UI --> State
    UI --> TW
    State --> SSE_Client
    SSE_Client -- "POST /chat/stream" --> CORS
    CORS --> FastAPI
    FastAPI --> Router

    Router -- "1. Query Document Context" --> EmbedModel
    EmbedModel -- "2. Vector Query" --> ChromaDB
    ChromaDB -- "3. Retrieved Chunks" --> Router

    Router -- "4. Query Web (Optional)" --> Tavily
    Tavily -- "5. Real-Time Web Results" --> Router

    Router -- "6. Augmented System Prompt" --> OpenRouter
    OpenRouter -- "7. Streaming Token Chunks" --> Router
    Router -- "8. Server-Sent Events (SSE)" --> SSE_Client
    SSE_Client -- "9. Update UI Real-Time" --> UI

    %% Styling / Color Schemes
    style Client fill:#1e1e2e,stroke:#89b4fa,stroke-width:2px,color:#cdd6f4
    style Gateway fill:#181825,stroke:#a6e3a1,stroke-width:2px,color:#cdd6f4
    style RAG_Engine fill:#181825,stroke:#f9e2af,stroke-width:2px,color:#cdd6f4
    style External_Services fill:#181825,stroke:#f38ba8,stroke-width:2px,color:#cdd6f4
