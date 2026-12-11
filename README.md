# Clinical Evidence AI Agent

An AI-powered clinical evidence retrieval and question-answering system designed to retrieve, evaluate, and generate answers grounded in biomedical research from PubMed.

## Project Overview

The Clinical Evidence AI Agent explores how modern AI and large language model techniques can improve access to clinical research evidence.

The system uses a large PubMed article collection, semantic retrieval, Retrieval-Augmented Generation (RAG), advanced reranking techniques, and evaluation methods to improve the relevance and reliability of retrieved clinical evidence.

## Key Features

- **PubMed Data Collection:** Collects and preprocesses biomedical research articles.
- **Semantic Search:** Generates dense vector embeddings for clinical research passages.
- **Information Retrieval Evaluation:** Compares retrieval models using standard ranking metrics.
- **Retrieval-Augmented Generation:** Uses retrieved research evidence to support generated answers.
- **Advanced RAG:** Explores query classification, scope filtering, and reranking.
- **PEFT/LoRA:** Investigates parameter-efficient fine-tuning techniques.
- **Guardrails and Evaluation:** Focuses on answer reliability, evidence grounding, and system validation.

## Technology Stack

- Python
- Google Colab
- Hugging Face Transformers
- Sentence Transformers
- FAISS
- LangChain / LlamaIndex
- PEFT / LoRA
- Guardrails AI
- PubMed / NCBI

## Repository Structure

```text
clinical-evidence-ai-agent/
├── notebooks/
│   ├── 01_Data_Collection_and_Preprocessing.ipynb
│   ├── 02_Embedding_and_Retrieval_Evaluation.ipynb
│   ├── 03_RAG_Pipeline.ipynb
│   ├── 04_Advanced_RAG_and_Reranking.ipynb
│   ├── 05_PEFT_LoRA_Finetuning.ipynb
│   └── 06_Guardrails_and_Agent_Evaluation.ipynb
├── results/
├── docs/
├── README.md
└── .gitignore
```

## Evaluation

The project evaluates retrieval and answer-generation performance using metrics such as:

- Precision@K
- Recall@K
- Mean Reciprocal Rank (MRR)
- Normalized Discounted Cumulative Gain (nDCG)
- Hit Rate
- Answer relevance
- Faithfulness
- Citation accuracy

Detailed evaluation outputs will be added to the `results/` directory.

## Project Status

This project is under active development. The notebooks document the implementation and experimentation process, including retrieval evaluation, advanced RAG techniques, fine-tuning experiments, and guardrails.

## Disclaimer

This project is for educational and research purposes only. It is not intended to provide medical advice, diagnosis, or treatment recommendations.

## Author

Developed as an applied AI/ML project exploring biomedical information retrieval and evidence-grounded language models.
