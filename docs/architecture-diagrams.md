# Architecture diagrams

Two views of the app. Both are Mermaid, so they render on GitHub and stay editable as text.

## 1. High-level system architecture

```mermaid
flowchart LR
    user["User (browser)"]

    subgraph host["Docker Compose stack"]
        direction LR
        fe["Frontend<br/>React + Vite, served by nginx<br/>:5173"]
        api["API<br/>Express + TypeScript<br/>/api/*"]
        worker["Background worker<br/>parse, extract, index jobs"]
        sqlite[("SQLite<br/>one DB per user<br/>api/db/tenant")]
        uploads[("Uploads volume<br/>api/storage")]
        qdrant[("Qdrant<br/>vector store")]
    end

    subgraph hostsvc["Host machine"]
        ollama["Ollama<br/>chat/extraction model<br/>+ nomic-embed-text"]
        tess["Tesseract OCR<br/>scanned pages and images"]
    end

    user -->|"HTTPS :5173"| fe
    fe -->|"/api proxy"| api
    api --> sqlite
    api --> uploads
    api -->|"enqueue jobs"| worker
    worker --> sqlite
    worker --> uploads
    worker -->|"host.docker.internal:11434"| ollama
    worker -->|"OCR"| tess
    api -->|"search and RAG"| qdrant
    worker -->|"index chunks"| qdrant
    api -->|"chat, embeddings"| ollama
```

Notes:
- The API has no published port. The browser reaches it only through nginx at `/api`.
- Ollama runs on the host so it can use the GPU. Docker reaches it at `host.docker.internal`.
- Each user gets their own SQLite file. Search results are filtered by user.

## 2. Checking an output value back to its source

This is the review path. A value in the extraction table is traced to the quote and location in the uploaded file.

```mermaid
flowchart TD
    subgraph ingest["1. Upload and parse (worker)"]
        up["User uploads file"] --> parse["Parse to text per page<br/>PDF text, OCR for scans, office files"]
        parse --> spans["Store spans per page<br/>character offsets + normalized bbox"]
    end

    subgraph extract["2. Extract (worker)"]
        spans --> llm["Ollama fills the schema<br/>each value returns a quote and page"]
        llm --> resolve["resolveQuote()<br/>find quote in page text,<br/>map to span and bbox"]
        resolve --> store["Save value, quote, page,<br/>char start/end, boxes, confidence"]
        store --> ground["Grounding check (LLM)<br/>does the quote support the value?<br/>stored as support, never changes the value"]
    end

    subgraph review["3. Review (browser)"]
        page["ExtractedDocumentPage<br/>table of values<br/>GET /api/documents/:id/review"] --> cell["SourceQuoteCell<br/>shows quote, page,<br/>grounding status"]
        cell -->|"click quote"| viewer["DocumentViewerPanel<br/>loads original file<br/>GET /api/documents/:id/file"]
        viewer --> hl["HighlightOverlay<br/>PDF: boxes from the value,<br/>quote re-found in the rendered text layer<br/>Image: OCR word boxes"]
    end

    ground --> page
    up -. "original file kept<br/>in uploads volume" .-> viewer
```

Notes:
- The grounding verdict does not change the extracted value. A human makes the final decision at the review step.
- Offsets come from the parser's text, and PDF.js tokenizes differently, so the stored offsets do not carry over to the rendered page. The PDF viewer uses the stored boxes and searches for the quote again in the rendered text layer (`frontend/src/utils/quoteSearch.ts`).
- `resolveQuote()` is in `api/src/features/extraction/services/extraction.service.ts`.
- The grounding check is in `api/src/features/extraction/services/grounding.service.ts`.
