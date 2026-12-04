# Daniel Sánchez

**Backend & AI Software Engineer** · Villahermosa, Tabasco, Mexico

I build LLM agents that businesses in Mexico use every day, and I measure them: evals with ground-truth data and LLM judges, audits of production logs to find out why a model fails, and checks that our metrics measure what they claim to.

[LinkedIn](https://www.linkedin.com/in/daniel-sanchez-kos/) · [desgarcia2112@gmail.com](mailto:desgarcia2112@gmail.com)

## Now

- **Backend & AI Software Engineer at kAI** (Dec 2025 – present). LLM agents, evaluation and backend for a CRM/ERP platform used by businesses in Mexico.
- **Co-founder of [Apapachia](https://senior-checkin-landing.vercel.app)**. A daily AI phone call for older adults in Mexico, with WhatsApp reminders and a dashboard where their family sees how they are doing. ([repo](https://github.com/DanielSanchez112/senior-checkin-landing))

## Selected work

- **LLM evaluation for conversation insights (Claude Haiku).** 20 questions with known answers, 3 of them traps with no data behind them, graded by an LLM judge. Compared 4 designs: accuracy went from 9/20 to 20/20, answers with made-up data from 10 to 0–1, and cost per question fell by about half. On 200 long conversations (~170K tokens) the first design miscounted, and the retrieval redesign that came out of it scored 20/20.
- **Audit of a Gemini OCR agent in production.** 156 scans and 485 reviewed products. The reported 1.2% hallucination rate turned out to be manual renames, not misreads; the match score counted shared words instead of real product equivalence; every AI error came from escalation timeouts (p95 latency 73 s).
- **Gemini agents on Vertex AI.** Natural-language-to-SQL search, user segmentation and OCR price checks, shipped with a 90% confidence threshold, shadow-mode rollouts and per-agent rate limits.
- **Backend.** CRM and ERP modules in TypeScript, the API moved to Docker on Cloud Run, and integrations with WhatsApp, Instagram, Messenger and Stripe.
- **dev-flow** (Claude Code plugin). Makes AI coding agents go through spec, plan, independent review and QA before opening a pull request, and label every claim as verified, assumed or unknown. I use it daily at work.
- **[GAIA](https://github.com/DanielSanchez112/agente-GAIA)**. A Vertex AI agent that keeps track of people's plants over WhatsApp. My entry project for kAI; it got me hired.

## Stack

[![Stack](https://skillicons.dev/icons?i=ts,js,py,nodejs,bun,nestjs,gcp,firebase,docker,mysql,prisma,react,git)](https://skillicons.dev)

- **AI evaluation:** LLM-as-a-judge, ground-truth datasets, hallucination analysis, metric validation, shadow testing, cost and latency analysis
- **AI and LLMs:** Claude and the Anthropic API, Gemini on Vertex AI, tool calling, RAG, prompt caching, AI agents
- **Backend and cloud:** TypeScript, Node.js, Bun, Hono, NestJS, Python, SQL, Google Cloud (Cloud Run, Firestore), Docker, Vitest

## Education

- B.Eng. in Software Management and Development, Universidad Tecnológica de Tabasco (2024 – 2026)
- Associate Degree (TSU) in Multiplatform Software Development, Universidad Tecnológica de Tabasco (2022 – 2024), GPA 3.9/4.0
- PCAP Python (Python Institute) · Spanish native, English B2 (TOEFL ITP 573)
