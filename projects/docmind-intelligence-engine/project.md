## System Architecture

DocMind isolates every tenant's relational schema and filters Qdrant vectors per tenant namespace.

| Layer | Technology | Role |
|---|---|---|
| Backend | Java 25 + Spring Boot 4 | Reactive SSE streaming & APIs |
| Vector Store | Qdrant | Semantic chunk retrieval |