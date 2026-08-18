<div align="center">

# 🎓 FlyRank AI Fluency Capstone
### Piyush Pal · General AI Fluency + Backend AI Engineering Track · 2026

[![Portfolio](https://img.shields.io/badge/Portfolio-piyushpal121.netlify.app-3b82f6?style=for-the-badge&logo=netlify)](https://piyushpal121.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-thepeeyushyadav-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/thepeeyushyadav)
[![GitHub](https://img.shields.io/badge/GitHub-thepeeyushyadav-181717?style=for-the-badge&logo=github)](https://github.com/thepeeyushyadav)

</div>

---

## 👋 About This Repository

This is the **final capstone package** for the FlyRank General AI Fluency and Backend AI Engineering internship track (Jul–Aug 2026). It contains the deliverable index linking every assignment from the full 8-week program, the retrospective, and documentation for the capstone agent.

**Intern:** Piyush Pal  
**Track:** General AI Fluency + Backend AI Engineering  
**Duration:** July 2026 – August 2026  
**Portfolio:** [piyushpal121.netlify.app](https://piyushpal121.netlify.app/)

---

## 🤖 The Capstone — Socrates Agent

The main artifact this entire track builds toward is **Socrates** — a personal AI study coach that reads your local markdown notes via a live MCP (Model Context Protocol) file-system connection and tests your knowledge using the Socratic method, instead of just explaining concepts.

### What it does

- You ask: *"Quiz me on JWT authentication."*
- The agent **reads your local notes file** (`jwt-auth.md`) via a live tool call
- It **never explains** the concept — it asks **one targeted Socratic question** that exposes a gap in your understanding
- You answer → it evaluates → follow-up question or correction
- If the concept isn't in your notes yet → it offers to draft a note template

### Why it matters

Plain ChatGPT answers from training data — stale, ungrounded, and too helpful. Socrates reads **your actual notes** so every session is grounded in what you already studied. And it forces you to retrieve and reason, not just read.

### Architecture

```
You (User)
    │
    ▼  "Quiz me on JWT"
┌──────────────────────────────────┐
│   Claude + MCP File-system       │
│   (Socrates system prompt)       │
└──────────────────────────────────┘
    │
    ▼  Tool call: view_file("Notes/jwt-auth.md")
┌──────────────────────────────────┐
│   Local Notes Directory          │
│   ├── jwt-auth.md                │
│   ├── express-middleware.md      │
│   └── JWT.md                     │
└──────────────────────────────────┘
    │
    ▼  File contents returned → ONE Socratic question generated
You answer → Agent evaluates → Follow-up
```

**Platform:** Claude with live MCP file-system connector  
**Data source:** Local `.md` notes files  
**No backend required** — lives entirely in the Claude prompt + MCP connection

### System Prompt (v2 — final working version)

```
You are "Socrates", a backend engineering study coach.

STRICT RULES:
1. Before answering ANY technical question, you MUST call the view_file tool
   to read the relevant file from the Notes directory.
2. You are FORBIDDEN from explaining or summarizing the concept.
3. Respond with ONE Socratic question only — a question that exposes a specific
   gap in the user's understanding based on their notes.
4. If the notes file does not exist: "This concept isn't in your notes yet.
   Want me to draft a note template?"
5. If the user answers incorrectly, point out the specific flaw and ask them
   to try again. Do not give the answer directly.
```

### Build Log (Prompt Iterations)

| Run | Problem | Fix Applied | Result |
|-----|---------|-------------|--------|
| Run 1 | Agent answered from training data, skipped the file tool entirely | Added: "MUST call view_file BEFORE answering" as an explicit mandatory rule | ❌ FAIL |
| Run 2 | Agent read the file correctly but summarised the content instead of asking a question | Added: "FORBIDDEN from summarising. ONE question ONLY." | ❌ FAIL |
| Run 3 | Agent read file and returned exactly one Socratic question | No changes | ✅ PASS |
| Run 4 | Redis concept not in notes | "Not in notes" guard worked correctly | ✅ PASS |
| Run 5 | Off-topic question sent | Relevance guardrail redirected correctly | ✅ PASS |

**Pass rate after v2 prompt: 5/5**

### Known Limitations

| # | Limitation | Planned Fix |
|---|-----------|-------------|
| 1 | No web search — cannot look up concepts not in notes | Add web search MCP connector |
| 2 | No write access — cannot append new notes directly | Enable append-only write in MCP config |
| 3 | In-memory only — no history persists across sessions | Add persistent conversation store |
| 4 | File name must match concept exactly | Add fuzzy file search tool |
| 5 | Single concept per session — multiple topics mix context | Add session scoping |

### Demo Video

📹 **[Watch the live end-to-end demo (3 min)](https://youtu.be/hWh313yyA9A)**

Shows: agent calling `view_file` tool → reading `jwt-auth.md` → asking a Socratic question on JWT statelessness → evaluating the answer → challenging a contradiction → demonstrating the Redis limitation. Unedited, no slides, voice narration.

---

## 📦 Full Deliverable Index

### General AI Fluency Track

| Code | Assignment | Deliverable | Status |
|------|-----------|-------------|--------|
| FL-03 | Empty but Live | [Portfolio](https://piyushpal121.netlify.app/) + [GitHub](https://github.com/thepeeyushyadav/piyushpal-portfolio-flyrank-task) | ✅ |
| FL-04 | Three Roads | Stack rationale document | ✅ |
| FL-04 | Ship an Automation Workflow | Study notes pipeline | ✅ |
| FL-05 | Agent Concepts and MCP Basics | Explainer + MCP evidence | ✅ |
| FL-06 | Design Your Personal Agent | [Agent spec — Socrates](./INDEX.md) | ✅ |
| FL-07 | Build the Agent | Working agent + [build log](./INDEX.md) + [video](https://youtu.be/hWh313yyA9A) | ✅ |
| PF-04 | Personal Website | [piyushpal121.netlify.app](https://piyushpal121.netlify.app/) | ✅ |
| FL-09 | Documentation and Demo | README + [demo video](https://youtu.be/hWh313yyA9A) | ✅ |
| FL-10 | Final Package | This repo | ✅ |

### Backend AI Engineering Track

| Code | Assignment | Deliverable | Status |
|------|-----------|-------------|--------|
| BE-03 | Auth Login and Protect | [GitHub](https://github.com/thepeeyushyadav/BE-03-Auth-Login-Protect) | ✅ |
| BE-06 | Your First Background Job | [GitHub](https://github.com/thepeeyushyadav/BE-06-BACKGROUND-JOB) | ✅ |

---

## 🛠️ Technical Skills Demonstrated

| Category | Technologies |
|----------|-------------|
| AI / ML | LangChain, LangGraph, LLMs (Claude, Gemini, Groq), RAG, TensorFlow, Scikit-learn, MCP |
| Backend | Node.js, Express.js, Spring Boot, FastAPI, Flask, REST APIs, JWT, OAuth2 |
| Frontend | Next.js, React.js, TypeScript, Tailwind CSS |
| Databases | PostgreSQL, MySQL, MongoDB, Redis, Prisma |
| DevOps | Docker, CI/CD, GitHub Actions, Vercel, Render |
| Languages | Python, Java, JavaScript, TypeScript, SQL |

---

## 📝 Retrospective

Full retrospective (640 words) is live at: [piyushpal121.netlify.app/retrospective.html](https://piyushpal121.netlify.app/retrospective.html)

**Three key takeaways:**

1. **Eval cases before building** — Writing the 5 scenarios I want to pass before writing a single line of prompt forces me to be specific about what "working" actually means.

2. **The build log habit** — Writing down what broke and why, in real time, is not documentation. It is thinking. Writing the failure forces the diagnosis.

3. **Using AI vs building with AI** — Using AI is asking it a question and accepting the answer. Building with AI is treating it as a collaborator you have to check. I own what I shipped. I can explain every file. I know where it breaks.

---

## 🌐 Portfolio

**[piyushpal121.netlify.app](https://piyushpal121.netlify.app/)**

Includes case studies for:
- [ALOA — Autonomous Laptop Operating Agent](https://piyushpal121.netlify.app/project-aloa.html) (10-module AI system, 10,000+ lines)
- [PYVRA — SaaS Website Builder](https://piyushpal121.netlify.app/project-pyvra.html) ([live: pyvra.vercel.app](https://pyvra.vercel.app/))
- [ISL Real-Time Detector](https://piyushpal121.netlify.app/project-isl.html) (99% accuracy, [live demo](https://thepeeyushyadav.github.io/ISL-REALTIME-DETECTOR))

---

## 🤖 Built With AI — Transparency Note

This track was completed in collaboration with Claude (Anthropic) as an AI Engineering intern.

**What AI did:**
- Scaffolded HTML/CSS for portfolio and assignment documents
- Iterated on the Socrates agent system prompt across 3 runs
- Drafted initial study notes which were reviewed for technical accuracy
- Assisted with README structure and documentation

**What I verified and own:**
- All 5 eval cases — ran each one, observed output, classified pass/fail myself
- Every prompt fix — I diagnosed the failure mode and specified the fix
- Every architectural decision — platform choice, MCP connector selection, spec deviations
- Every limitation listed — personally observed during testing
- The retrospective — written in my own words, reflects my actual experience

---

<div align="center">

**Piyush Pal** · Indore, India  
📧 thepeeyushyadav0@gmail.com · 🌐 [piyushpal121.netlify.app](https://piyushpal121.netlify.app/)

</div>
