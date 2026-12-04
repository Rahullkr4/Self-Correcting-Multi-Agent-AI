# 🤖 Self-Correcting Multi-Agent AI

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-1C3C3C?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?style=for-the-badge&logo=digitalocean&logoColor=white)
![License](https://img.shields.io/badge/License-Apache_2.0-orange?style=for-the-badge)

An intelligent multi-agent AI system that generates, evaluates,
and iteratively refines LLM responses through automated feedback
loops using LangGraph, FastAPI, and DigitalOcean Serverless Inference.

---

## 📌 Project Overview

Traditional LLM applications generate responses in a single step,
which may result in incomplete or inconsistent outputs.

This project explores a self-correcting multi-agent architecture
where specialized AI agents collaborate to generate, evaluate,
and improve responses based on predefined quality criteria.

The system demonstrates Agentic AI, multi-agent orchestration,
conditional routing, structured LLM evaluation, and intelligent
workflow automation.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Writer Agent]
    B --> C[Reviewer Agent]
    C --> D{Quality Check}
    D -->|PASS| E[Final Response]
    D -->|REVISE| F[Reviser Agent]
    F --> C
    D -->|Revision Limit Reached| E
```

---

## 🧠 Multi-Agent Workflow

| Agent | Responsibility |
|---|---|
| ✍️ Writer Agent | Generates the initial response |
| 🔍 Reviewer Agent | Evaluates response quality and provides feedback |
| 🔄 Reviser Agent | Refines the response based on reviewer feedback |

The workflow continues until the response satisfies the review
criteria or reaches the configured maximum revision limit.

---

## ✨ Key Features

- Multi-agent collaboration and orchestration
- Automated response generation and refinement
- Self-correcting AI feedback loops
- Conditional routing using LangGraph
- Structured LLM response evaluation
- DigitalOcean Serverless Inference integration
- Pydantic-based output validation
- Configurable revision limits
- Interactive browser-based interface
- REST API and command-line support
- Workflow execution trace
- Environment-based configuration

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Generative AI | Large Language Models (LLMs) |
| Agentic AI Framework | LangGraph |
| LLM Inference | DigitalOcean Serverless Inference |
| Backend Framework | FastAPI |
| API Integration | REST APIs, OpenAI-compatible API |
| Data Validation | Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Environment Management | Python-dotenv |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
Self-Correcting-Multi-Agent-AI/
│
├── app.py                  # FastAPI application
├── backend.py              # Multi-agent workflow
├── requirements.txt        # Project dependencies
├── README.md               # Project documentation
├── LICENSE                 # Apache 2.0 License
│
├── templates/
│   └── index.html          # Web interface
│
└── static/
    ├── app.js              # Frontend functionality
    └── style.css           # UI styling
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.11 or higher
- Git
- DigitalOcean Model Access Key
- Access to DigitalOcean Serverless Inference

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Rahullkr4/Self-Correcting-Multi-Agent-AI.git

cd Self-Correcting-Multi-Agent-AI
```

### 2️⃣ Create a Virtual Environment

```bash
python -m venv .venv
```

For Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS/Linux:

```bash
source .venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Configure Environment Variables

Create a `.env` file in the project root directory.

```env
MODEL_ACCESS_KEY=your_digitalocean_access_key
DO_INFERENCE_BASE_URL=https://inference.do-ai.run/v1
DO_MODEL=kimi-k3
MAX_REVISIONS=3
```

Never expose or commit your API credentials.

### 5️⃣ Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://localhost:8000
```

Alternatively, run the command-line version:

```bash
python backend.py
```

---

## 🔄 How It Works

1. The user submits a topic through the web interface.
2. The Writer Agent generates an initial response.
3. The Reviewer Agent evaluates the generated content.
4. If the response passes the quality check, it is returned.
5. Otherwise, the Reviser Agent improves the response.
6. The revised response is evaluated again.
7. The workflow terminates when the response passes or
   the maximum revision limit is reached.

### Workflow State

The LangGraph workflow maintains the following state:

- Topic
- Draft
- Feedback
- Decision
- Revision Count

This shared state enables communication and coordination
between the specialized AI agents.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Opens the web interface |
| GET | `/api/config` | Returns runtime configuration |
| POST | `/api/run` | Executes the multi-agent workflow |

### Example API Request

```json
{
  "topic": "What is Agentic AI?"
}
```

### Illustrative API Response

```json
{
  "topic": "What is Agentic AI?",
  "final_answer": "Generated and refined AI response...",
  "final_decision": "PASS",
  "revision_count": 1,
  "provider": "DigitalOcean Serverless Inference",
  "max_revisions": 3
}
```

The actual API response also includes workflow events
and model configuration metadata.

---

## 💡 Potential Applications

- AI-powered content generation
- Automated response quality improvement
- Educational AI assistants
- Intelligent document refinement
- LLM-based workflow automation
- Multi-agent decision-support systems
- Automated knowledge assistants

---

## 📚 Learning Objectives

This portfolio project focuses on understanding:

- Generative AI and Large Language Models
- Agentic AI and Multi-Agent Systems
- Prompt Engineering
- LangGraph workflow orchestration
- Conditional routing and feedback loops
- Structured LLM outputs
- API integration and backend development
- Intelligent workflow automation

---

## 🚀 Future Enhancements

- Retrieval-Augmented Generation (RAG) integration
- Support for additional LLM providers
- Persistent conversation memory
- Advanced response evaluation metrics
- Improved user interface
- Authentication and rate limiting
- Cloud deployment and monitoring

---

## 🔐 Security

- API credentials should be stored in environment variables.
- Never commit the `.env` file to GitHub.
- Rotate any accidentally exposed API keys.
- Add authentication and rate limiting before public deployment.

---

## 📖 Project Attribution

This is a tutorial-based portfolio learning project adapted from
[DSwithBappy's original repository](https://github.com/entbappy/Self-Correcting-Multi-Agent-System-with-DigitalOcean).

The application code is reproduced under the Apache License 2.0,
with documentation customized for this learning portfolio.

Local execution and deployment have not yet been verified.

---

## 📄 License

This project is licensed under the Apache License 2.0.

See the [LICENSE](LICENSE) file for more information.

---

## 👨‍💻 About Me

Hi there! I'm **Rahul Kumar Lohra**, a Production Engineering
undergraduate at the **National Institute of Technology, Agartala**,
and an aspiring AI Engineer, Data Analyst, and Data Engineer.

I am passionate about Artificial Intelligence, Generative AI,
Agentic AI, intelligent automation, and data-driven technologies.

### 💻 Technical Interests

- Artificial Intelligence & Generative AI
- Agentic AI & Multi-Agent Systems
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Python & SQL
- Data Analytics & Data Engineering
- Intelligent Automation

I am currently focused on strengthening my technical skills,
exploring modern AI technologies, and building practical
portfolio projects.

### 🔗 Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rahullkr4)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rahul-kumar-103bb62a7/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/rahul_kr_3/)

---

<div align="center">

### ⭐ Support This Project

If you find this project interesting or useful, consider giving
it a star on GitHub!

**Keep Learning | Keep Building | Keep Innovating**

</div>
