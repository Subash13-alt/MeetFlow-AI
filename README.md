# MeetingOS — Autonomous Meeting-to-Execution AI Workflow System

## Quick Start

### 1. Set your Gemini API key
```bash
export GEMINI_API_KEY="your-gemini-api-key-here"
```
Get a free key at: https://aistudio.google.com/app/apikey

### 2. Install dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 3. Start the backend
```bash
cd backend
python main.py
```
Backend runs at: http://localhost:8000
API docs at: http://localhost:8000/docs

### 4. Open the frontend
Open `frontend/index.html` in your browser directly.
OR (recommended, to avoid CORS issues):
```bash
cd frontend
python -m http.server 3000
```
Then visit: http://localhost:3000

---

## Project Structure

```
meetingos/
├── backend/
│   ├── main.py              # FastAPI app, lifespan, CORS
│   ├── database.py          # SQLite init, session context manager
│   ├── models.py            # Pydantic request/response models
│   ├── ai_service.py        # Gemini AI integration (extraction + reassignment)
│   ├── requirements.txt
│   ├── agents/
│   │   ├── audit_agent.py       # Immutable audit log writer
│   │   ├── escalation_agent.py  # Overdue detection + auto-escalation
│   │   └── decision_agent.py    # Urgency scoring + workload analysis
│   ├── routes/
│   │   ├── meeting_routes.py    # POST /process-meeting, POST /escalate
│   │   └── task_routes.py       # GET /tasks, PUT /update-task-status, GET /logs, GET /analytics
│   └── utils/
│       └── helpers.py           # Shared utility functions
└── frontend/
    ├── index.html
    ├── style.css
    └── script.js
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/health | Health check |
| POST | /api/process-meeting | Extract tasks from meeting text |
| GET | /api/tasks | List all tasks (filterable) |
| GET | /api/tasks/{id} | Task detail |
| PUT | /api/update-task-status | Update task status |
| GET | /api/logs | Audit log entries |
| GET | /api/analytics | KPI analytics |
| GET | /api/workload | Owner workload |
| POST | /api/escalate | Manual escalation sweep |

## Multi-Agent Architecture

- **AI Extraction Agent** — Gemini-powered, extracts task/owner/deadline/priority from raw text
- **Escalation Agent** — Sweeps for overdue tasks, marks them, triggers reassignment suggestions
- **Decision Agent** — Computes urgency scores, workload analysis, SLA compliance
- **Audit Agent** — Immutable event log for every system action"# Meeting-OS" 
"# Meeting-OS" 
