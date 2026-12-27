# NeuraChat AI — Personal Multimodal & Multi-Agent AI Ecosystem

**NeuraChat AI** is a modular, model-independent AI platform built with **FastAPI**, **React + TypeScript**, **SQLite**, and **PyTorch/Transformers**. It combines local CPU inference (`Qwen2.5-0.5B-Instruct`), cloud LLM providers (Google Gemini, Groq, OpenAI-compatible, Ollama), persistent long-term memory, hybrid vector RAG, Deep Research, an MCP client, 10 specialized AI agents, multimodal vision/image/voice studios, an isolated Python code interpreter, data analysis, real document generation, and a permission-gated task scheduler.

---

## 1. Hardware & Laptop Safety Architecture

Designed and verified on **Windows 11** consumer hardware (e.g., **Acer Aspire 15, AMD Ryzen 7, 16 GB RAM, CPU-only**):
- **Hybrid Local + Cloud Routing**: Runs lightweight quantized models (`Qwen2.5-0.5B-Instruct`) locally on CPU while routing heavy frontier reasoning, image generation, and multimodal vision to optional cloud APIs.
- **No Host OS Execution**: The Code Interpreter enforces AST static inspection (`os`, `sys`, `subprocess`, `socket`, and network modules blocked), relative-path confinement inside an ephemeral temporary directory, stripped environment variables, and a strict 12-second execution timeout.
- **Human-in-the-Loop Permissions**: External MCP tools and external scheduled web tasks require explicit user approval (`requires_approval` / `permission_granted`).
- **No Hidden OS Tasks**: Scheduled tasks run strictly in-process during an active FastAPI backend session and shut down cleanly when the server stops.

---

## 2. Prerequisites & Installation

### Requirements
- **Python 3.10 – 3.14**
- **Node.js 18+ (LTS)**

### Backend Setup
```powershell
cd backend
python -m pip install -r requirements.txt
# Additional scientific & document generation packages:
python -m pip install pandas numpy matplotlib openpyxl scipy pypdf python-docx httpx pillow
```

### Frontend Setup & Production Build
```powershell
cd frontend
npm install
npm run build
cd ..
```

---

## 3. Running NeuraChat AI

### Production / Unified Single-Port Mode (Recommended)
Starts FastAPI + serves the compiled React frontend at **`http://127.0.0.1:8080`**:
```powershell
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8080
```
Open your browser to **`http://127.0.0.1:8080`**.

### Development Mode (Hot-Reload Frontend + Backend)
Terminal 1 (Backend):
```powershell
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8080 --reload
```
Terminal 2 (Frontend Vite Dev Server):
```powershell
cd frontend
npm run dev
```

*(Quick sign-in demo credentials: `aarav@neurachat.ai` / `password123`, or register a new account directly on the Login screen.)*

---

## 4. Model Setup & API Keys Configuration

API keys are **never stored in frontend code** — they are persisted securely in SQLite (`provider_configs`) or read from environment variables on the backend. Configure keys in **Settings → Keys & Audit Log** or in the **Model Selector Modal**:

| Provider | Environment Variable | Capabilities Enabled |
|---|---|---|
| **Local Hugging Face** | *(None — runs offline)* | `Qwen/Qwen2.5-0.5B-Instruct`, LoRA fine-tuning, chat, RAG, agents |
| **Ollama** | *(Local daemon at `127.0.0.1:11434`)* | Local Llama / Qwen / DeepSeek / Vision models |
| **Google Gemini** | `GEMINI_API_KEY` | Gemini 1.5/2.0 Flash & Pro, Cloud Vision, Image Generation |
| **Groq API** | `GROQ_API_KEY` | Ultra-fast Llama/Mixtral cloud inference, optional Whisper STT |
| **OpenAI-Compatible** | `OPENAI_API_KEY` | OpenAI, OpenRouter, LM Studio, vLLM, DALL-E 3, Vision |
| **Hugging Face Inference** | `HF_API_TOKEN` | Cloud FLUX.1-schnell image generation |

---

## 5. MCP Server Connections (NeuraTools)

NeuraChat includes a full JSON-RPC 2.0 **Model Context Protocol (MCP)** client supporting both `stdio` subprocesses and `sse` / Streamable HTTP endpoints:
1. Open **Tools** in the sidebar → **MCP Servers** tab.
2. Click **Sync** on the pre-configured **NeuraTools Local MCP Server** (`mcp_neuratools_local`) to discover `mcp_text_stats`, `mcp_json_formatter`, and read-only `mcp_workspace_overview`, plus its exposed resources and prompts.
3. Click **Add MCP Server** to register external `npx`, `uvx`, `python` stdio servers or HTTP/SSE endpoints.
4. External MCP tools default to `requires_approval = true` and require explicit confirmation in Tool Studio or Agents before execution.

---

## 6. Key Platform Sections (15+ Workspaces)

- **Home**: Bento-grid dashboard with live telemetry, active model card, recent chats, workspaces, documents, and quick actions.
- **Chat**: Streaming SSE chat with 7 response modes (`fast`, `balanced`, `deep_thinking`, `research`, `coding`, `learning`, `sketch`), Markdown/LaTeX/code blocks, file/image attachments, and tool-activity badges.
- **Omni-Search (`Ctrl+Shift+F`)**: Search across conversations, documents, memories, and research reports.
- **Projects**: Isolated project workspaces with dedicated instructions, documents, conversations, and scoped memory.
- **Deep Research**: Multi-stage web research planner, subtopic decomposition, source verification, and **PDF / DOCX / Markdown** export.
- **AI Agents**: Central orchestrator coordinating 10 specialized agents (Planning, Research, Web, Document, Coding, Mathematics, Data Analyst, Writing, Learning, System) with a 4-step loop cap.
- **Document Library**: Hybrid dense-vector + BM25 RAG across PDF, DOCX, CSV, XLSX, Markdown, JSON, ZIP, and code with page-level citations and side-by-side document comparison.
- **Data Analysis**: Upload CSV/XLSX/JSON for statistical profiling, missing-value & correlation analysis, cleaning, filtering, grouping, Matplotlib chart PNGs, and CSV/XLSX export.
- **Code Interpreter**: Isolated Python sandbox with Pandas, NumPy, Matplotlib, SciPy, AI code assist, and chart artifact capture.
- **Image & Vision Studio**: Cloud text-to-image generation (`Gemini`, `OpenAI`, `HF FLUX`) + Pillow/Vision Q&A, OCR, diagram/chart inspection, and image comparison.
- **Voice Assistant**: English, Hindi (`hi-IN`), and multilingual speech-to-text, single-queue TTS (preventing overlapping audio), speed slider, VAD meter, and instant speech interruption.
- **Model Studio**: Dataset validation/cleaning, LoRA fine-tuning with live loss curves, and side-by-side base vs fine-tuned evaluation.
- **MCP Connections & Tools**: Built-in AST calculator, Python sandbox, clock, web scraper, RAG reader, MCP discovery, and audit logs.
- **Memory**: Persistent cross-conversation memory with categories, pinning, conflict management, search, and privacy toggles.
- **Files & Tasks**: Real PDF, DOCX, PPTX, XLSX, CSV, TXT, and MD file generator + permission-gated recurring task scheduler.
- **Settings**: Personalization preferences, salted PBKDF2 password change, active session revocation, API key vault, and security audit log.

---

## 7. Running Automated Verification Tests

```powershell
cd backend
python verify_all_phases.py
```
Individual phase test suites are also available in `backend/test_tools.py`, `test_agents.py`, `test_multimodal.py`, `test_phase9.py`, `test_phase10.py`, and `test_phase11.py`.

---

## 8. Troubleshooting

- **Slow first boot (~25–40s)**: Cold-loading `torch` and `transformers` on CPU after a system reboot takes ~30s before Uvicorn binds port `8080`. Subsequent requests are fast.
- **Image Generation returns "No provider key configured"**: On CPU-only laptops, local Stable Diffusion/FLUX is intentionally disabled to protect RAM. Add a `GEMINI_API_KEY`, `OPENAI_API_KEY`, or `HF_API_TOKEN` in **Settings → Keys & Audit Log**.
- **Vision says "Text-Only Model Selected"**: Local `Qwen2.5-0.5B-Instruct` is text-only. Switch to a vision-capable model (e.g., `Gemini 2.0 Flash` with `GEMINI_API_KEY`) for full multimodal image understanding.
- **Web Speech Recognition unavailable**: Native browser STT works in Google Chrome, Microsoft Edge, and Safari; Firefox or offline browsers can use the text fallback input or configure a Groq/OpenAI key for Whisper API transcription.
