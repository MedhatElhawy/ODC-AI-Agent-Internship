# ODC AI Agent Internship

A collection of practical labs, Jupyter notebooks, Python scripts, assignments, and mini-projects completed during the **AI Agent Developer Training Program** at **Orange Digital Center (ODC) Egypt**, in collaboration with **Digital HUB (D-HUB) Egypt**.

The training took place from **August 28 to September 25, 2026**, and covered the fundamentals and practical applications of Large Language Models (LLMs), AI Agents, Retrieval-Augmented Generation (RAG), LangChain, multi-agent systems, automation, and deployment.

---

## Featured Projects

The following projects represent the major practical applications developed during the internship. They are hosted in separate repositories.

### 1. VentureAgent

**Multi-Agent Startup Valuation & Due Diligence System**

An AI-powered investment analysis pipeline that processes startup pitch deck PDFs and financial CSV files to support automated startup evaluation and investment due diligence.

**Key Features:**
- Multi-agent architecture for collaborative investment analysis.
- Hybrid retrieval using BM25 and FAISS.
- RAG-based analysis of pitch decks and financial documents.
- Financial discrepancy detection.
- Automated investment memo generation in PDF format.
- FastAPI backend.
- Four-tab Gradio user interface.

**Technologies:** Python, LangChain, RAG, BM25, FAISS, FastAPI, Gradio, and LLMs.

**Repository:** [MedhatElhawy/VentureAgent](https://github.com/MedhatElhawy/VentureAgent)

### 2. Cyber Threat Hunter & Incident Responder

**RAG-Based Cybersecurity Analysis System**

A Retrieval-Augmented Generation mini-project designed to analyze network intrusion logs from the CIC-IDS2017 dataset and provide incident investigation insights grounded in the NIST SP 800-61r3 incident response guidelines.

**Key Focus Areas:**
- Network intrusion log analysis.
- Retrieval-Augmented Generation.
- Cybersecurity knowledge integration.
- Evidence-grounded incident investigation.
- Incident response guidance.

**Repository:** [MedhatElhawy/cyber-threat-hunter](https://github.com/MedhatElhawy/cyber-threat-hunter)

---

## Repository Structure

The repository is organized according to the ten training sessions:

```text
ODC-AI-Agent-Internship/
│
├── Session 1/   # LLM Fundamentals & Prompt Engineering
├── Session 2/   # Introduction to AI Agents & LLM Ecosystem
├── Session 3/   # Knowledge Integration & Fine-Tuning
├── Session 4/   # Retrieval-Augmented Generation (RAG)
├── Session 5/   # LangChain Basics – Chains & Tools
├── Session 6/   # Memory & Context Handling
├── Session 7/   # Multi-Agent Collaboration
├── Session 8/   # Automation & API Integration
├── Session 9/   # Web Interfaces, Evaluation & Debugging
├── Session 10/  # Quantization, Guardrails & Deployment
│
├── .gitignore
└── README.md
```

Each session directory contains the corresponding practical notebooks, Python scripts, exercises, and assignments.

---

## Training Sessions Overview

### Session 1 — LLM Fundamentals & Prompt Engineering

**Topics:**
- Introduction to Large Language Models.
- Calling LLM APIs.
- Prompt engineering fundamentals.
- Structured outputs and output parsers.

**Practical Work:**
- `Calling LLM.ipynb`
- `Output Parser.ipynb`
- `Output Parser 2.ipynb`
- `Output Parser 3.ipynb`
- `Prompt Example with output parser.ipynb`
- `Task 1.ipynb`
- `Task 1 (Output Parser).pdf`

### Session 2 — Introduction to AI Agents & LLM Ecosystem

**Topics:**
- AI Agent fundamentals and architecture.
- Tool calling and function integration.
- Connecting LLMs with external tools.
- Building simple tool-using agents.

**Practical Work:**
- `AI Agent with tools.ipynb`
- `AI Agent with tools 2.ipynb`
- `AI Agent with distance.ipynb`
- `AI Agent with weather system.ipynb`
- `Task 2.ipynb`
- `Task 2 (AI Agent).pdf`

### Session 3 — Knowledge Integration & Fine-Tuning

**Topics:**
- Integrating external knowledge into LLM applications.
- Fine-tuning concepts and workflows.
- Updating model knowledge.
- Working with domain-specific information.

**Practical Work:**
- `FineTuning_NewKnowledge.ipynb`
- `fine-tune-summary.ipynb`
- `fine tune summary 2.ipynb`
- `Task 3.ipynb`
- `Task 3 (Fine-Tuning).pdf`

### Session 4 — Retrieval-Augmented Generation (RAG)

**Topics:**
- RAG architecture and workflows.
- Document loading and text processing.
- Embeddings and vector databases.
- Retrieval from different data sources.
- Building question-answering systems.

**Practical Work:**
- `RAG (DS 1).ipynb`
- `RAG (DS 2).ipynb`
- `RAG MIX.ipynb`
- `RAG WITH EXCEL.ipynb`
- `RAG With text.ipynb`
- `Task 4.ipynb`
- `Task 4 (RAG).pdf`

### Session 5 — LangChain Basics: Chains & Tools

**Topics:**
- Introduction to LangChain.
- Building and connecting chains.
- Integrating RAG with LangChain.
- Tool integration and workflow orchestration.

**Practical Work:**
- `Chaining.ipynb`
- `Chaining + RAG.ipynb`
- `Match Analysis Chaining.ipynb`
- `RAG With Langchain 1.ipynb`
- `RAG With Langchain 2.ipynb`
- `RAG With langchain 3.ipynb`
- `Task 5.ipynb`
- `Task 5 (LangChain).pdf`

### Session 6 — Memory & Context Handling

**Topics:**
- Conversation memory management.
- Sliding-window memory.
- Full conversation history.
- Summary-based memory.
- Managing context in LLM applications.

**Practical Work:**
- `Memory handle 1 - last 5.ipynb`
- `Memory handle 2 - last 5.ipynb`
- `Memory handle - full chat 1.ipynb`
- `Memory handle - full chat (after).ipynb`
- `Memory handle - Summary.ipynb`
- `Task 6.ipynb`
- `Task 6 (Memory and context).pdf`

### Session 7 — Multi-Agent Collaboration

**Topics:**
- Multi-agent system architecture.
- Agent collaboration and communication.
- Combining RAG and memory with agents.
- Coordinating multiple agents to complete tasks.
- Automated report generation.

**Practical Work:**
- `Agent Collab (Real).ipynb`
- `Agent colab (RAG + Memory).ipynb`
- `Agent colab - Report Generation.ipynb`
- `Agent colab Match Analysis.ipynb`
- `Task 7.ipynb`
- `Task 7 (Multi-Agent Collabration).pdf`

### Session 8 — Automation & API Integration

**Topics:**
- Automating workflows using AI.
- API integration with LLM applications.
- Connecting agents to external services.
- Building automated reporting and management workflows.

**Practical Work:**
- `Automation orders.ipynb`
- `Automation Project Managment.ipynb`
- `Automation Report.ipynb`
- `Automation With RAG.ipynb`
- `Task 8.ipynb`
- `Task 8 (Automation and API).pdf`

### Session 9 — Web Interfaces, Evaluation & Debugging

**Topics:**
- Building web interfaces for AI applications.
- Integrating RAG into interactive applications.
- Improving user experience.
- Debugging and evaluating AI workflows.
- Iterative application development.

**Practical Work:**
- `building web interface + RAG.ipynb`
- `building web interface + RAG (improved).ipynb`
- `building web interface low 1.ipynb`
- `building web interface low 1 (after Improvement).ipynb`
- `Task 9.ipynb`
- `Task 9 (Buildin Web Interface).pdf`

### Session 10 — Quantization, Guardrails & Deployment

**Topics:**
- Model quantization.
- LLM application optimization.
- Guardrails and responsible AI application development.
- Model deployment and remote access.
- Building practical AI mini-projects.

**Practical Work:**
- `Quantization.ipynb`
- `NGROK_Kaggle.ipynb`
- `NGROK_Send_Prompt_Local.ipynb`
- `Projects/cv-parser.ipynb`
- `Projects/pdf-q-a-assistant.ipynb`
- `Projects/parser.py`
- `Projects/Summarizer.py`

---

## Core Topics & Technologies

| Area | Concepts & Technologies |
| :--- | :--- |
| **LLM Foundations** | Large Language Models, Prompt Engineering, Structured Outputs, Output Parsers |
| **AI Agents** | Tool Calling, Agent Architecture, Multi-Agent Collaboration |
| **RAG & Knowledge Integration** | Embeddings, Vector Search, FAISS, BM25, Document Processing |
| **LangChain** | Chains, Tools, Memory, RAG Pipelines |
| **Conversation Memory** | Sliding Window, Full History, Summary-Based Memory |
| **Automation & APIs** | API Integration, Workflow Automation, External Tools |
| **Interfaces** | Gradio, Interactive AI Applications |
| **Backend Development** | FastAPI, Python |
| **Model Optimization** | Quantization, Deployment, ngrok |
| **Development Environment** | Python, Jupyter Notebook, Hugging Face |

---

## Getting Started

### Prerequisites

Before exploring the notebooks, make sure you have:

- Python installed.
- Git installed.
- Jupyter Notebook or JupyterLab.
- A code editor such as VS Code.
- API keys for the specific LLM providers or external services used in individual notebooks.

### 1. Clone the Repository

```bash
git clone https://github.com/MedhatElhawy/ODC-AI-Agent-Internship.git

cd ODC-AI-Agent-Internship
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows (Git Bash):**

```bash
source .venv/Scripts/activate
```

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install Required Dependencies

Dependencies may vary between sessions and notebooks.

Install the required packages for the notebook you want to run. For example:

```bash
pip install jupyter notebook
```

Some exercises may additionally require packages such as:

```bash
pip install langchain langchain-community
pip install faiss-cpu
pip install gradio
pip install fastapi
pip install python-dotenv
```

> **Note:** These are example dependencies, not a complete or universal requirements list. Check the imports and setup instructions inside each notebook before running it.

### 4. Configure API Keys

Some notebooks require API keys from external LLM providers or services.

Create a local `.env` file in the appropriate working directory:

```env
HUGGINGFACE_API_KEY=your_api_key_here
LLM_API_KEY=your_api_key_here
```

Load environment variables securely using `python-dotenv` when needed:

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv("LLM_API_KEY")
```

**Security Guidelines:**
- Never hardcode API keys or access tokens in notebooks or Python scripts.
- Never commit `.env` files.
- Avoid committing notebooks containing sensitive outputs or credentials.
- Use environment variables or secure secret-management tools.

---

## Learning Outcomes

Throughout the training, I gained practical exposure to:

- Designing prompts and interacting with LLM APIs.
- Building AI agents capable of using external tools.
- Developing RAG pipelines for document-based question answering.
- Integrating different knowledge sources into LLM applications.
- Managing conversation memory and context.
- Building collaborative multi-agent workflows.
- Automating tasks through APIs and external services.
- Developing interactive AI applications using Gradio.
- Building backend services using FastAPI.
- Exploring model quantization and deployment workflows.

---

## Repository Notes

- The repository is structured by training session to make the learning journey easy to navigate.
- Notebooks are provided as practical learning materials and may require additional configuration before execution.
- Some examples depend on external APIs, models, datasets, or services.
- The two featured major projects are maintained separately to keep their source code and documentation organized.
- This repository is intended for educational and portfolio purposes.

---

## Author

**Medhat Orabi**

AI Engineering Student | Applied AI & AI Agents

- **GitHub:** [@MedhatElhawy](https://github.com/MedhatElhawy)
- **LinkedIn:** [Medhat Orabi](https://www.linkedin.com/in/medhat-orabi-12bb76292/)

---
