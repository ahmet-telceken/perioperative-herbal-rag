# Perioperative Herbal Medicine Management via LLM-Based Semantic Reranked RAG

This repository contains the code and question sets for the study **"Perioperative Herbal Medicine Management via LLM-Based Semantic Reranked Retrieval-Augmented Generation"**.

Anesthesiologists need to know whether a patient's herbal product interacts with anesthetics or other drugs and when it should be stopped before surgery. The system answers these questions from two clinical guidelines and DrugBank content. Every sentence it writes cites the passage it was taken from.

> **Research prototype.** The system is intended for clinician-supervised information support. It has not been validated for clinical decision-making.

## How the pipeline works

![Classic RAG (a) and the proposed RAG pipeline (b): query, substance extraction, retrieval, LLM-based reranking and response generation](docs/pipeline_overview.png)

*Overview of (a) classic RAG and (b) the proposed RAG pipeline. A vector version of the figure is available in [`docs/pipeline_overview.pdf`](docs/pipeline_overview.pdf).*

The pipeline has four stages:

1. **Substance extraction.** Mistral-7B-Instruct-v0.2 lists the substances named in the clinical question, for example `["bromelain"]`.
2. **Retrieval.** The full question is embedded with `text-embedding-3-small`. The five most similar passages are retrieved from a FAISS index (`IndexFlatL2`). Chunk size is 1,000 characters and overlap is 50 characters.
3. **LLM-based semantic reranker (filter).** `gpt-6-luna` checks each of the five passages separately. A passage is kept only if it explicitly mentions or discusses the extracted substance. Kept passages stay in their original retrieval order.
4. **Answer generation.** The answer-generation model receives only the kept passages and must cite them sentence by sentence, for example `(Chunk 2)`.

Two baselines are compared with the proposed pipeline:

| Configuration | Context given to the answer-generation model |
|---|---|
| **Proposed RAG** | Only the passages kept by the filter |
| **Classic RAG** | All five retrieved passages, without filtering |
| **LLM-only** | No context; the model answers from the question alone |

All configurations use the same retriever, retrieval settings and answer-generation models. Both RAG configurations also use the same prompt.

## Repository structure

```
perioperative-herbal-rag/
├── 01_knowledge_base/                 # chunk the guideline tables and build the FAISS indexes
├── 02_retrieval_and_filtering/
│   ├── 1_retrieval_and_substance_extraction.ipynb   # top-5 retrieval + substance extraction
│   ├── 2_llm_reranker_filter.ipynb                  # gpt-6-luna passage filter
│   └── development/                   # embedding / reranker selection on the development set
├── 03_answer_generation/
│   ├── gpt-5-mini/                    # 1_proposed_rag, 2_classic_rag, 3_llm_only
│   ├── mistral-7b/
│   └── gemma-3-4b/
├── 04_evaluation/
│   └── llm_judge.ipynb                # LLM-as-a-judge scoring (correctness, completeness, relevance)
├── data/
│   ├── questions/
│   │   ├── development_set.xlsx       # 50 expert-written question–answer pairs
│   │   └── test_set.xlsx              # 100 expert-reviewed question–answer pairs
│   └── knowledge_base/                # source CSVs (not distributed, see README inside)
├── .env.example
└── requirements.txt
```

The notebooks create these generated folders, which are not tracked by Git:

- `vector_store/`: FAISS indexes.
- `outputs/retrieval`, `outputs/reranking`, `outputs/development`, `outputs/judge`.
- `03_answer_generation/<model>/outputs/<configuration>/`: generated answers.

## Data

### Question sets

| File | Size | Description |
|---|---|---|
| `data/questions/development_set.xlsx` | 50 | Written by an anesthesiology specialist. Used to select chunking, the embedding model and the reranker, and to refine the prompts. |
| `data/questions/test_set.xlsx` | 100 | Generated with Claude Opus 5.5 from the two guidelines, then reviewed and revised by independent anesthesiologists. Used only after all settings were fixed. |

Each file has a `Question` column and a reference answer column (`Real Answer`).

### Knowledge base

The knowledge base covers 79 herbal substances. It combines two clinical guidelines (Elvir-Lazo et al., 2024) with DrugBank 5.0 content. DrugBank was accessed under an academic licence, so the source files and the FAISS index are **not distributed**. See [`data/knowledge_base/README.md`](data/knowledge_base/README.md).

## Setup

1. Install Python 3.11 and the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and fill in the values:

   ```bash
   cp .env.example .env
   ```

   | Variable | Used for |
   |---|---|
   | `AZURE_ENDPOINT` | Azure AI Foundry / Azure OpenAI endpoint |
   | `Azure_key` | Embedding, reranker, GPT-5-mini and the judge |
   | `HF_TOKEN` | Gated Hugging Face models (Mistral-7B, Gemma-3-4B) |

   The Azure deployments must be named `text-embedding-3-small`, `gpt-6-luna` and `gpt-5-mini`. If yours have different names, change them in the notebooks.

3. A CUDA GPU is needed for the local models:
   - Mistral-7B and Gemma-3-4B are loaded in bf16 when used as answer-generation models.
   - Mistral-7B is loaded in 4-bit NF4 when used for substance extraction.

Every notebook finds the repository root by looking for `.env.example` and runs from there. You can open the notebooks from any subfolder.

## Running the experiments

Run the notebooks in this order:

| Step | Notebook | Output |
|---|---|---|
| 1 | `01_knowledge_base/build_faiss_index_text-embedding-3-small.ipynb` | `vector_store/faiss_text-embedding-3-small` |
| 2 | `02_retrieval_and_filtering/1_retrieval_and_substance_extraction.ipynb` | `outputs/retrieval/*.jsonl` (top-5 passages and extracted substances) |
| 3 | `02_retrieval_and_filtering/2_llm_reranker_filter.ipynb` | `outputs/reranking/embedding_text-embedding-3-small-reranker_gpt-6-luna_top5_test_set.xlsx` |
| 4 | `03_answer_generation/<model>/1_proposed_rag.ipynb` | answers using the filtered passages |
| 5 | `03_answer_generation/<model>/2_classic_rag.ipynb` | answers using all five passages |
| 6 | `03_answer_generation/<model>/3_llm_only.ipynb` | answers without context; run after step 4, because it also writes a side-by-side comparison |
| 7 | `04_evaluation/llm_judge.ipynb` | `outputs/judge/v2/<configuration>/judged_*.xlsx` |

Steps 4–6 are run for `gpt-5-mini`, `mistral-7b` and `gemma-3-4b`. Retrieval and filtering results are computed once and reused by every answer-generation model.

The development-set experiments are in `02_retrieval_and_filtering/development/`. They cover chunking, the embedding comparison (`all-MiniLM-L6-v2` vs. `text-embedding-3-small`) and the reranker comparison. The MiniLM index is built with `01_knowledge_base/build_faiss_index_all-MiniLM-L6-v2.ipynb`.

## Model settings

| Role | Model | Access | Settings |
|---|---|---|---|
| Embedding | text-embedding-3-small | Azure AI Foundry | 1,536 dimensions; FAISS `IndexFlatL2`; top-5 |
| Substance extraction | Mistral-7B-Instruct-v0.2 (HF rev. `63a8b08`) | local, Transformers 4.56.1 | 4-bit NF4; greedy; repetition penalty 1.1; ≤128 new tokens |
| Reranker (filter) | gpt-6-luna | Azure OpenAI API (2024-12-01-preview) | one call per passage; ≤1,500 completion tokens |
| Answer generation | GPT-5-mini (`gpt-5-mini-2025-08-07`) | Azure OpenAI API (2024-12-01-preview) | reasoning effort `medium`; 1,500 completion tokens, reasoning included |
| Answer generation | Mistral-7B-Instruct-v0.2 (HF rev. `63a8b08`) | local, Transformers 4.56.1 | bf16; greedy; no repetition penalty; 1,500 new tokens |
| Answer generation | Gemma-3-4B-it (HF rev. `093f9f3`) | local, Transformers 4.56.1 | bf16; greedy; no repetition penalty; 1,500 new tokens |
| LLM judge | gpt-6-luna | Azure OpenAI API (2024-12-01-preview) | one judgement per answer; ≤1,500 completion tokens |

No model was trained or fine-tuned.

All answer-generation models share the same 1,500-token completion budget. For GPT-5-mini this budget includes hidden reasoning tokens. If the budget runs out before a final answer is produced, the notebook retries once. If it still gets no answer, it stores a fixed "unable to generate a response" message. These answers are scored as missing.

## Prompts

The prompts are defined in the notebooks and are reproduced in the manuscript appendix:

| Prompt | Where |
|---|---|
| Substance extraction | `extract_target_substances` in `02_retrieval_and_filtering/1_retrieval_and_substance_extraction.ipynb` |
| Reranker / filter | `rerank_with_substance_filter_gpt04` in `02_retrieval_and_filtering/2_llm_reranker_filter.ipynb` |
| RAG answer generation (proposed and classic) | `rag_prompts` in `03_answer_generation/*/1_proposed_rag.ipynb` and `2_classic_rag.ipynb` |
| LLM-only answer generation | `no_rag_prompts` in `03_answer_generation/*/3_llm_only.ipynb` |
| LLM judge | `JUDGE_PROMPT_V2` in `04_evaluation/llm_judge.ipynb` (`PROMPT_VERSION = "v2"`) |

## Evaluation

The LLM judge scores each answer on three criteria from 1 to 5. Scores are reported on a 0–100 scale using (s − 1) / 4 × 100.

- **Correctness:** the information is scientifically and factually accurate. The reference answer is used as the basis.
- **Completeness:** all parts of the question are answered.
- **Relevance:** the answer is relevant to the question.

The judge sees only the question, the reference answer and the answer being scored. It is not told which model or configuration produced the answer.

Four anesthesiologists also rated all 900 answers (100 questions × 3 configurations × 3 models) with the same rubric. The study reports their agreement with each other and with the judge. The individual human ratings are not part of this repository.

## Citation

If you use this code or the question sets, please cite the article (reference will be added after publication).
