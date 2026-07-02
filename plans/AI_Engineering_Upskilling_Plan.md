# AI Engineering Upskilling Plan — Free / Low-Cost Path
**For:** Software Engineer transitioning to AI Engineer
**Time commitment:** 10–20 hrs/week
**Budget:** ~$0–75 total (mostly optional)
**Goal:** Job-ready as fast as realistically possible, self-directed
**Total timeline:** ~16–18 weeks (~4 months)

---

## How this plan is different from a cohort

You're trading structure and mentorship for cost. That's a fair trade *if* you're disciplined about deadlines you set yourself — the biggest risk of self-study isn't the material (the free stuff below is genuinely excellent, some of it built by the same people who teach the paid cohorts), it's momentum. To compensate, this plan is broken into fixed weekly deliverables, not just "read this." Treat each week's deliverable as a hard deadline the way a cohort would enforce one.

**Total cost:** DataCamp subscription (~$25/mo, cancel after Phase 2) is the only recurring cost. Everything else below is free.

---

## Phase 0: Setup & Reality Check (Week 1)

**Goal:** Get oriented before you start burning weeks.

- [ ] Watch 3-4 hours of real AI engineers discussing their day-to-day work, and skim 15-20 real "AI Engineer" job postings — note which skills repeat (RAG, agents, evals, LangChain/LangGraph, vector DBs come up constantly).
- [ ] Set up your environment: Python, an API key from Anthropic or OpenAI, and a GitHub repo for portfolio work — commit from day one, the history itself is a signal.
- [ ] Bookmark your core free curriculum hub for reference throughout: **DataExpert-io/ai-engineer-handbook** and **louisfb01/start-ai-engineering** on GitHub — both are curated, current roadmaps you can dip back into whenever you need a resource for a specific topic.
- [ ] Subscribe to **one** newsletter (pick one): The Batch (Andrew Ng) or Towards AI.
- [ ] Start a **$0 trial or first month of DataCamp's "Associate AI Engineer for Developers"** track (~$25/mo, ~80 hrs total, skips intro padding for people who already code) — you'll use this as your spine for Phases 1-2, then can cancel.

---

## Phase 1: Foundations (Weeks 2–3, ~15 hrs/week)

**Goal:** Understand what's actually happening inside an LLM call, not just how to call one.

**Do:**
- **Andrej Karpathy's "Neural Networks: Zero to Hero"** (YouTube, free) — at minimum the sections on building a GPT from scratch and how attention works. You'll move faster through this than most learners given your programming background.
- **Hugging Face NLP Course** (free) — transformers, tokenization, embeddings modules.
- **Anthropic's prompt engineering documentation** (docs.claude.com) and the **`anthropics/courses`** GitHub repo — directly applicable and current.
- **DeepLearning.AI short courses** (free, ~1 hr each): **"ChatGPT Prompt Engineering for Developers"**, then **"How Transformer LLMs Work."** Ignore the rest of their catalog for now — it's large and easy to get lost in; these two are all Phase 1 needs.
- Skim **OWASP's Top 10 for LLM Applications** (free) — the failure-mode checklist production systems get measured against.

**Build:** A script that calls an LLM API directly (no framework) to do something non-trivial — structured data extraction, or a classifier. Proves you understand the mechanics before frameworks hide them.

---

## Phase 2: RAG Deep Dive (Weeks 4–6, ~15 hrs/week)

**Goal:** Go deep on retrieval-augmented generation — the single most common thing companies actually ship.

**Do:**
- Continue your **DataCamp track** — it covers RAG pipeline engineering directly.
- **DeepLearning.AI short courses**, in this order: **"Vector Databases: from Embeddings to Applications"** (do first — it's the prerequisite concept), then **"Building and Evaluating Advanced RAG"** (sentence-window/auto-merging retrieval + how to evaluate a pipeline, not just build one), then **"Building Agentic RAG with LlamaIndex"** (beginner-friendly, and doubles as your bridge into Phase 3's agent work).
- **NirDiamant/RAG_Techniques** (free GitHub, large notebook collection) — start with `simple_rag.ipynb`, then `fusion_retrieval.ipynb` (hybrid dense + sparse search — what production systems actually use), then semantic chunking and reliability techniques. Don't try to run all 20+ notebooks; pick what your project needs.
- **openai/openai-cookbook** (free) — search specifically for "RAG" and "embeddings" sections.

**Build:** A real RAG application over a document set you actually care about — your own notes, a company's public docs, a niche knowledge base you know well. Deploy it somewhere live (Streamlit or a simple FastAPI app), even minimally.

---

## Phase 3: Agents & Tool Use (Weeks 7–10, ~15 hrs/week)

**Goal:** Build systems that take actions, not just answer questions.

**Do:**
- **DataCamp track** — agent-building modules.
- **DeepLearning.AI short courses**, in this order: **"AI Agents in LangGraph"** (taught directly by LangChain's founder — build an agent from scratch, then rebuild it in LangGraph; the most important course on this list), **"Function-Calling and Data Extraction with LLMs"** (the tool-use mechanics agents depend on), then **"Multi AI Agent Systems with crewAI"** (multi-agent orchestration, once single agents feel solid).
- **Nir Diamant's "Agents Towards Production"** (free GitHub, 28+ end-to-end tutorials) — covers stateful workflows, vector memory, MCP, deployment, security guardrails, observability, multi-agent coordination. This is production-grade material, not toy demos.
- Explore one agent framework in depth rather than skimming several — LangGraph or CrewAI are the most commonly referenced in job postings right now.
- **MLOps Zoomcamp** (DataTalksClub, free) — for the deployment/production-ops side once your agent works locally.

**Build:** A multi-step agent that uses tools/function calling to complete a real task end-to-end (not another customer-support-bot clone — those are oversaturated in portfolios). Aim for something with genuine utility to you or a niche audience.

---

## Phase 4: Evals & Production Discipline (Weeks 11–12, ~12 hrs/week)

**Goal:** This is the most underrated, most differentiating skill — most self-taught candidates skip it entirely.

**Do:**
- **DeepLearning.AI's "Evaluating AI Agents"** (free) — systematic assessment of agent quality, directly matched to this phase.
- Read Anthropic's evaluation guide (search "Anthropic evaluation guide" — practical, current guidance on building eval suites for LLM applications).
- Revisit **OWASP Top 10 for LLM Applications** now that you have working systems to check against it.

**Build:** An eval harness for your RAG or agent project from Phases 2-3 — a way to systematically measure output quality rather than eyeballing it. This becomes a strong interview talking point almost nobody else will have.

---

## Phase 5: Portfolio Polish (Weeks 13–14, ~12 hrs/week)

**Goal:** Turn three working projects into a portfolio that reads as "hire-ready," not "tutorial-follower."

- [ ] Make sure all 2-3 projects have clear READMEs explaining the *why*, the architecture, and tradeoffs — this doubles as interview material.
- [ ] Make sure at least one project is deployed and actually usable by someone else, not just runnable in a notebook.
- [ ] Read **Alexey Grigorev's "AI Engineering Field Guide"** (free) — built from analysis of real hiring practices and take-home assignments at 51 companies, so it reflects what's actually tested for rather than what a course assumes.

---

## Phase 6: Job Search Sprint (Weeks 15–18+, ongoing)

**Goal:** Convert the portfolio into interviews — without a cohort's built-in career services, so you'll need free substitutes.

- [ ] Update resume/LinkedIn to foreground your AI projects alongside existing SWE experience — "SWE who's gone deep on applied AI systems" is a genuinely strong, differentiated position versus career-changers with no engineering background.
- [ ] Use **ADPList** (free mentorship platform) to book sessions with practicing AI/ML engineers for resume review and mock interviews — this is the closest free substitute for a bootcamp's career coaching.
- [ ] Join **r/MachineLearning**, **r/LangChain**, or a relevant Discord (see DataExpert-io/ai-engineer-handbook's communities section) for job leads and troubleshooting.
- [ ] Practice explaining your projects out loud — architecture, tradeoffs, what you'd change at scale. This is what technical interviews for this role actually probe.
- [ ] Apply to roles where "AI Engineer" means applied LLM systems (RAG/agents/APIs) — that's what you've built toward.

---

## Ongoing throughout

- **1 newsletter, read weekly.**
- **1 community** for troubleshooting and leads.
- **Commit code weekly**, even small changes — consistency is visible.

---

## Honest tradeoffs of going free/low-cost

- **No externally imposed deadlines.** You are the accountability system. If you tend to lose momentum on self-directed work, consider setting a recurring calendar block you treat as non-negotiable, or finding an accountability partner doing the same track.
- **No built-in network or referrals.** A cohort's alumni network and instructor connections are worth something real — ADPList and communities are a genuine but weaker substitute. Lean on them actively rather than passively.
- **The material quality is not the compromise here** — much of what's listed above (Karpathy, DeepLearning.AI, Anthropic's own docs, Nir Diamant's repos) is created or used by the same practitioners who teach the paid cohorts. The compromise is structure and support, not content quality.
- If partway through you find you're stalling without external structure, it's worth revisiting a paid cohort (Maven's AI Makerspace or Gaurav Sen's cohort, discussed earlier) — you'll already have a head start from Phases 1-2, so it'd likely take less time and money than starting from scratch.
