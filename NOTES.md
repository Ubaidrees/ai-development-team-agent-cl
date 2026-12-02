# My Study Notes - AI Development Team Agent
Notes by Muhammad Ubaid Idrees, Python for AI course (Ashri Tech, NASTP)

## What this project does
You describe a Python program in plain words. A team of AI agents then
builds it for you: one agent plans, one writes the code, one reviews it.
You can watch the progress live, see the files, and download the finished
project as a zip.

## Folder map
- `frontend/` - Next.js app. The chat page where the user types the idea.
  API routes live in `frontend/src/app/api/team/` (chat, run status,
  download).
- `backend/` - FastAPI app in Python.
  - `backend/main.py` - starts the server
  - `backend/modules/ai_team/graph.py` - the agent flow (LangGraph)
  - `backend/modules/ai_team/service.py` - runs the team step by step
  - `backend/modules/ai_team/tools.py` - tools the agents can use
  - `backend/modules/ai_team/router.py` and `schema.py` - API and data shapes
  - `backend/core/` - database (Postgres) and MCP helpers

## The agent flow
1. The user sends a program idea from the frontend chat.
2. The Planner agent breaks the idea into small tasks.
3. The Developer agent writes the code files.
4. The Reviewer agent checks the code and asks for fixes if needed.
5. The finished files are shown in the run view and can be downloaded.

## What I learned from studying it
- An agent team is just normal code calling an LLM in a fixed order,
  with a clear job for each step.
- The graph file is the heart: it decides which agent runs next.
- Frontend and backend are separate apps that talk over HTTP.
