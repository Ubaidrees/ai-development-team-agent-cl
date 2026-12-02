# How It Works, Step by Step
Written by Muhammad Ubaid Idrees in my own words.

1. **Idea in.** The user types a program idea in the chat
   (`frontend/src/app/page.tsx`). The frontend sends it to the backend
   through its API route `api/team/chat`.
2. **Run starts.** The backend creates a "run" and stores it in the
   Postgres database (`backend/core/database/postgres.py`).
3. **Planning.** The graph (`backend/modules/ai_team/graph.py`) starts
   with the Planner, which turns the idea into a task list.
4. **Coding.** The Developer agent writes the files using the tools in
   `tools.py`. Files are saved with the run.
5. **Review.** The Reviewer agent reads the code. If something is
   wrong, the run goes back to the Developer for a revision. This loop
   is the reason the graph is a graph and not a straight line.
6. **Result out.** The frontend polls the run status
   (`api/team/runs/[id]`), shows the files in the run view, and the
   user can download everything as a zip
   (`api/team/runs/[id]/download`).
