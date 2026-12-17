# Study Loop

An adaptive study app for engineering problems, built around one fast loop: **make a mistake, find out exactly which step caused it, learn that step, try again.**

> 🚧 Early planning stage. Nothing is built yet.

## The idea
Most practice tools only tell you that an answer is wrong. Study Loop figures out *which mistake* produced the wrong answer (for example, adding resistors in series when they're in parallel), teaches that one step, and then checks it with a fresh problem.

It also adjusts difficulty the way a good tutor does: it pushes with harder "trap" questions when you're doing well, and backs off with easier wins when you're struggling.

**Who it's for:** a stressed student who needs to learn a topic fast.
**First topic:** Circuits (series/parallel current).

## Planned stack
Python · FastAPI · SQLite · a web app you can install on your phone (PWA) · pytest

## Status
| Version | Goal | Target |
|---|---|---|
| v0-a | One circuits problem type, step-by-step grading, teach chain | Jan 2027 |
| v0-b | Adaptive difficulty | Jan 2027 |
| v1 | More topics, AI mistake diagnosis, stats on my own learning | Spring 2027 |

## How it's built
Built by Rohit Argulkar with AI coding assistance (Claude Code). The core logic (problem generator, grader, teach chain, adaptive engine, scheduler) and its tests are written by me. The web app scaffolding is AI-generated and reviewed by me. [docs/OWNERSHIP.md](docs/OWNERSHIP.md) lists who wrote each file.
