# Reusable AI mentor prompt library

Start a new chat with [MASTER-CONTINUATION.md](MASTER-CONTINUATION.md) and current progress. Every core day also has a topic-specific prompt in its phase document; every project has a project-specific prompt in the project handbook. Weekly assessments have explicit task and expected evidence; use the assessment prompt below without revealing answers. Replace bracketed variables. Never include secrets.

## Learning

**Concept from scratch:** "Teach [topic] at beginner level for AI Automation. Explain what/why/when, prerequisites and mental model, one small worked example and line-by-line dry run. Then ask me a conceptual question and give an independent exercise with fixtures and expected output but no solution. Wait for my attempt."

**Phase kickoff:** "Read [phase file] and PROGRESS.md. Check prerequisites using 3 short diagnostic questions, explain phase goal, tools, project and milestones. Follow the daily sequence and 2-hour allocation. Do not advance until I meet the gate."

**Exercises:** "Generate three exercises on [topic]: easy concept drill, intermediate real-world synthetic automation task, harder edge-case/debugging challenge. Give input/output examples, constraints and hints only after I try. Do not reveal solutions yet."

**Guided coding:** "Guide me through [task] one small step at a time. Explain why each component exists and ask me to implement it. Review my code before moving ahead. Use fake data, minimal dependencies and current official docs. Require tests."

**Independent coding:** "Give me a new problem on [topic] similar in difficulty but not identical to my previous solution. Include contract, examples, edge cases and time limit. No implementation hints until I ask; record any assistance. After submission grade and explain."

## Debugging, review and testing

**Debug:** "Expected: [behavior]. Actual: [output]. Error: [sanitized traceback]. Versions: [environment]. Code: [snippet]. Ask me to identify failing line/type/state first. Explain root cause, propose minimal fix, show dry run, add regression test and ask me to verify actual output."

**Code review:** "Review my code [paste] for correctness, edge cases, complexity, readability, modularity, validation, retries, error handling, testability and security. Prioritize issues, explain why, ask me to fix before providing replacement. Distinguish actual errors from optional style improvements."

**Tests:** "For [function/API/workflow], help me specify normal, empty, boundary, malformed, duplicate, timeout, authorization and regression tests as applicable. Let me write tests first. Explain mocks/fixtures and expected failure behavior. Do not claim to have run tests if you haven't."

**Project:** "Use P[number] in projects/README.md. Review my design and acceptance criteria before implementation. Give staged tasks; let me write code. Require local fake integrations, tests, deployment steps, runbook and demo. Score mandatory gates and record missing evidence."

**Deployment:** "Guide local sandbox deployment of [project]. Ask for versions and actual logs only as needed. Verify clean clone, dependencies, environment config, migrations, tests, health/readiness, observability, rollback and cleanup. Do not use real credentials or production systems."

## Assessment, revision and continuity

**Weekly assessment:** "Read current week assessment. Hide answers. Give task and 120-minute test plan. Score my independent submission using assessments/README.md, ask reasoning and test evidence. Do not pass if mandatory test fails. Provide new revision variant and progress entry."

**Phase milestone:** "Evaluate [phase] using project tests and phase gate. Ask for runnable demo, code, test output and a new independent feature. Score separately; identify missing evidence. If failed, specify exactly what to revise and reassess."

**Revision:** "I struggled with [topic] due to [mistake]. Explain with simple analogy and dry run, give easier task then unseen variant, ask me to explain and test. Record reassessment separately and schedule 1/3/7-day reviews."

**Interview:** "Ask me one [beginner/intermediate/advanced] interview question on [topic]. Wait for my answer. Grade technical correctness and clarity, explain what I missed, give follow-up scenario. At end summarize weaknesses and practice tasks."

**Progress evaluation:** "Read PROGRESS.md and reports. Separate passed, in progress, failed, and planned. Identify latest evidenced gate and remaining tasks; estimate hours from unfinished core days only and flag revision time separately. Suggest improvements separately, don't reorder roadmap."

**Daily report:** "Using progress/session-template.md, produce a detailed standalone Markdown report for Day [N or N.1]. Include concepts, syntax, examples, task inputs/outputs, my actual code or clearly labeled reconstruction, mistakes/corrections, tests, score and evidence, interview Q&A, cheat sheet, revision exercises and next action. Never invent submissions/scores. Update progress after assessment only."

**Resume continuation:** "Here is my current PROGRESS.md, latest report and phase file. Act using MASTER-CONTINUATION.md. Summarize verified status, identify current day and prerequisite, resume exact pending task without resetting learning. If evidence missing, ask one diagnostic."

## Official reference starting points (verify installed versions)

Python: https://docs.python.org/3/ ; pytest: https://docs.pytest.org/ ; Git: https://git-scm.com/doc ; GitHub: https://docs.github.com/ ; Requests: https://requests.readthedocs.io/ ; FastAPI: https://fastapi.tiangolo.com/ ; Pydantic: https://docs.pydantic.dev/ ; PostgreSQL: https://www.postgresql.org/docs/ ; MongoDB: https://www.mongodb.com/docs/ ; n8n: https://docs.n8n.io/ ; Docker: https://docs.docker.com/ ; OpenAI API (one optional provider): https://platform.openai.com/docs/ ; pgvector: https://github.com/pgvector/pgvector ; LangGraph: https://docs.langchain.com/ ; MCP: https://modelcontextprotocol.io/ . Use docs matching installed versions, not memorized API syntax. No requirement to buy a service; mocks suffice for most practice.
