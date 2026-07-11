# NeuroOS

**Autonomous AI Workforce for Business Operations**

NeuroOS is a multi-agent AI platform that automates B2B business workflows. Instead of relying on a single chatbot, NeuroOS uses specialized AI agents coordinated by an Orchestrator to process business requests, enforce company policies, and involve humans only when necessary.

---

## Features

- Multi-Agent AI Architecture
- Autonomous Workflow Orchestration
- Human-in-the-Loop Approval System
- Trust Loop (Learning from Previous Decisions)
- Live Dashboard
- Real-time Activity Logs
- REST API + WebSocket
- AI-powered Document Generation

---

## Agents

- Finance Agent
- Procurement Agent
- HR Agent
- Customer Support Agent
- Knowledge Agent
- Orchestrator Agent

---

## Tech Stack

### Frontend
- HTML
- JavaScript
- Tailwind CSS

### Backend
- Python
- FastAPI
- SQLAlchemy

### AI
- LangGraph
- Gemini / OpenAI
- Rule-based Fallback

### Database
- SQLite
- PostgreSQL
- Redis
- Qdrant

---

## Architecture

```
Business Request
        │
        ▼
   Orchestrator
        │
 ┌──────┼──────┐
 ▼      ▼      ▼
Finance HR Procurement
        │
        ▼
  Trust Loop
        │
        ▼
 Human Approval
        │
        ▼
 Generated Document
```

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open:

```
http://localhost:8000/demo
```

or

```
http://localhost:8000/docs
```

---

## Project Highlights

- Automates invoice processing
- Screens resumes
- Generates purchase orders
- Supports customer ticket handling
- Learns from previous approvals using the Trust Loop
- Keeps humans in control for high-risk decisions

---

## Future Improvements

- ERP & CRM Integration
- Email Automation
- Cloud Deployment
- Multi-Tenant Support
- Advanced Analytics

---

## License

MIT License