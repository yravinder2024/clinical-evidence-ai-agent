
## System Architecture

The following diagram illustrates the end-to-end workflow, from PubMed data collection and evidence retrieval to RAG answer generation and validation.

```mermaid
flowchart TD
    A[PubMed Data Collection] --> B[Data Cleaning and Preprocessing]
    B --> C[Text Chunking]
    C --> D[Embedding Generation]
    D --> E[FAISS Vector Database]

    F[User Clinical Question] --> G[Query Processing]
    G --> H[Intent Classification]
    H --> I[Clinical Scope Filtering]
    I --> J[Evidence Retrieval]
    E --> J

    J --> K[Retrieval Strategies]
    K --> L[Cross-Encoder Reranking]
    L --> M[Relevant Evidence]
    M --> N[LLM-Based RAG Generation]
    N --> O[Citation Validation]
    O --> P[Guardrails and Output Validation]
    P --> Q[Evidence-Grounded Answer]

    R[PEFT / LoRA Fine-Tuning] -. Experimental .-> N
    S[Retrieval and RAG Evaluation] -. Evaluation .-> J
    S -. Evaluation .-> Q
```

For the detailed architecture, see [architecture.md](docs/architecture.md).
