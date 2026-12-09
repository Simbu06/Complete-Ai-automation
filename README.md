# Complete AI Automation Engineer Journey

A permanent, portable, assessment-driven learning curriculum from Day 1 through Day 156, designed for an IT/process operations learner transitioning to AI automation engineering. Use this repository as the source of truth for the roadmap, session history, practice, projects, interviews and AI mentorship. No access to the original ChatGPT conversation is required to use the documented curriculum.

**Goal:** independently design, implement, test, deploy, troubleshoot and maintain practical AI automation workflows, and explain them confidently in interviews. Target: six months, around June 2027, 2 hours per core day, aspirational CTC above INR 4 LPA (not a guarantee).

## Start here / resume in a new conversation

1. Read [PROGRESS.md](PROGRESS.md) for the latest evidenced session and exact next topic.
2. Open the relevant [phase file](#complete-roadmap).
3. Copy [Master Continuation Prompt](prompts/MASTER-CONTINUATION.md) into any AI assistant. Attach/paste PROGRESS.md, the current phase section, latest session report and relevant project/assessment section if the assistant cannot read GitHub. Do not assume a URL gives an assistant access.
4. Study and code independently, record assessment evidence and update the [core day tracker](progress/core-days.md).
5. Save each assessed day as a separate Markdown report using [session template](progress/session-template.md).

**Baseline (9 Dec 2026):** Day 1 assessed 65/100; Day 1.1 revision passed 97/100, quiz 6/6; Day 2 Functions and Modular Programming in progress. The original scores are preserved in the historical reports. See PROGRESS.md for latest status.

## Complete roadmap

| Phase | Weeks | Core days | Hours | Focus and milestone |
| --- | --- | --- | ---: | --- |
| [1 — Python and software foundations](roadmap/phase-1.md) | 1–4 | 1–24 | 48 | Python collections/functions/OOP, JSON/CSV/files, logs, Git, testing, DSA; P1 monitoring |
| [2 — Backend and traditional automation](roadmap/phase-2.md) | 5–8 | 25–48 | 48 | REST/auth, webhooks/pagination/retries, FastAPI/Pydantic, SQL/MongoDB/indexes, n8n, Docker; P2 incidents |
| [3 — GenAI and LLM automation](roadmap/phase-3.md) | 9–12 | 49–72 | 48 | LLM fundamentals, prompts, APIs/structured JSON/tools, token cost, validation, n8n AI; P3 support |
| [4 — RAG and knowledge systems](roadmap/phase-4.md) | 13–16 | 73–96 | 48 | embeddings, vector search, chunking/pgvector, grounded answers/evaluation; P4 knowledge assistant |
| [5 — Agents and advanced automation](roadmap/phase-5.md) | 17–20 | 97–120 | 48 | LangGraph, tools/state, MCP, human approval/security/guardrails |
| [6 — Production, portfolio and job preparation](roadmap/phase-6.md) | 21–26 | 121–156 | 72 | async, deployment/monitoring, P5 operations agent, cloud/portfolio, design/interviews/applications |
| **Total** | **26** | **156** | **312** | **Final readiness assessment Day 156** |

Each phase has day-specific learning goals, practical tasks, checklists, prerequisites, AI mentor prompts, weekly assessment and expected evidence, beginner/intermediate/advanced interview Q&A and revision instructions. Weekly cadence: six 120-minute core sessions and one flexible buffer day. Ordinary session: 25m concepts, 30m guided coding, 45m independent coding, 20m tests/explanation/notes. Assessment session: 15m design, 65m independent task, 25m tests, 15m explanation (mock interview variations noted in phase). Buffer days, historical Day 1.1 and additional revisions are extra time if studied; do not compress mastery to force a calendar date. Core learning day numbers are stable; missed dates do not advance them.

## Project sequence

See [full project handbook](projects/README.md) for requirements, architecture diagrams, sample input/output, implementation steps, technology choices, acceptance tests, debugging, deployment, portfolio artifacts and ready-to-use mentor prompts.

| ID | Project | Level | Milestone |
| --- | --- | --- | --- |
| P1 | Multi-server monitoring and reporting | Beginner | Day 24 |
| P2 | Automated incident management | Intermediate | Day 48 |
| P3 | AI customer support / intelligent email | Intermediate | Day 72 |
| P4 | RAG knowledge assistant | Intermediate–advanced | Day 96 |
| P5 | AI Operations Engineer Agent / complete AI automation platform | Advanced capstone | Day 138; polish through Day 156 |

Use synthetic operational incidents; no access to real employer/customer records or production systems required. Local fake providers first; optional API/cloud only with cost and permission controls.

## Repository layout

```text
Complete-Ai-automation/
├── README.md
├── PROGRESS.md
├── roadmap/
│   ├── phase-1.md
│   ├── phase-2.md
│   ├── phase-3.md
│   ├── phase-4.md
│   ├── phase-5.md
│   └── phase-6.md
├── notes/
│   ├── day-01-python-for-automation.md
│   └── day-01-1-python-revision.md
├── projects/
│   └── README.md
├── assessments/
│   └── README.md
├── interview/
│   └── README.md
├── prompts/
│   ├── MASTER-CONTINUATION.md
│   └── README.md
└── progress/
    ├── core-days.md
    ├── session-template.md
    └── CHANGELOG-TEMPLATE.md
```

| Resource | How to use |
| --- | --- |
| [Day 1 report](notes/day-01-python-for-automation.md) | Original assessment topics, examples, corrections, practice and interview Q&A |
| [Day 1.1 report](notes/day-01-1-python-revision.md) | Nested dictionary revision, API extraction, tests and passed assessment |
| [Assessment handbook](assessments/README.md) | Weekly and phase rubrics, practical Q&A, gate rules, final readiness |
| [Interview handbook](interview/README.md) | Technical/scenario questions, mocks, resume, portfolio and application prep |
| [AI prompt library](prompts/README.md) | Learn, practice, build, debug, review, assess, interview and resume |
| [Master Continuation Prompt](prompts/MASTER-CONTINUATION.md) | Portable mentor role, curriculum, progress, teaching and safety rules |
| [Progress tracker](PROGRESS.md) | Verified completion, weak areas, current task, milestone and job tracker |
| [156-day tracker](progress/core-days.md) | All core day titles and evidence statuses |
| [Daily report template](progress/session-template.md) | Save standalone assessed sessions for revision and interviews |
| [Change log](progress/CHANGELOG-TEMPLATE.md) | Propose/document changes without losing original roadmap |

## Mentoring and assessment philosophy

Learn fundamentals first. Understand before memorizing. Try tasks before receiving solutions. Use small examples, dry runs, explicit input/output and incremental hints. Test edge cases and explain design choices independently. Each week has an assessment; each phase has a mastery gate. Proposed pass >=80/100, independent coding >=14/20 and mandatory correctness/safety tests passed. No automatic progression on time alone. Preserve original scores and revision history. If unable to run tests, request actual local output, never fabricate. Final readiness is assessed separately. Reassess weak topics with unseen variations and spaced revision after 1, 3 and 7 days.

## Provenance and decisions

The original Dec 8 2026 conversation initially proposed a 90-day plan with 12 weeks and six phases: Python foundations, APIs/backend/workflows, GenAI, RAG, agents, production/job prep. Projects included server monitoring, business workflow, intelligent email, knowledge assistant, IT ops agent and complete platform. Its initial seven-day cadence was Sun concept, Mon guided coding, Tue independent coding, Wed real-world task, Thu revision/interview, Fri project, Sat assessment.

The later revised plan superseded that duration with six months, 26 weeks and about 312 hours. It grouped subjects by month; the recovered weekly mapping is preserved in this repository. The earlier GitHub [roadmap](https://github.com/Simbu06/ai-automation-engineer-journey/blob/main/ROADMAP.md) explicitly described a working sequence that evolves based on assessments. The [old progress record](https://github.com/Simbu06/ai-automation-engineer-journey/blob/main/PROGRESS.md) and two session reports are the baseline for actual results. The revised plan's original scope excludes advanced ML mathematics, TensorFlow/PyTorch, training models and Kubernetes initially.

**Not a verbatim historical transcript:** full original conversation and exact future day-by-day instructions were not recoverable. Day 1/1.1 reports were copied as-is and contain their own reconstruction notices; Day 2 title/status and topics were recovered, but precise unfinished exercise/submission was not. No future daily lessons, project specs, pass thresholds, assessment questions or metrics are represented as already assigned historically. They are proposed detailed expansions of the recovered sequence. Six core days/week rather than seven aligns 26 x 6 x 2 = 312h, retaining flexible buffer/recovery. The complete platform and revised IT ops agent are combined into the capstone instead of adding an unconfirmed mandatory sixth project. Actual time may increase due to revision and dense weeks (especially W8); use buffer days and mastery gates rather than skip learning.

**Suggested improvements, separate from core:** explicit idempotency, structured validation, prompt-injection testing, cost budgets, human approval, evaluation, observability, secret hygiene, CI and rollback embedded as engineering practice within original topics; optional durable queue, OpenTelemetry, infrastructure-as-code, deeper RBAC, load testing, browser automation and more cloud depth after core milestones. These are proposed enhancements, not claims about the original plan. Review and approve significant scope changes in the change log.

## Keep it current

Commit actual assessed session reports and update progress after each session. Preserve history. This repository is public: use synthetic data, redact identifiers and keep sensitive logs, credentials and personal job application details private. Existing scheduled sync for the older journey repository was not changed; configure a new target explicitly if desired. This repository is a learning guide, not yet an implementation of the projects or evidence of future completion.

