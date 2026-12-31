# Aadi Pratap Singh

Final-year BCA student building backend services, LLM inference tools, and developer infrastructure in Python and TypeScript.

## Focus

- **LLM inference & serving**: KV-cache mechanics, prefill/decode latency profiling, and batched throughput trade-offs.
- **Backend & AI application infrastructure**: FastAPI/SvelteKit APIs, RAG pipelines, PII masking, and WebSocket relays.
- **Open-source bug fixes**: Concurrency, lifecycle, and error-handling fixes in Python and TypeScript tooling.

## Selected Projects

- **[mini-llm-engine](https://github.com/Adiiii-i/mini-llm-engine)** — Explicit two-phase prefill/decode KV-cache inference loop (`torch` / `transformers`), P50/P95/P99 latency & batch scaling CLI, and Tesla T4 GPU benchmark notebook.
- **[ledra](https://github.com/Adiiii-i/ledra)** — Compliance workspace for Indian CAs combining deterministic GST/TDS/Form 3CD math, regex-based PII masking before LLM calls, and SvelteKit + PostgreSQL/Drizzle persistence.
- **[skillify](https://github.com/Adiiii-i/skillify)** — Deterministic resume-to-JD scoring engine (`pdfplumber`, skill taxonomy matching, overlapping date merging, SQLite content-addressed cache) with a FastAPI + React UI.
- **[prepify](https://github.com/Adiiii-i/prepify)** — Full-stack mock interview and PDF study assistant using FastAPI, ChromaDB, Groq, Vapi, and React.
- **[AtherX](https://github.com/Adiiii-i/AtherX)** — Client-side AES-256-GCM encrypted ephemeral chat (Web Crypto API with URL-hash key sharing) over a stateless Node.js / Socket.IO relay.
- **[VigilOS](https://github.com/Adiiii-i/VigilOS)** — Experimental YOLOv8 COCO hazardous-object and MediaPipe face-occlusion monitoring prototype with SQLite/CSV event logging.

## Open-Source Contributions

**Merged**
- [vllm-project/vllm#74753](https://github.com/vllm-project/vllm/pull/74753) — Scope `ECCPUConnector` tombstones to active in-flight readers.
- [ag2ai/faststream#3427](https://github.com/ag2ai/faststream/pull/3427) — Poll Confluent `AdminClient` in a background task.

**Open (under review)**
- [vllm-project/vllm#76716](https://github.com/vllm-project/vllm/pull/76716) — Forward constructor prefix to `TorchCompileWithNoGuardsWrapper`.
- [huggingface/transformers#52311](https://github.com/huggingface/transformers/pull/52311) — Disable default async batching in GPU confidential computing mode.
- [vercel/ai#26549](https://github.com/vercel/ai/pull/26549) — Support image results in OpenAI `web_search` tool.
- [apache/airflow#79108](https://github.com/apache/airflow/pull/79108) — Return `False` on `None` in `SQLColumnCheckOperator._get_match` when `accept_none=False`.
- [BerriAI/litellm#58798](https://github.com/BerriAI/litellm/pull/58798) — Respect Codex reset headers and body reset times for 429 cooldowns.

## Links

- Portfolio: [aadipratapsinghportfolio.netlify.app](https://aadipratapsinghportfolio.netlify.app)
- LinkedIn: [linkedin.com/in/aadiipratapsingh](https://www.linkedin.com/in/aadiipratapsingh/)
- X: [x.com/adiexzzzzzz](https://x.com/adiexzzzzzz)
- Email: [aadis9028@gmail.com](mailto:aadis9028@gmail.com)
