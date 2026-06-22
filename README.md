# 🔍 RAG Inference Engine

> Production-grade Retrieval-Augmented Generation pipeline delivering **5x inference throughput** over baseline with sub-200ms end-to-end latency.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-VectorStore-00ADD8?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![AWS SageMaker](https://img.shields.io/badge/AWS_SageMaker-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 🧩 Problem Statement

Enterprise LLM deployments suffer from hallucinations and stale knowledge. Naive RAG implementations bottleneck at retrieval and lack production-grade observability. This engine solves both — a scalable, monitored RAG system deployable on AWS SageMaker with quantized inference and async retrieval.

---

## 🏗️ Architecture

```
User Query
    │
    ▼
┌─────────────────────────────────┐
│         FastAPI Gateway          │
│   (async, rate-limited)          │
└───────────────┬─────────────────┘
                │
    ┌───────────▼───────────┐
    │   Query Encoder        │
    │  (sentence-transformers│
    └───────────┬───────────┘
                │ embedding
    ┌───────────▼───────────┐
    │   FAISS Vector Store   │  ◄── Document Ingestion Pipeline
    │  (IVF + PQ indexing)   │       (Kafka + Airflow)
    └───────────┬───────────┘
                │ top-k chunks
    ┌───────────▼───────────┐
    │   LLM Inference        │
    │  (SageMaker endpoint,  │
    │   INT8 quantized)      │
    └───────────┬───────────┘
                │
    ┌───────────▼───────────┐
    │  Prometheus / Grafana  │
    │  (latency, retrieval   │
    │   hit rate, throughput)│
    └───────────────────────┘
```

---

## ⚡ Key Results

| Metric | Baseline | This System |
|---|---|---|
| Inference throughput | 1x | **5x** |
| End-to-end latency (p95) | ~1000ms | **< 200ms** |
| Retrieval precision@5 | 61% | **79%** |
| Index build time (1M docs) | — | **< 8 min** |

---

## 🛠️ Tech Stack

- **Retrieval**: FAISS (IVF + Product Quantization), sentence-transformers
- **Orchestration**: LangChain, custom retrieval chain with MMR re-ranking
- **Serving**: FastAPI (async), AWS SageMaker real-time endpoint
- **Optimization**: INT8 quantization, batched inference, async retrieval
- **Ingestion**: Apache Kafka, Apache Airflow
- **Observability**: Prometheus metrics, Grafana dashboards
- **Infrastructure**: AWS EKS, Terraform, GitHub Actions CI/CD

---

## 🚀 Quickstart

```bash
# Clone and install
git clone https://github.com/Divya200145/rag-inference-engine.git
cd rag-inference-engine
pip install -r requirements.txt

# Set env variables
cp .env.example .env
# Edit .env with your AWS credentials and model endpoint

# Build FAISS index from documents
python scripts/build_index.py --input data/docs/ --output indexes/faiss_index

# Start the API server
uvicorn app.main:app --host 0.0.0.0 --port 8000

# Query the endpoint
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is the refund policy?", "top_k": 5}'
```

---

## 📁 Project Structure

```
rag-inference-engine/
├── app/
│   ├── main.py              # FastAPI app entrypoint
│   ├── retriever.py         # FAISS retrieval logic
│   ├── chains.py            # LangChain RAG chains
│   └── metrics.py           # Prometheus instrumentation
├── scripts/
│   ├── build_index.py       # Document ingestion & index build
│   └── benchmark.py         # Throughput & latency benchmarks
├── infra/
│   └── terraform/           # AWS EKS + SageMaker IaC
├── tests/
├── requirements.txt
└── Dockerfile
```

---

## 📈 Observability

The system exposes Prometheus metrics at `/metrics`:
- `rag_query_latency_seconds` — end-to-end query latency histogram
- `rag_retrieval_hit_rate` — % of queries with relevant top-k results
- `rag_inference_throughput` — requests/sec to the LLM endpoint

Import the included `grafana/dashboard.json` for a pre-built monitoring dashboard.

---

## 📄 License

MIT © Bala Divya
