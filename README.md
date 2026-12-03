### Hi, I'm Taksh 👋

**AI engineer in the making · Computer Science at Arizona State University (B.S., 2027)**

I build AI systems that can be **measured and trusted**: LLM agents, retrieval, and vision-language
pipelines with a deterministic check behind every number and a human approval behind every action.

[![Website](https://img.shields.io/badge/Website-taksh1205.github.io-1f45d1?style=flat-square)](https://taksh1205.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-taksh--pathak-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/taksh-pathak)
[![Email](https://img.shields.io/badge/Email-pathaktaksh%40gmail.com-101614?style=flat-square&logo=gmail&logoColor=white)](mailto:pathaktaksh@gmail.com)
[![RoboSentinel demo](https://img.shields.io/badge/Live_demo-RoboSentinel-0f7a4c?style=flat-square)](https://taksh1205.github.io/robosentinel-ai/)

**Focus:** agentic AI · RAG · LLM evaluation · multimodal and computer vision · ML infrastructure

---

#### Featured work

| Project | What it is | Measured result |
|---|---|---|
| [**AgentOS**](https://github.com/taksh1205/agentos) | Five-agent LangGraph system (planner, research, data, action, verifier) over 11 MCP tools, pgvector RAG and digest-bound human approvals | A 4-bit **Qwen3-4B on CPU matched GPT-4.1-mini (83.3% each)** on a frozen held-out benchmark; **0 unapproved writes in 333 live runs** |
| [**HeartStrings**](https://github.com/taksh1205/heartstrings-ai) | Local-first family-memory platform I founded: an LLM interviewer, a Whisper/OCR memory vault, and a Memory Companion that answers only with quoted evidence (cross-encoder, SQuAD2 QA, NLI, Qwen3-4B judge) | On unseen questions, abstention on unanswerable ones rose **28% → 92%** and overall accuracy **38% → 88%**; real models verified in CI |
| [**Easy Route Auto AI**](https://github.com/taksh1205/easy-route-auto-ai) | LLM car-rental assistant from my internship: the model proposes a typed plan, the server decides; hybrid retrieval over policy documents | Live planner **11/11** on the frozen release set after targeted fixes; **0 unsafe outcomes** across all suites |
| [**RoboSentinel AI**](https://github.com/taksh1205/robosentinel-ai) · [demo](https://taksh1205.github.io/robosentinel-ai/) | Robot video anomaly-detection research platform: neural visual memory, CNN review and conformal calibration, with timestamped evidence | 40/40 represented anomalies reviewed at 2/40 normal-frame reviews; failure cases (unfamiliar shapes) reported, not hidden |
| [**Avatar Vision**](https://github.com/taksh1205/avatar-computer-vision) | Computer-vision feature engineering and research-data integrity tooling for a human–robot interaction study | OpenCV feature pipeline with provenance audits; CI on Python 3.11–3.13 |

#### How I work

- **Evaluate before claiming.** I write task sets before any model sees them, report pass@1
  and pass^k with confidence intervals, and keep failed runs in the repo.
- **Models decide, code guarantees.** Arithmetic, calendars, permissions and writes are
  deterministic; LLM output is validated against schemas and source data.
- **Ship it runnable.** CI on every project above; Docker Compose, security scanning and
  real-browser tests wherever there is a service and a UI.

#### Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

**AI/ML:** PyTorch · Hugging Face Transformers · LangGraph · LangChain · MCP · OpenAI and Anthropic APIs · llama.cpp · sentence-transformers · FAISS · OpenCV · LLaVA-OneVision · Qwen · Whisper<br>
**Backend and data:** Python · FastAPI · Pydantic · PostgreSQL / pgvector · SQLAlchemy · pandas · NumPy · R<br>
**Frontend and infra:** TypeScript · Next.js · React · Docker · GitHub Actions · Playwright · Linux · AWS (SES, Lightsail)

#### Experience

- **Capstone Engineer, DigiClips (ASU Capstone, Fall 2026)**: five-person deployment team for a media-monitoring platform on AWS Lightsail, working with industry sponsors across 5 Scrum sprints *(sponsor code is private)*
  - **I owned email reliability:** audited every Amazon SES identity across two AWS regions (57 active, 11 left over), traced missing user emails to the account still running in the SES sandbox, confirmed the sender with a test send, and presented the fix plan to the sponsors
  - **I also:** reviewed the SES verification script's validation and dry-run safety, coordinated repository access and work with other capstone teams, and wrote the semester progress report
  - **Team delivered:** a verified production build, read-only pre-deployment checks, a registration-email bug fix with unit tests, a GitHub branching guide for all capstone teams, and a rollback-ready deployment plan
- **Undergraduate Research Assistant, ASU**: VLM-based perception-failure analysis for an autonomous delivery robot; computer-vision feature pipelines for human–robot interaction research
- **AI Intern, Easy Route Auto (Tempe, AZ, May–Aug 2025)**: LLM customer assistant with RAG over inventory, records and scheduling
- **Founder, [HeartStrings](https://github.com/taksh1205/heartstrings-ai)**: AI digital-legacy platform (multimodal interviews, source-grounded memory)

---

📫 **pathaktaksh@gmail.com** · [LinkedIn](https://www.linkedin.com/in/taksh-pathak) · [taksh1205.github.io](https://taksh1205.github.io)
