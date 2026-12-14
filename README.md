<div align="center">

# Hi, I'm Ramzi 👋

### AI Engineer in the making · LLM Agents · RAG · Machine Learning

**M2 Systèmes Intelligents @ Sorbonne Université · Paris**

<br>

<a href="mailto:hamadiramzi518@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
<a href="https://github.com/mohamedramzi21?tab=repositories">
  <img src="https://img.shields.io/badge/GitHub-Projects-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br><br>

> **The LLM proposes. The code decides. A human approves.**

<br>

🟢 **OPEN TO WORK · 6-MONTH PFE INTERNSHIP · FEB 2027**

</div>

---

## About Me

I'm a **Master's student in Intelligent Systems at Sorbonne Université**, building **LLM agents and RAG systems** that can be trusted outside a demo.

What I work on:

**Agents → Tools → Guardrails → Retrieval → Testing → Deployment**

Most agent demos let the model do everything. I design the opposite way: the model **chooses an intent or a tool**, and the backend **validates the parameters, checks permissions and executes**. Sensitive actions wait for a human.

My engineering background (**preparatory classes + engineering cycle in automation**, then a **Licence in Engineering Sciences**) shaped how I build AI:

> **Constrain it. Test it. Trace it. Then let it act.**

Currently looking for a **6-month end-of-studies internship (PFE)** starting **February 2027**, in **Agentic AI, LLM Engineering, RAG, Generative AI or Machine Learning**.

---

## What I Build

<table>
<tr>
<td width="50%">

### 🤖 Agentic Systems

LangGraph workflows, ReAct assistants, tool calling and MCP servers.

I care about **controlled tools, role-based access and human-in-the-loop**, not autonomous black boxes.

</td>

<td width="50%">

### 🔎 RAG Systems

Hybrid retrieval (BM25 + vectors) with rank fusion.

Answers stay **grounded in the corpus**, citations are **checked by code**, documents are treated as **untrusted input**.

</td>
</tr>

<tr>
<td width="50%">

### 🧠 Machine Learning & Deep Learning

Time-series forecasting, NLP and computer vision.

From **Transformers and Neural CDEs (PyTorch)** to BERT-based NER and YOLO detection.

</td>

<td width="50%">

### 🛡️ Reliability & Production

Making AI systems safe to run.

**Tests, typed code, database migrations, masked traces, graceful degradation, Docker.**

</td>
</tr>
</table>

---

# Featured Projects

## 🤖 Workforce AI Orchestrator

### LLM Agents for HR Onboarding / Offboarding

When an employee joins or leaves, access to GitHub, Google Workspace and Slack must be opened or revoked. Forgetting is a security risk — so is letting an AI act alone.

**Architecture**

`Discovery → Planning → Plan validation → Risk assessment → LLM advisor → Human approval → Execution → Verification → Audit`

**Highlights**

- **LangGraph** workflow with **9 nodes** and conditional routing
- **DeepSeek** as an advisor only — it can never approve or trigger an action
- **ReAct chat assistant** choosing among **9 read-only tools**, with **RBAC** (HR / IT / Security)
- No model-generated SQL is ever executed — only validated, predefined queries
- No employee identifiers sent to the LLM · **LangSmith** traces with masked inputs/outputs
- **FastAPI** (async) · **PostgreSQL** + SQLAlchemy · **5 Alembic migrations**
- SaaS license management & Shadow IT detection modules
- **React / TypeScript** dashboard · **Docker Compose**

**Quality**

`30 pytest tests` · `isolated test database` · `simulation mode by default`

<br>

🔗 **[Explore Workforce AI Orchestrator →](https://github.com/mohamedramzi21/workforce-ai-orchestrator)**

---

## 📚 DevSupport AI

### Local RAG Assistant for Technical Diagnosis

Developers search runbooks, docs and logs during incidents. A generic LLM answers fast — and invents. DevSupport AI only answers from the imported corpus, separates **observations** from **hypotheses**, and cites its sources.

**Retrieval**

`PDF / Markdown / logs → Chunking → BM25 + Qdrant → RRF Fusion → Llama 3.1 (Ollama) → Citation check`

**Highlights**

- **Hybrid retrieval**: BM25 + dense vectors, weighted Reciprocal Rank Fusion
- **Citations validated by code**: a source is kept only if it was actually retrieved
- **Prompt-injection aware**: document content is delimited and never treated as instructions
- **Graceful degradation**: if the LLM is down, returns retrieved passages with high uncertainty — no invented answer
- Provider-agnostic design (`Embedder`, `VectorStore`, `LLMClient` protocols)
- **FastAPI** API (ingestion, search, incident tracking with relevance feedback) · **Streamlit** UI
- 100 % local: **Ollama**, no external API key

**Quality**

`22 pytest tests` · `ruff` · `mypy` · `offline tests with fake LLM`

<br>

🔗 **[Explore DevSupport AI →](https://github.com/mohamedramzi21/devsupport-ai)**

---

## 🚨 Incident Triage Agent

### Tool-Calling SRE Agent · Deployed

A **DeepSeek** agent investigates a failing service and writes a **root-cause analysis** report.

**Loop**

`Incident → LLM picks a tool → Python executes it → Result back to LLM → RCA report`

**Highlights**

- **3 tools**: service status, recent errors, error-pattern detection (connection pool, timeouts, memory)
- Demo "payment-api" that generates incidents on demand
- **Flask** API deployed on **Render**, triage endpoint protected by token (constant-time comparison)
- Optional **Google Cloud Logging** backend

<br>

🔗 **[Explore Incident Triage Agent →](https://github.com/mohamedramzi21/Agent-IA-de-triage)**

---

## 🔌 MCP Demo

### LangChain Agent × Model Context Protocol Server

**Architecture**

`Agent (LangChain) ⇄ MCP Server (Streamable HTTP) → SQLite · Web search`

- MCP server exposing **10 tools**: directory lookup, user profiles (read / create / update / activate) and web search (**Tavily**)
- The agent **discovers tools at startup** and calls them from natural-language questions
- LLM hosted on **Ollama Cloud** · environment managed with **uv**

<br>

🔗 **[Explore MCP Demo →](https://github.com/mohamedramzi21/mcp-demo)**

---

## 🎯 Text2Reward

### LLM-Generated Reward Functions for Reinforcement Learning · *in progress*

Scaled-down replication of **Text2Reward (ICLR 2024)**: a natural-language goal ("reach the goal without hitting walls") becomes a dense reward function used to train an RL agent.

`Instruction → LLM → compute_reward() → GridWorld → PPO → Evaluation`

- ✅ Zero-shot generation module, every run fully logged (prompt, raw answer, code, model, tokens)
- 🔄 GridWorld environment (**Gymnasium**) and **PPO** training (**Stable-Baselines3**)
- 🔄 Comparison: sparse vs hand-crafted vs LLM-generated reward

<br>

🔗 **[Explore Text2Reward →](https://github.com/mohamedramzi21/text2reward-aihm)**

---

## 🌫️ PM2.5 Air-Quality Forecasting

### Research Internship · ETIS Lab (CY Cergy)

Deep-learning forecasting of fine particles with **Transformer, Neural CDE and hybrid Transformer-ANCDE** models (PyTorch, torchcde), evaluated with **RMSE** over several horizons.

The repository contains the **EDA and preprocessing pipeline** on airport indoor air-quality sensors (EU InSecTT project, one year of data):

- 2-second signal aggregated per minute (mean / max / std) and merged with hourly weather
- Autocorrelation up to 10 h → 24 h history window · daily peaks tied to flight activity
- **Leakage-free pipeline**: chronological split, median imputation, percentile clipping, scaler fitted on train only, sliding windows

<br>

🔗 **[Explore Project →](https://github.com/mohamedramzi21/hybrid_transformer)**

---

## 🛞 Autonomous Navigation with ROS 2

### Academic Project · Robotics

A **TurtleBot3** completing successive challenges in Gazebo simulation and on the real robot:

- Line following with **OpenCV** (HSV segmentation) and a tunable **PID** controller
- Obstacle avoidance combining **YOLO** detection with a **LIDAR** safety fallback
- Real-time HSV calibration node

<br>

🔗 **[Explore Project →](https://github.com/mohamedramzi21/ros2_robot)**

---

# Tech Stack

<div align="center">

### Agents & Generative AI

`LangGraph` `LangChain` `MCP` `Tool calling` `ReAct` `RAG` `Qdrant` `Ollama` `DeepSeek` `Claude` `Gemini`

### Machine Learning

`PyTorch` `torchcde` `Scikit-learn` `Transformers` `BERT` `YOLO` `Stable-Baselines3`

### Backend & Data

`Python` `FastAPI` `Flask` `Pydantic` `PostgreSQL` `SQLAlchemy` `Alembic` `SQLite`

### Frontend

`React` `TypeScript` `Streamlit` `Angular`

### Quality & Deployment

`pytest` `ruff` `mypy` `Docker` `LangSmith` `uv` `Git` `ROS 2`

### Programming

`Python` `SQL` `Java` `TypeScript`

</div>

---

# How I Design Agents

```text
                    ┌──────────────────────┐
                    │         LLM          │
                    │  proposes an intent  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │        CODE          │
                    │ validates & checks   │
                    │ permissions (RBAC)   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │        HUMAN         │
                    │ approves sensitive   │
                    │ actions              │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │       SYSTEM         │
                    │ executes & verifies  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │        AUDIT         │
                    │ logs, traces, tests  │
                    └──────────────────────┘
```
