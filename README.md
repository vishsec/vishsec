<div align="center">
  <img height="150" src="https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExNWl0bXhhNW9hZHNwZXJoOTcxYnZtOGZsaHVuMTF5Z2g4NnZ4Z2VxNyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/f3iwJFOVOwuy7K6FFw/giphy.gif" />
</div>

# Vishwajit Avarsekar

**Backend & AI Systems Engineer — building production-grade RAG, agents, and inference services with real evaluation harnesses.**  
Based in Bengaluru · Open to early-stage AI/backend engineering roles

[Portfolio](https://vishsec.pages.dev/) · [Technical Blog](https://vishsec.hashnode.dev/) · [LinkedIn](https://linkedin.com) · [X](https://x.com) · `vishsecures@gmail.com`

---

## What I Work On
- **Agents & MCP** — LangGraph state graphs, human-in-the-loop approval gates, and custom MCP tool servers.
- **Retrieval & Search** — Hybrid search (BM25 + vector), OpenSearch indexing, pgvector, and deterministic citation verification.
- **Production ML & Eval** — Fine-tuned classifiers, ONNX CPU serving, Presidio PII masking, and offline replay CI evals.
- **Backend Foundations** — High-throughput REST APIs, complex PostgreSQL query optimization, and production services in Python and Java/Spring Boot.

## Featured Projects

| Project | What it is | Stack | Links |
|---|---|---|---|
| **[Patient_QA_Agent](https://github.com)** | Clinical Chart-QA pipeline with 5 deterministic verifier gates (PII masking, injection scan, abstain threshold, quote verification, schema check) and human-in-the-loop approval. | Python, LangGraph, FastAPI, pgvector, MCP | [Code](https://github.com) |
| **[subvision](https://github.com/vishsec/subvision)** | Knee osteoarthritis pre-read aid (DenseNet121 + TTA, 0.950 AUC) served as a 28 MB ONNX model with Grad-CAM overlays, DICOM support, and CI parity tests. | Python, PyTorch, ONNX, FastAPI, Docker | [Live Demo](https://streamlit.app) · [Writeup](https://vishsec.hashnode.dev/) |
| **[fssai-rag](https://github.com)** | Hybrid-search (BM25 + vector) RAG system answering queries over Indian food-safety regulations without losing exact clause matches. | Python, OpenSearch, Gemini, Hybrid Search | [Code](https://github.com) · [Writeup](https://vishsec.hashnode.dev/) |
| **[nutri-score-classifier](https://github.com)** | Fine-tuned DistilBERT classifier (~926k training samples) predicting Nutri-Score grades (A–E) from ingredient text, evaluated on an India-specific holdout. | Python, PyTorch, Hugging Face | [Code](https://github.com) · [Writeup](https://vishsec.hashnode.dev/) |
| **[latency-break](https://github.com)** | Published npm package for breaking down and profiling API latency. | TypeScript, Node.js | [Code](https://github.com) |

## Stack
**Languages:** Python · Java · TypeScript · SQL  
**AI & Search:** PyTorch · LangGraph · MCP · OpenSearch · pgvector · Hugging Face · ONNX  
**Backend & Infra:** FastAPI · Spring Boot · PostgreSQL · MongoDB · Docker · pytest · GitHub Actions
