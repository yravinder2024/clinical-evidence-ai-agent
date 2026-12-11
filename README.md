# Clinical Evidence AI Agent

An AI-powered clinical evidence retrieval and question-answering system designed to retrieve, evaluate, and generate answers grounded in biomedical research from PubMed.

## Project Overview

The Clinical Evidence AI Agent explores how modern AI and large language model techniques can improve access to clinical research evidence.

The system uses a large PubMed article collection, semantic retrieval, Retrieval-Augmented Generation (RAG), advanced reranking techniques, and evaluation methods to improve the relevance and reliability of retrieved clinical evidence.

## Key Features

- **PubMed Data Collection:** Collects and preprocesses biomedical research articles from PubMed.
- **Semantic Retrieval:** Generates dense embeddings for biomedical text passages and indexes them using FAISS.
- **Embedding Model Comparison:** Evaluates MiniLM and PubMedBERT for clinical evidence retrieval.
- **Retrieval Strategies:** Experiments with original, hybrid, and topic-expanded retrieval.
- **Cross-Encoder Reranking:** Evaluates reranking to improve the ordering of retrieved evidence.
- **Retrieval-Augmented Generation:** Generates answers using retrieved biomedical evidence.
- **Advanced RAG:** Explores query intent classification and clinical scope filtering.
- **Answer Evaluation:** Evaluates relevance, completeness, faithfulness, citation support, and clarity.
- **Citation Validation:** Checks citation consistency and evidence traceability.
- **Guardrails:** Implements structural and evidence-related output validation.
- **PEFT/LoRA Experiments:** Investigates parameter-efficient fine-tuning techniques.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Development Environment | Google Colab |
| Data Processing | NumPy, Pandas |
| Biomedical Data | PubMed / NCBI |
| Embeddings | Sentence Transformers, Hugging Face |
| Vector Search | FAISS |
| Language Models | Hugging Face Transformers |
| RAG Frameworks | LangChain, LlamaIndex |
| Fine-Tuning | PEFT, LoRA |
| Validation | Guardrails AI |
| Evaluation | Precision, Recall, MRR, NDCG, Hit Rate, Manual Evaluation |

## Dataset

The main project corpus contains:

| Dataset Component | Count |
|---|---:|
| PubMed Articles | 24,814 |
| Processed Text Chunks | 56,937 |

The collected articles are cleaned and divided into smaller text passages to support embedding generation and evidence retrieval.

The project uses PubMed biomedical literature as its primary evidence source.

The full dataset, processed chunks, vector indexes, and model artifacts are not included in this public repository because of their size. The notebooks document the data collection and processing workflow.

## Repository Structure

```text
clinical-evidence-ai-agent/
│
├── notebooks/
│   ├── 01_Data_Collection_and_Preprocessing.ipynb
│   ├── 02_Embedding_and_Retrieval_Evaluation.ipynb
│   ├── 03_RAG_Pipeline.ipynb
│   ├── 04_Advanced_RAG_and_Reranking.ipynb
│   ├── 05_PEFT_LoRA_Finetuning.ipynb
│   └── 06_Guardrails_and_Agent_Evaluation.ipynb
│
├── results/
│   ├── retrieval/
│   ├── reranking/
│   ├── retrieval-strategies/
│   ├── manual-evaluation/
│   ├── rag-evaluation/
│   └── guardrails/
│
├── docs/
│   └── architecture.md
│
├── .gitignore
├── requirements.txt
└── README.md
```

The `notebooks/` directory contains the implementation and experiments. The `results/` directory contains evaluation outputs, while `docs/` contains supporting project documentation.

## Evaluation

The project includes quantitative and manual evaluation of retrieval, reranking, RAG answer quality, citation consistency, and output validation.

Evaluation metrics include:

- Precision@K and Recall@K
- Mean Reciprocal Rank (MRR)
- Normalized Discounted Cumulative Gain (NDCG)
- Hit Rate
- Manual relevance judgments
- Answer relevance, completeness, and faithfulness
- Citation consistency and evidence traceability

Evaluation results, comparison tables, and supporting datasets are available in the `results/` directory.

See the evaluation sections below for detailed experimental results.

## Project Status

The project has implemented and documented the following components:

- PubMed data collection and preprocessing.
- Biomedical text chunking and embedding generation.
- FAISS-based evidence retrieval.
- Embedding model comparison.
- Retrieval strategy experiments.
- Cross-Encoder reranking evaluation.
- RAG answer generation and manual quality evaluation.
- Citation validation and evidence traceability checks.
- Guardrails and output validation experiments.

PEFT/LoRA experiments are documented separately as part of the project's fine-tuning exploration.

The interactive RAG workflow is still under development and is not included among the published notebooks.

This repository is an evolving applied AI/ML project, with further work focused on retrieval quality, answer faithfulness, citation reliability, and reproducibility.

## Reproducibility and Setup

The project notebooks were developed using Google Colab.

To explore the project:

1. Clone or download this repository.
2. Open the notebooks in the `notebooks/` directory.
3. Open the notebooks using Google Colab.
4. Install the required dependencies.
5. Follow the notebook execution order, beginning with data collection and preprocessing.

The notebooks are organized in the following sequence:

1. Data Collection and Preprocessing
2. Embedding and Retrieval Evaluation
3. RAG Pipeline
4. Advanced RAG and Reranking
5. PEFT/LoRA Fine-Tuning
6. Guardrails and Agent Evaluation

**Note:** The complete dataset, FAISS indexes, and model checkpoints are not distributed in this repository. Some notebooks require downloading data, configuring access to external services, or running computationally intensive experiments. Results may vary depending on the runtime environment and dependency versions.

## Disclaimer

This project is intended for educational and research purposes only.

It is not a medical device and has not been clinically validated. Generated outputs may contain incomplete, inaccurate, or unsupported information.

The system must not be used as a substitute for professional medical advice, diagnosis, or treatment. Clinical decisions should always be made by qualified healthcare professionals using appropriate evidence and patient-specific assessment.

## Author

Developed as an applied AI/ML project exploring biomedical information retrieval, Retrieval-Augmented Generation, and evidence-grounded language models.

The project demonstrates practical experimentation with information retrieval, NLP, LLM workflows, model evaluation, and output validation.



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

## Experimental Scope and Interpretation

The project evaluates multiple components of the evidence retrieval and answer-generation pipeline through separate experiments.

These experiments include:

- Embedding model comparison between MiniLM and PubMedBERT.
- Cross-Encoder reranking of retrieved passages.
- Comparison of Original, Hybrid, and Topic-Expanded retrieval strategies.
- Manual relevance assessment of retrieved biomedical evidence.
- Manual evaluation of generated RAG answers.
- Citation consistency and evidence traceability validation.

Metrics should be interpreted within their respective experiments because the evaluation configurations and ranking approaches differ.

The results represent experimental observations on the project's evaluation questions and corpus. They should not be interpreted as clinical validation or evidence of suitability for real-world medical decision-making.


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
