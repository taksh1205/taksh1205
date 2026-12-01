### Hi, I'm Taksh 👋

Computer Science at **Arizona State University** (B.S., 2027). I build AI systems that can be
**measured and trusted**: LLM agents, retrieval, and vision-language pipelines that have a
deterministic check behind every number and a human approval behind every action.

**Focus:** agentic AI · RAG · LLM evaluation · multimodal and computer vision · ML infrastructure

---

#### Featured work

| Project | What it is | Measured result |
|---|---|---|
| [**AgentOS**](https://github.com/taksh1205/agentos) | Five-agent LangGraph system (planner, research, data, action, verifier) over 11 MCP tools, pgvector RAG and digest-bound human approvals | A 4-bit **Qwen3-4B on CPU matched GPT-4.1-mini (83.3% each)** on a frozen held-out benchmark; **0 unapproved writes in 333 live runs** |
| [**HeartStrings**](https://github.com/taksh1205/heartstrings-ai) | Local-first family-memory platform I founded: an LLM interviewer, a Whisper/OCR memory vault, and a Memory Companion that answers only with quoted evidence (cross-encoder, SQuAD2 QA, NLI, Qwen3-4B judge) | On unseen questions, abstention on unanswerable ones rose **28% → 92%** and overall accuracy **38% → 88%**; real models verified in CI |
| [**Easy Route Auto AI**](https://github.com/taksh1205/easy-route-auto-ai) | LLM car-rental assistant from my internship: the model proposes a typed plan, the server decides; hybrid retrieval over policy documents | Live planner **11/11** on the frozen release set after targeted fixes; **0 unsafe outcomes** across all suites |
| [**RoboSentinel AI**](https://github.com/taksh1205/robosentinel-ai) | Robot video anomaly-detection research platform: neural visual memory, CNN review and conformal calibration, with timestamped evidence | 40/40 represented anomalies reviewed at 2/40 normal-frame reviews; failure cases (unfamiliar shapes) reported, not hidden |
| [**Avatar Vision**](https://github.com/taksh1205/avatar-computer-vision) | Computer-vision feature engineering and research-data integrity tooling for a human–robot interaction study | OpenCV feature pipeline with provenance audits; CI on Python 3.11–3.13 |

#### How I work

- **Evaluate before claiming.** I write task sets before any model sees them, report pass@1
  and pass^k with confidence intervals, and keep failed runs in the repo.
- **Models decide, code guarantees.** Arithmetic, calendars, permissions and writes are
  deterministic; LLM output is validated against schemas and source data.
- **Ship it runnable.** CI on every project above; Docker Compose, security scanning and
  real-browser tests wherever there is a service and a UI.

#### Tools

**AI/ML:** PyTorch · Hugging Face Transformers · LangGraph · LangChain · MCP · OpenAI and Anthropic APIs · llama.cpp · sentence-transformers · FAISS · OpenCV · LLaVA-OneVision · Qwen · Whisper<br>
**Backend and data:** Python · FastAPI · Pydantic · PostgreSQL / pgvector · SQLAlchemy · pandas · NumPy · R<br>
**Frontend and infra:** TypeScript · Next.js · React · Docker · GitHub Actions · Playwright · Linux

#### Experience

- **Undergraduate Research Assistant, ASU**: VLM-based perception-failure analysis for an autonomous delivery robot; computer-vision feature pipelines for human–robot interaction research
- **AI Intern, Easy Route Auto (Tempe, AZ)**: LLM customer assistant with RAG over inventory, records and scheduling
- **Founder, [HeartStrings](https://github.com/taksh1205/heartstrings-ai)**: AI digital-legacy platform (multimodal interviews, source-grounded memory)

📫 [LinkedIn](https://www.linkedin.com/in/taksh-pathak)
