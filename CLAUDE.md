# Rules for Claude in this repo

- Never create or edit files in core/ or tests/. Rohit writes those. You may read them,
  explain them, review them, and list bugs or missing test cases, but do not write the fix.
- app/ may only call core via generate, grade, update_state, pick_next (see core/types.py).
- Never ask for, print, or store passwords or API keys. Keys live in .env, which Rohit creates.
- Never commit anything in materials/ (class slides/exams).
- After scaffolding, add a row per file to docs/OWNERSHIP.md.
