# Forward Deployed Engineer Lab

Companion lab for *Forward Deployed AI Engineering* (third edition): interview prep, case studies, system design, and Claude for forward deployed engineering. By AI Engineering Insider.

<img width="1241" height="1754" alt="FDE-v3-combined-1-16_page-0001" src="https://github.com/user-attachments/assets/5a493551-852b-4122-8509-eba77fadb5a6" />

Guide Link: https://shop.beacons.ai/aiengineeringinsider/9e9d6725-9511-41a2-afd8-9b07d6e307a4

Source: https://github.com/aiengineeringinsider/forward-deployed-engineer-lab

This lab replaces the older `fde-2026-companion` repository. It has everything that the book tells you to build, in a form that you can run.

```bash
git clone https://github.com/aiengineeringinsider/forward-deployed-engineer-lab.git
cd forward-deployed-engineer-lab
pip install -r requirements.txt
pytest                       # drills fail (they are exercises); mocks pass (they are solutions)
```

## What's here

| Path | What it is |
|---|---|
| `drills/` | Coding drills as failing pytest suites. Five written, fifteen specified. Each docstring states the brute / optimal / production tiers. |
| `mocks/` | Worked solutions to Mocks 19A, 19B, 19C (Chapter 13), with the tests that prove them — including the edge cases interviewers actually probe. |
| `eval-harness/` | A production eval loop small enough to read in one sitting: golden set → scorers → sliced report → regression gate. Runs out of the box. |
| `templates/` | All 14 artifacts from Appendix F as editable Markdown. |
| `capacity/` | `fde_capacity_model.xlsx` — live-formula models from Appendix C for GPU sizing, query cost, voice latency, self-host break-even and business value. `build_model.py` regenerates the workbook; see `capacity/README.md` for what each sheet answers. |
| `market-data.md` | The volatile half of Chapter 2 — companies, posted ranges, and the method for re-running the search yourself. Last verified 2026-05-06; re-verified quarterly. |
| `claude-fde/` | Exercises for Part VI, Claude for Forward Deployed Engineering (Chapters 39–44), and the Claude FDE checklists from Appendix J. |
| `fde-system-rag/` | The complete reference implementation dissected in **Chapter 11**: FastAPI + LangGraph + pgvector + Next.js, hybrid retrieval, a ten-layer guardrail stack, long-term memory and NDJSON streaming. `docker-compose up --build` and it runs, fully local. It keeps its own `.gitignore`. Copy `env.example` to `.env` and add your own keys. |

## Start here, depending on why you came

**Interview in two weeks.** `mocks/` first — read the solutions, then delete them and rewrite
from the tests. Then `templates/14-reverse-interview-questions.md`.

**Interview in two months.** `drills/` daily, out loud, one per morning. `eval-harness/` on a
weekend — being able to say "here is the eval harness I built" is worth more in an FDE loop
than another twenty LeetCode problems.

**Preparing for a Claude FDE role.** `claude-fde/`, one chapter folder at a time, with Part VI of the book open.

**Already in the job.** `templates/` and `capacity/`. The spreadsheet is designed to be filled
in live on a customer call.

**Building the portfolio project.** `fde-system-rag/`, with Chapter 11 open beside it. The
chapter includes an honest audit of what in that codebase is production-shaped and what is
not — the defect list is deliberate, and fixing it is the exercise.

## The eval harness

```bash
cd eval-harness
python harness.py golden_set.jsonl --baseline baseline.json --gate 0.02
```

Reports overall and per-slice metrics, p50/p95 latency and cost per 1,000 queries, then exits
non-zero if any tracked metric dropped more than two points against baseline. That last part
is the whole point: an eval you look at is a dashboard, an eval that can block a merge is a loop.

## Contributing

Corrections welcome, especially to `market-data.md` — it is the file most likely to be wrong
by the time you read it.

`.gitignore` excludes `__pycache__/`, `.pytest_cache/`, `.venv/`, and `.DS_Store` from this
repo. `fde-system-rag/` has its own `.gitignore` for Node, Next.js build output, logs and local data.

## Licence

Code MIT. Book text is not included here and remains © AI Engineering Insider.
# forward-deployed-engineer-lab
