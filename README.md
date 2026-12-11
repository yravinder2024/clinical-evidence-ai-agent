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


## Retrieval Evaluation Results

The retrieval system was evaluated using five metrics: Precision, Pooled Recall, Mean Reciprocal Rank (MRR), Normalized Discounted Cumulative Gain (NDCG), and Hit Rate.

### Embedding Model Comparison

| Metric | MiniLM | PubMedBERT |
|---|---:|---:|
| Precision | **0.8650** | 0.5050 |
| Pooled Recall | **0.6820** | 0.3624 |
| MRR | **1.0000** | 0.7417 |
| NDCG | **0.8650** | 0.4149 |
| Hit Rate | **1.0000** | 0.9500 |

### Key Findings

- MiniLM achieved higher precision and pooled recall than PubMedBERT.
- MiniLM achieved an MRR of 1.00, indicating that the first relevant result appeared at rank 1 for every evaluated query.
- MiniLM achieved a 100% hit rate across the evaluation queries.
- MiniLM demonstrated stronger overall ranking quality based on NDCG.

These results show that MiniLM was the stronger retrieval model in this experiment.


## Cross-Encoder Reranking Evaluation

A Cross-Encoder reranking experiment was conducted to evaluate whether reranking retrieved passages could improve ranking quality.

### MiniLM vs. Cross-Encoder

| Metric | MiniLM | Cross-Encoder |
|---|---:|---:|
| Precision@10 | 0.8650 | 0.8650 |
| Pooled Recall@10 | 0.6820 | 0.6820 |
| MRR@10 | **1.0000** | 0.9750 |
| NDCG@10 | 0.9436 | **0.9545** |
| Hit Rate@10 | 1.0000 | 1.0000 |

### Key Findings

- Cross-Encoder improved NDCG@10 from 0.9436 to 0.9545.
- Precision, pooled recall, and hit rate remained unchanged.
- MRR@10 decreased slightly from 1.0000 to 0.9750.
- Reranking provided a modest improvement in overall ranking quality, but did not improve every metric.


## Retrieval Strategy Comparison

Three retrieval strategies were evaluated to investigate how query expansion and hybrid retrieval affect clinical evidence discovery.

### Strategy Performance

| Metric | Original | Hybrid | Topic-Expanded |
|---|---:|---:|---:|
| Precision@10 | 0.8650 | 0.9150 | **0.9250** |
| Recall@10 | 0.5778 | 0.6177 | **0.6248** |
| MRR@10 | **1.0000** | 0.9750 | 0.9750 |
| NDCG@10 | 0.7651 | 0.8318 | **0.8451** |
| Hit Rate@10 | 1.0000 | 1.0000 | 1.0000 |

### Key Findings

- Topic-Expanded retrieval achieved the highest Precision@10, Recall@10, and NDCG@10.
- Hybrid retrieval improved precision, recall, and NDCG compared with the Original strategy.
- Original retrieval achieved the highest MRR@10 of 1.00.
- All three strategies achieved a 100% hit rate.

Topic expansion provided the strongest overall balance of retrieval quality across the evaluated metrics.


## Manual Relevance Evaluation

In addition to automated retrieval metrics, manual relevance evaluation was conducted to assess the quality of retrieved clinical evidence.

### Evaluation Process

- Evaluated retrieved passages against clinical questions.
- Recorded article metadata, PubMed IDs, and retrieved text chunks.
- Compared retrieval results from MiniLM and PubMedBERT.
- Assigned manual relevance grades on a 0–3 scale.
- Recorded retrieval ranks and similarity scores for further analysis.

### Evaluation Purpose

Manual relevance judgments provide an additional way to assess whether retrieved passages address the clinical question, beyond relying exclusively on embedding similarity scores.

The graded evaluation data is available in the `results/manual-evaluation/` directory.


### Pooled Relevance Judgments

A pooled relevance dataset was created to support the comparison of the Original, Hybrid, and Topic-Expanded retrieval strategies.

The dataset contains:
- Clinical questions and associated topics.
- Retrieved PubMed articles and text passages.
- PubMed identifiers and article titles.
- Human-assigned relevance grades on a 0–3 scale.

These judgments provide a common relevance reference for evaluating the quality of retrieved clinical evidence across different retrieval strategies.

The dataset is available at `results/manual-evaluation/three_strategy_pooled_relevance_grades.csv`.


### Supplementary Relevance Judgments

Additional relevance judgments were recorded to address missing relevance grades in the evaluation dataset.

This supplementary dataset includes:
- Clinical questions and topics.
- PubMed article identifiers and titles.
- Retrieved evidence passages.
- Human-assigned relevance grades on a 0–3 scale.

These additional judgments support more complete relevance-based evaluation of the retrieval experiments.

Dataset: `results/manual-evaluation/three_strategy_missing_relevance_grades_graded.csv`


## RAG Answer Quality Evaluation

The generated answers were manually evaluated across five dimensions using a 1–5 scoring scale.

### Evaluation Results

| Evaluation Dimension | Average Score |
|---|---:|
| Relevance | **4.75 / 5** |
| Completeness | 3.75 / 5 |
| Faithfulness | 3.70 / 5 |
| Citation Support | 3.85 / 5 |
| Clarity | 3.85 / 5 |

### Key Findings

- Relevance achieved the highest average score of 4.75/5.
- Completeness scored 3.75/5, indicating room for improvement in answer coverage.
- Faithfulness scored 3.70/5, highlighting the importance of stronger evidence grounding.
- Citation support scored 3.85/5.
- Clarity achieved an average score of 3.85/5.

These results help identify areas for improving the quality, reliability, and evidence grounding of generated clinical answers.


## Citation Validation

Citation validation was performed across 20 clinical questions to assess whether generated answer citations correctly matched the supplied evidence references.

### Validation Results

| Validation Metric | Result |
|---|---:|
| Questions Evaluated | 20 |
| Citation-Consistent Questions | 19 |
| Citation Consistency Rate | **95%** |
| Questions with Citation Issues | 1 |
| Questions with No Citation Issues | 19 |

### Key Findings

- 19 out of 20 questions passed citation consistency validation.
- No citation issues were detected in 19 questions.
- Q12 contained one citation outside the supplied evidence and one missing reference.
- The validation process checks citation consistency, missing references, unused references, and citations outside the evidence set.

These results demonstrate the implementation of citation validation while also identifying cases requiring further improvement.


## Guardrails and Output Validation

The project implements output validation checks to improve the reliability, consistency, and traceability of generated clinical answers.

### Validation Results

| Validation Check | Pass Rate |
|---|---:|
| Non-Empty Responses | **100%** |
| Output Structure | **100%** |
| Citation Consistency | 95% |
| Evidence Traceability | 95% |
| Overall Pass Rate | **95%** |

### Key Findings

- All generated responses passed non-empty response validation.
- All generated responses passed output structure validation.
- Citation consistency and evidence traceability each achieved a 95% pass rate.
- The overall validation pass rate was 95%.

These checks help identify responses with missing content, structural issues, citation inconsistencies, or insufficient evidence traceability.


### Targeted Citation Repair Evaluation

A targeted reference repair workflow was evaluated to check whether citations in generated clinical answers corresponded to retrieved evidence.

| Validation Metric | Result |
|---|---:|
| Questions Evaluated | 20 |
| Citation Consistency | 95% |
| Evidence Traceability | 95% |
| Questions Passing Both Checks | 19 / 20 |
| Questions with Remaining Issues | 1 |

### Key Findings

- 19 out of 20 questions passed both citation consistency and evidence traceability checks.
- Q12 retained an unretrieved PMID reference (`279571`).
- The validation process checks whether cited PubMed identifiers are supported by retrieved evidence.
- The remaining failure identifies an area for further improvement in reference validation and repair.

Evaluation data: `results/guardrails/targeted-repair/targeted_repair_citation_validation.csv`.


### Targeted Reference Repair and Answer Generation

The targeted repair workflow produces structured clinical answers using retrieved PubMed evidence.

Each generated answer includes:

- **Summary:** A concise response to the clinical question.
- **Evidence and findings:** Key findings supported by PubMed citations.
- **Limitations and uncertainties:** Discussion of evidence gaps and limitations.
- **References:** A list of cited PubMed articles.

The generated answers are stored alongside their clinical topics and retrieved PubMed identifiers.

This workflow combines evidence-grounded answer generation with citation validation and reference traceability.

Dataset: `results/guardrails/targeted-repair/rag_answers_targeted_reference_repair.csv`.
