# 🤖 AI Engineer Hackathon

> **Build. Ship. Demo.** A hands-on hackathon where teams design and deliver working AI-powered solutions to real-world problems.

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Table of Contents

1. [About](#-about)
2. [Problem Statement](#-problem-statement)
3. [Our Solution](#-our-solution)
4. [Key Features](#-key-features)
5. [Architecture](#-architecture)
6. [Tech Stack](#-tech-stack)
7. [Project Structure](#-project-structure)
8. [Getting Started](#-getting-started)
9. [Usage](#-usage)
10. [Evaluation & Results](#-evaluation--results)
11. [Hackathon Timeline](#-hackathon-timeline)
12. [Judging Criteria](#-judging-criteria)
13. [Team](#-team)
14. [Future Scope](#-future-scope)
15. [License](#-license)

---

## 🧠 About

This repository contains our submission for the **AI Engineer Hackathon**. The goal is to go beyond a model in a notebook and deliver an **end-to-end AI system**: data ingestion, model/LLM integration, an API, a usable interface, and measurable evaluation.

- **Event:** AI Engineer Hackathon
- **Organized by:** _<organizer name>_
- **Dates:** _<start date> – <end date>_
- **Track:** _<e.g. GenAI / RAG / Agents / Computer Vision / MLOps>_

---

## ❓ Problem Statement

_Describe the problem in 3–5 sentences._

> **Example:** Enterprise teams spend hours searching through scattered internal documents (policies, SOPs, tickets) to answer routine questions. Existing keyword search misses context and returns long documents instead of direct answers.

**Who is affected:** _<target users>_
**Why it matters:** _<time / cost / quality impact>_

---

## 💡 Our Solution

_Summarize your approach in one paragraph._

> **Example:** An AI knowledge assistant that uses **Retrieval-Augmented Generation (RAG)** to answer questions over internal documents with cited sources, plus an **agent layer** that can take follow-up actions such as creating a ticket or drafting an email.

---

## ✨ Key Features

- 🔍 **Semantic search** over PDFs, docs, and web pages
- 💬 **Conversational Q&A** with source citations
- 🤖 **Agentic workflows** – tool calling for actions (tickets, emails, summaries)
- 🛡️ **Guardrails** – PII masking, prompt-injection checks, hallucination control
- 📊 **Evaluation dashboard** – accuracy, latency, and cost per query
- 🚀 **One-command deployment** with Docker

---

## 🏗️ Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│   Frontend   │────▶│   FastAPI    │────▶│   Orchestrator   │
│ (Streamlit / │     │   Backend    │     │ (Agent + Tools)  │
│    React)    │◀────│              │◀────│                  │
└──────────────┘     └──────┬───────┘     └────────┬─────────┘
                            │                      │
                   ┌────────▼────────┐    ┌────────▼────────┐
                   │  Vector Store   │    │    LLM API      │
                   │ (FAISS/Chroma)  │    │ (Claude / OSS)  │
                   └────────▲────────┘    └─────────────────┘
                            │
                   ┌────────┴────────┐
                   │ Ingestion Pipe  │
                   │ chunk → embed   │
                   └─────────────────┘
```

**Flow:**
1. Documents are ingested, chunked, embedded, and stored in a vector DB.
2. A user query is embedded and the top-k relevant chunks are retrieved.
3. The LLM generates a grounded answer with citations.
4. If an action is needed, the agent calls the appropriate tool.
5. Every request is logged for evaluation and monitoring.

---

## 🛠️ Tech Stack

| Layer            | Technology                                   |
|------------------|----------------------------------------------|
| Language         | Python 3.10+                                 |
| LLM              | Claude API / open-source LLM (Llama, Mistral) |
| Orchestration    | LangChain / LlamaIndex / custom agent loop   |
| Embeddings       | sentence-transformers / provider embeddings  |
| Vector DB        | FAISS / ChromaDB / pgvector                  |
| Backend          | FastAPI                                      |
| Frontend         | Streamlit / React                            |
| Evaluation       | RAGAS / custom eval scripts                  |
| Deployment       | Docker, GitHub Actions                       |

---

## 📁 Project Structure

```
.
├── app/
│   ├── api/              # FastAPI routes
│   ├── agents/           # Agent logic and tool definitions
│   ├── rag/              # Retrieval, chunking, embeddings
│   ├── guardrails/       # Safety and validation
│   └── main.py           # App entry point
├── frontend/             # UI (Streamlit or React)
├── data/
│   ├── raw/              # Source documents
│   └── processed/        # Chunks and embeddings
├── notebooks/            # Experiments and EDA
├── eval/                 # Evaluation datasets and scripts
├── tests/                # Unit and integration tests
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── .env.example
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Git
- Docker (optional)
- An LLM API key

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env
# then edit .env and add your API keys
```

### Environment Variables

```env
LLM_API_KEY=your_api_key_here
MODEL_NAME=your_model_name
VECTOR_DB_PATH=./data/vectorstore
LOG_LEVEL=INFO
```

### Run Locally

```bash
# Ingest documents
python -m app.rag.ingest --source data/raw

# Start the backend
uvicorn app.main:app --reload --port 8000

# Start the frontend (in a new terminal)
streamlit run frontend/app.py
```

### Run with Docker

```bash
docker compose up --build
```

- API docs: http://localhost:8000/docs
- UI: http://localhost:8501

---

## 🧪 Usage

**API example:**

```bash
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the leave policy for new joiners?"}'
```

**Response:**

```json
{
  "answer": "New joiners are eligible for ...",
  "sources": ["hr_policy.pdf#page=4"],
  "latency_ms": 820
}
```

---

## 📊 Evaluation & Results

| Metric                 | Baseline | Our System |
|------------------------|----------|------------|
| Answer accuracy        | _xx%_    | _xx%_      |
| Faithfulness           | _xx%_    | _xx%_      |
| Avg. latency           | _x.x s_  | _x.x s_    |
| Cost per 1K queries    | _$x.xx_  | _$x.xx_    |

_Explain how you built the evaluation set and what the numbers show._

---

## ⏱️ Hackathon Timeline

| Phase                     | Duration   | Deliverable                         |
|---------------------------|------------|-------------------------------------|
| Kickoff & team formation  | Hour 0–1   | Problem statement finalized         |
| Ideation & design         | Hour 1–3   | Architecture diagram                |
| Core build                | Hour 3–16  | Working RAG / agent pipeline        |
| Integration & UI          | Hour 16–20 | End-to-end demo                     |
| Evaluation & polish       | Hour 20–22 | Metrics, tests, README              |
| Final pitch               | Hour 22–24 | 5-minute demo + Q&A                 |

---

## 🏆 Judging Criteria

| Criterion                 | Weight |
|---------------------------|--------|
| Innovation & creativity   | 25%    |
| Technical implementation  | 25%    |
| Real-world impact         | 20%    |
| Responsible AI & safety   | 15%    |
| Presentation & demo       | 15%    |

---

## 👥 Team

| Name          | Role                          | GitHub              |
|---------------|-------------------------------|---------------------|
| Aryan Baranwal  | AI/ML Engineer – RAG & Agents | _@username_         |
| Harsh Varshney  | Backend Engineer – API        | _@username_         |
| _<Member 3>_  | Frontend / UX                 | _@username_         |
| _<Member 4>_  | Data & Evaluation             | _@username_         |

---

## 🔮 Future Scope

- Multi-modal input (images, audio, tables)
- Fine-tuning a domain-specific model
- Role-based access control over documents
- Real-time monitoring with alerts for drift and hallucinations
- Integration with Slack / Microsoft Teams

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

<p align="center">Made with ❤️ during the AI Engineer Hackathon</p>
