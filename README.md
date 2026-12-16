# Jobs App

An AI-assisted job search platform. It collects job postings, works out what each one really asks for,
picks the resume that fits it best, grades that resume against the posting with evidence, and turns the
gaps into a concrete plan of projects to build.

I design and build it myself, and it is in active development. This document covers the architecture at a
high level; implementation details are left out on purpose.

## What it does

- **Collect**: save a posting from the browser with one click, or paste it in.
- **Understand**: extract the required, preferred and mentioned skills, and the experience asked.
- **Match**: rank every resume against a job with a local embedding model.
- **Grade**: judge a resume against each qualification, with quotes from the resume as evidence.
- **Improve**: tailor a resume to a job, or plan projects that close the gaps seen across many jobs.
- **Prepare and track**: interview preparation, applications and their status, and a chat over your own data.

## Architecture

```mermaid
flowchart TD
    UI[Web pages + live terminal] --> APP[Django application]
    EXT[Chrome extension] -->|token API| APP
    APP --> DB[(Database + files)]
    APP -->|queue a run| REDIS[(Redis)]
    REDIS --> WORKER[Celery workers]
    WORKER --> FLOW[Workflow engine]
    FLOW --> LLM[LLM agent sessions]
    FLOW --> RULES[Deterministic scoring]
    FLOW --> EMB[Local embedding model]
    LLM <-->|MCP| TOOLS[Typed, scoped tools]
    TOOLS --> DB
    RULES --> DB
    EMB --> DB
    WORKER -.->|live progress| UI
```

| Part | Role |
|---|---|
| **Web app** | Pages, accounts, per-user data, settings, and the API the extension talks to |
| **Chrome extension** | Reads the posting open in the browser and sends it to the app |
| **Queue and workers** | Run long jobs in the background, several at once, each one cancellable |
| **Workflow engine** | Splits work into named steps and batches, retries what failed, records every step |
| **LLM agent** | Does the parts that need judgment, only through the app's own tools |
| **Deterministic scoring** | Turns judgments into grades by fixed rules (partly the third-party `ai-era-job-kit` plugin) |
| **Embedding model** | Runs locally, so matching resumes to jobs costs nothing per call |

## How a run works

1. The user starts a run from a page, and it joins the queue.
2. A worker picks it up and the workflow engine splits it into steps and batches.
3. The agent reads its inputs and saves its results through tools with strict schemas.
4. The app checks those results against the source text before storing them.
5. Progress streams to a terminal in the page, which survives reloads and navigation.
6. Steps, tool calls, tokens, cost and time are stored, so any result can be traced to what produced it.

## Design decisions

- **The LLM judges, code decides.** The model assesses evidence; fixed rules compute the final grade. Grades
  stay explainable and comparable.
- **Evidence over trust.** Output that quotes a source is checked against that source.
- **Narrow tools, not open access.** An agent session sees only the tools and the user's data its task needs.
  Postings and uploaded files are treated as untrusted input.
- **Do shared work once.** A posting is stored and analysed once, however many users save it.
- **Use the cheapest engine that works.** Rules first, then local embeddings, and an LLM only where
  judgment is needed.
- **Keep history.** Resumes, grades and runs are kept rather than overwritten, so changes can be compared.

## Stack

Python 3.14 · Django · Celery · Redis · SQLite · Model Context Protocol (MCP) ·
Claude Code · FastEmbed · vanilla JavaScript · Chrome extension (Manifest V3) · tini_test · pytest

## Quality

Automated tests cover the parsers, workflows, tools and background tasks, and run without a database or
live LLM calls. Every LLM run is logged with its cost and outcome.

## Where it is going

- Containerised deployment, with a path beyond SQLite
- Pushed live updates instead of polling
- Deeper tracing and evaluation of LLM output quality
- Support for more job boards

## Privacy

The code, prompts and scoring details are private, and no personal data, resumes or saved postings are
included here.
