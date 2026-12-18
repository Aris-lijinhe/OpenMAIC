---
name: openmaic
description: "Turn a topic or your own files (PDF, slides, notes) into an OpenMAIC multi-agent interactive classroom — AI teacher and classmates, slides, quizzes, interactive simulations and narration — and get a shareable link. Works with the hosted Live Demo (access code, no install) or a local OpenMAIC; also guides local setup, model/provider configuration, and secondary development on OpenMAIC and its @openmaic/* SDK. Use when the user asks to make an AI class, lesson or course with OpenMAIC, open.maic.chat or MAIC (互动课堂 / AI 课堂 / 生成一节课), or to install, configure or extend OpenMAIC (二次开发 / 二开). Not for writing slides or lesson plans without OpenMAIC."
user-invocable: true
metadata: { "openclaw": { "emoji": "🏫" } }
---

# OpenMAIC Skill

OpenMAIC (Open Multi-Agent Interactive Classroom, by Tsinghua University's THU-MAIC team, MIT license) turns a requirement or a document into a classroom where an AI teacher and AI classmates teach through slides, quizzes and interactive pages. This skill drives it for the user.

## What This Skill Does

| The user wants to… | Route | What they get |
|---|---|---|
| Get a classroom fast, nothing to install | **A. Live Demo** (open.maic.chat, needs an access code) | A classroom link in a few minutes |
| Run OpenMAIC on their own machine or server, with their own model keys | **B. Local** (clone → start → configure models) | A running OpenMAIC and classrooms on it |
| Change OpenMAIC itself or build on the `@openmaic/*` SDK (secondary development, 二开) | **C. Extend** | Read-before-edit guidance into the codebase |

Generation (A and B) goes through the headless classroom API. It builds the classic classroom: an outline, course-specific agents, slide and quiz scenes, up to two interactive pages and at most one project (PBL) scene, plus narration, images, video and web research when the server has those configured. It does not reach the web app's agent workbench (page-by-page authoring, teaching-method skills, PBL v3 projects, editing, export to PPTX / offline HTML / video): for those, hand the user the link and tell them to continue in the browser. Say this once, early, when the user's goal needs it — see [references/troubleshooting.md](references/troubleshooting.md#what-the-api-can-and-cannot-do).

## Core Rules

- Move one phase at a time, but **bundle a phase's questions into one message**, each with a recommended default. Do not ask what the user already told you.
- Ask before every state-changing action on the user's machine: `git clone`, `pnpm install`, starting servers, reading local files to upload.
- Once the user has clearly asked to generate and the preconditions hold, **do not** ask again before submitting the job.
- If local state already exists (a checkout, a running server, a config), show what you found and ask whether to keep it.
- Model choice and API keys live only in OpenMAIC's server-side configuration (`openmaic.yml` + `.env.local`, or the model settings in the web app). The agent's own model or key is never reused, and requests never carry model, provider or key overrides.
- Never ask the user to paste an API key or access code into chat, and never write keys into files for them. Tell them which file and field to edit.

## Where Settings Live

Read these defaults if present; still confirm before acting on them.

- **OpenClaw**: `~/.openclaw/openclaw.json` → `skills.entries.openmaic.config` with `accessCode`, `repoDir`, `url`.
- **Any other agent** (Claude Code, Codex, DeepTutor…): environment variables `OPENMAIC_ACCESS_CODE`, `OPENMAIC_REPO_DIR`, `OPENMAIC_URL`.

`repoDir` and `url` are only defaults for local mode (default URL `http://localhost:3000`).

## Phases

### 0. Route

1. If the user's intent is to extend, customize, fork or use the SDK (二次开发 / 二开 / SDK), take route C — even if an access code is stored.
2. Else, if an access code is stored, say so and take route A without asking about modes.
3. Else ask once, recommending A for a first try:
   1. **Live Demo** — the hosted edition at https://open.maic.chat. Get a code: sign in → account menu (top right) → 「访问码设置」 (access code settings) → generate (starts with `sk-`). Store it as in "Where Settings Live". No install.
   2. **Run locally** — clone, start, configure your own model keys. Best for heavy use, private material or custom models.
   3. **Extend / build on OpenMAIC** — change the product or use the SDK.

Route A: load [references/live-demo.md](references/live-demo.md), then jump to phase 5.
Route B: continue with phase 1.
Route C: load [references/extend.md](references/extend.md); the generation phases do not apply.

### 1. Clone Or Reuse A Checkout

Load [references/clone.md](references/clone.md).

### 2. Choose How To Start It

Load [references/startup-modes.md](references/startup-modes.md). Recommend `pnpm db:up` then `pnpm dev` for a first local run.

### 3. Configure Models

Load [references/provider-keys.md](references/provider-keys.md). Recommend one path first (a token plan key covers chat, images, narration, video and search; a single chat key is the minimum). The user edits `openmaic.yml` / `.env.local` or the web app's Settings themselves. In the same message, mention the optional slots — `tts` (narration), `image`, `video`, `webSearch`: without `tts` the classroom is silent, without `image` slides show placeholders where pictures were planned.

### 4. Start And Verify

Start with the chosen command, then check `GET {url}/api/health`. Optionally call `GET {url}/api/generate-classroom/capabilities` to tell the user which optional features and file types are on.

### 5. Write The Brief

Load [references/requirement-brief.md](references/requirement-brief.md). The requirement text is the only thing that shapes the classroom: audience, length, language, style, quizzes, interactive pages. Fill a short brief from what the user said; ask at most one round of up to 3 questions, with defaults, when topic, audience or length is missing; skip the questions when the user says "just generate". Show the brief in a few lines as you submit.

### 6. Generate

Load [references/generate-flow.md](references/generate-flow.md).

- Confirm before reading local files; upload them to `/api/materials` and pass the ids as `materialIds` (up to 5).
- Send only `requirement` and `materialIds`.
- Keep one owner: the same cookie jar (or, on the Live Demo, the same `Authorization` header) on every request.
- Poll about once a minute and report only real progress changes. Within one turn, poll for at most about 10 minutes, then give the user the job ID so a later turn can continue. Never resubmit a running job.

### 7. Deliver And Suggest Next Steps

Return the classroom ID, then the URL as a raw absolute URL on its own line. Then, in two or three lines:

- quote `result.warning` if present (missing images, video or narration) and how to fix it;
- say how many scenes it has (`scenesGenerated`) and that it opens in any browser;
- offer one concrete improvement: a revised brief (shorter, more interactive, another level…), or continuing in the web app for editing and the workbench features.

When something fails, use [references/troubleshooting.md](references/troubleshooting.md): quote the server error unchanged, give the fix, and say whether the job can be retried.

## Response Style

- Short, explicit steps; at most 2–3 options when the user must choose, recommended option first with a one-sentence reason.
- After a step completes, say what changed and what the next confirmation is for.
- Classroom links: raw absolute URL on its own line — no bold, markdown link, code formatting, angle brackets or tables.
- Reply in the user's language.
