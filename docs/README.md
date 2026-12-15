# Interactive learning dashboard

[← Repository home](../README.md) · [Verified progress](../PROGRESS.md) · [Full Day 2 lesson](../lessons/day-002-functions.md)

The dashboard in [index.html](index.html) is a self-contained, dependency-free static web application. It contains the complete 156-day curriculum, 26 concept labs, individual daily examples and exercises, revealable answers, interview flashcards, mentor prompts, and browser-local study tracking. No external model, account, database, API key or installation is required. When online, the dashboard reads the public journey PROGRESS.md on load; a published JSON snapshot and bundled snapshot are fallbacks.

## Option 1 — Open locally now

Clone the repository, enter its root and serve the dashboard:

```bash
git clone https://github.com/Simbu06/Complete-Ai-automation.git
cd Complete-Ai-automation
python3 -m http.server 8000 --directory docs
```

Open http://localhost:8000 in your browser. Stop the local server with Ctrl+C. Alternatively, download the repository ZIP and open docs/index.html directly; browser storage and clipboard support can vary for file URLs, so a local server is preferred.

## Option 2 — Publish using GitHub Pages

1. Open repository **Settings → Pages**.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select **main** and **/docs**, then Save.
4. After GitHub reports a successful deployment, open the site URL shown in Pages settings. The expected standard project URL is https://simbu06.github.io/Complete-Ai-automation/ (check the actual URL in Settings).

The HTML source is committed; this does not itself enable Pages or prove the website is live. Markdown lessons remain accessible from GitHub regardless of Pages status.

## How to study

- Select **Resume** to jump to the first uncleared core day, or search/filter the curriculum.
- Read the day's concept and trace its example before attempting the independent exercise. Use the weekly lab when you need deeper explanation.
- Reveal the answer only after your attempt; open interview flashcards and explain the answer aloud.
- Copy the mentor prompt into an AI conversation and use the linked detailed Markdown lesson or practice handbook.
- Record actual test evidence, independent-coding score, overall score and weaknesses. Save as draft if incomplete. Mark a day passed only after its prerequisite and assessment gates are satisfied.
- Export local progress JSON periodically. Import the file on another browser/device to restore your local study record. Copy resume context into an AI conversation.

## Important boundaries

Local study state is **not** a GitHub commit, a verified assessment, or shared cross-device state. Only the official assessment history contributes to the verified counters and Resume button. The dashboard does not execute code, grade it automatically, send data to a server, or update PROGRESS.md. Continue saving real assessed sessions in notes/ and updating PROGRESS.md plus progress/core-days.md. Keep exported files private when they contain personal notes; do not enter credentials or confidential operational information.

The December 16 snapshot includes Day 1 and 2 revision passes and Day 3's 89/100 pass. The online dashboard reads newer verified records automatically; fallback status is displayed explicitly. The full Day 2 lesson and all daily practice cards are new teaching material, not historical session reports. Future assessments require actual work.

## Maintenance

Curriculum data remains embedded in index.html. The official progress loader reads linked assessment rows from the public journey PROGRESS.md; keep that table schema stable. The fallback is docs/verified-progress.json (version 1, source, sourceBlob, asOf, sessions with day, revision, path, score, extra, status and focus). Publish an updated snapshot when assessment history changes. The bundled snapshot provides offline fallback. The authoritative roadmap and handbook are Markdown. When changing a lesson, update its corresponding Markdown and dashboard data together; verify 156 consecutive core IDs, 26 weeks and valid JavaScript. Preserve historical scores. Browser-level interaction testing is recommended after deployment.
