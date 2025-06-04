## :beers: Examples and Tutorials

To easily understand and get your hands dirty with BEIR, we invite you to try our tutorials out :rocket: :rocket:

### :beers: Google Colab

|                          Name                |     Link     |
| -------------------------------------------  |  ----------  |
| How to evaluate pre-trained models on BEIR datasets | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1HfutiEhHMJLXiWGT8pcipxT5L2TpYEdt?usp=sharing) |

### :beers: Lexical Retrieval (Evaluation)

> I highly recommend looking into [Pyserini](https://github.com/castorini/pyserini?tab=readme-ov-file) for reproducible & reliable BM25 implementations.

|                          Name                |     Link     |  Upto Date |
| -------------------------------------------  |  ----------  | :--------: |
| **Pyserini 2CR for BEIR** :new: | [Homepage](https://castorini.github.io/pyserini/2cr/beir.html) | ✅ |
| BM25 Retrieval with Elasticsearch (Old) | [evaluate_bm25.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/lexical/evaluate_bm25.py) | :x: |
| Anserini-BM25 (Pyserini) Retrieval with Docker (Old)  | [evaluate_anserini_bm25.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/lexical/evaluate_anserini_bm25.py) | :x: |
| Multilingual BM25 Retrieval with Elasticsearch (Old) | [evaluate_multilingual_bm25.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/lexical/evaluate_multilingual_bm25.py) | :x: |

### :beers: Dense Retrieval (APIs, e.g. Cohere)

|                          Name                |     Link     | Upto Date |
| -------------------------------------------  |  ----------  | :-------: |
| **Exact-search retrieval using Cohere Embed v4.0** :new: | [evaluate_cohere.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/apis/evaluate_cohere.py) | ✅ |
| **Exact-search retrieval using VoyageAI** :new: | [evaluate_voyage.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/apis/evaluate_voyage.py) | ✅ |


### :beers: Dense Retrieval (Evaluation)

|                          Name                |     Link     | Upto Date |
| -------------------------------------------  |  ----------  | :-------: |
| **Exact-search retrieval using any LoRA LLM retriever & VLLM** :new: | [evaluate_lora_vllm.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_lora_vllm.py) | ✅ |
| **Exact-search retrieval by saving embeddings and searching** :new: | [evaluate_huggingface_pkl_embs.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_huggingface_pkl_embs.py) | ✅ |
| **Exact-search retrieval using HuggingFace** :new: | [evaluate_huggingface.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_huggingface.py) | ✅ |
| **Exact-search retrieval using LLM2Vec** :new: | [evaluate_llm2vec.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_llm2vec.py) | ✅ |
| **Exact-search retrieval using NV-Embed (v2)** :new: | [evaluate_nvembed.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_nvembed.py) | ✅ |
| **Exact-search retrieval using any Sentence-BERT model** :new: | [evaluate_sbert.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_sbert.py) | ✅ |
| Exact-search retrieval using (dense) ANCE (Old) | [evaluate_ance.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_ance.py) | :x: |
| Exact-search retrieval using (dense) DPR (Old) | [evaluate_dpr.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_dpr.py) | :x: |
| ANN and Exact-search using Faiss (Old) | [evaluate_faiss_dense.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_faiss_dense.py) | :x: |
| Retrieval using Binary Passage Retriver (BPR) (Old) | [evaluate_bpr.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_bpr.py) | :x: |
| Dimension Reduction using PCA (Old) | [evaluate_dim_reduction.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/dense/evaluate_dim_reduction.py) | :x: |

### :beers: Sparse Retrieval (Evaluation)

|                          Name                |     Link     | Upto Date |
| -------------------------------------------  |  ----------  | :-------: |
| Hybrid sparse retrieval using SPARTA (Old) | [evaluate_sparta.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/sparse/evaluate_sparta.py) | :x: |
| Sparse retrieval using docT5query and Pyserini (Old) | [evaluate_anserini_docT5query.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/sparse/evaluate_anserini_docT5query.py) | :x: |
| Sparse retrieval using docT5query (MultiGPU) and Pyserini (Old) | [evaluate_anserini_docT5query_parallel.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/sparse/evaluate_anserini_docT5query_parallel.py) | :x: |
| Sparse retrieval using DeepCT and Pyserini (outdated) | [evaluate_deepct.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/sparse/evaluate_deepct.py) | :x: |

### :beers: Reranking (Evaluation) --- Outdated
> I highly recommend for reranking models, please look into [Tevatron](https://github.com/texttron/tevatron/tree/main) or [Sentence-Transformers](https://github.com/UKPLab/sentence-transformers).

|                          Name                |     Link     | Upto Date |
| -------------------------------------------  |  ----------  | :-------: |
| Reranking top-100 BM25 results with SBERT CE | [evaluate_bm25_ce_reranking.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/reranking/evaluate_bm25_ce_reranking.py) | :x: |
| Reranking top-100 BM25 results with Dense Retriever | [evaluate_bm25_sbert_reranking.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/evaluation/reranking/evaluate_bm25_sbert_reranking.py) | :x: |

### :beers: Dense Retrieval (Training) --- Outdated
> I highly recommend for training state-of-the-art retrieval models, please look into [Tevatron](https://github.com/texttron/tevatron/tree/main) or [Sentence-Transformers](https://github.com/UKPLab/sentence-transformers).

|                          Name                |     Link     | Upto Date |
| -------------------------------------------  |  ----------  | :-------: |
| Train SBERT with Inbatch negatives| [train_sbert.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/training/train_sbert.py) | :x: |
| Train SBERT with BM25 hard negatives| [train_sbert_BM25_hardnegs.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/training/train_sbert_BM25_hardnegs.py) | :x: |
| Train MSMARCO SBERT with BM25 Negatives | [train_msmarco_v2.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/training/train_msmarco_v2.py) | :x: |
| Train (SOTA) MSMARCO SBERT with Mined Hard Negatives | [train_msmarco_v3.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/training/train_msmarco_v3.py) | :x: |
| Train (SOTA) MSMARCO BPR with Mined Hard Negatives | [train_msmarco_v3_bpr.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/training/train_msmarco_v3_bpr.py) | :x: |
| Train (SOTA) MSMARCO SBERT with Mined Hard Negatives (Margin-MSE) | [train_msmarco_v3_margin_MSE.py](https://github.com/beir-cellar/beir/blob/main/examples/retrieval/training/train_msmarco_v3_margin_MSE.py) | :x: |

### :beers: Question Generation --- Outdated
> I highly recommend using state-of-the-art LLMs for question generation these days using [vLLM](https://github.com/vllm-project/vllm).

|                          Name                |     Link     |  Upto Date |
| -------------------------------------------  |  ----------  | :--------: |
| Synthetic Query Generation using T5-model | [query_gen.py](https://github.com/beir-cellar/beir/blob/main/examples/generation/query_gen.py) | :x: |
| (GenQ) Synthetic QG using T5-model + fine-tuning SBERT | [query_gen_and_train.py](https://github.com/beir-cellar/beir/blob/main/examples/generation/query_gen_and_train.py) | :x: |
| Synthetic Query Generation using Multiple GPU and T5 | [query_gen_multi_gpu.py](https://github.com/beir-cellar/beir/blob/main/examples/generation/query_gen_multi_gpu.py) | :x: |

### :beers: Benchmarking (Evaluation) --- Outdated

|                          Name                |     Link     | Upto Date |
| -------------------------------------------  |  ----------  | :-------: |
| Benchmark BM25 (Inference speed) | [benchmark_bm25.py](https://github.com/beir-cellar/beir/blob/main/examples/benchmarking/benchmark_bm25.py) | :x: |
| Benchmark Cross-Encoder Reranking (Inference speed) | [benchmark_bm25_ce_reranking.py](https://github.com/beir-cellar/beir/blob/main/examples/benchmarking/benchmark_bm25_ce_reranking.py) | :x: |
| Benchmark Dense Retriever (Inference speed) | [benchmark_sbert.py](https://github.com/beir-cellar/beir/blob/main/examples/benchmarking/benchmark_sbert.py) | :x: |