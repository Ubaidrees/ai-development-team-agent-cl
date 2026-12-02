# How to Run This Project Locally
Notes by Muhammad Ubaid Idrees

## Backend (FastAPI, Python)
1. Open a terminal in the `backend/` folder.
2. Copy `.env.example` to `.env` and fill in your own API keys.
3. Install the packages: `uv sync` (the project uses uv, see
   `pyproject.toml` and `uv.lock`).
4. Start the server: `uv run uvicorn main:app --reload`
5. The API is now at http://127.0.0.1:8000 and the docs at
   http://127.0.0.1:8000/docs

## Frontend (Next.js)
1. Open a second terminal in the `frontend/` folder.
2. Copy `.env.example` to `.env.local` and set the backend URL.
3. Install packages: `npm install`
4. Start the app: `npm run dev`
5. Open http://localhost:3000 in the browser.

## Try it
Type a small program idea in the chat, for example "a program that
makes a monthly expense table", and watch the agents plan, write and
review the code.
