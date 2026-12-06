# MCP-Powered Voice Agent

A real-time voice AI agent built with [LiveKit Agents](https://docs.livekit.io/agents/) that routes spoken user queries between **live web search** (via [Firecrawl](https://www.firecrawl.dev/)) and **Supabase database operations** (via the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)).

---

## Architecture

```mermaid
flowchart LR
    User(["User (Voice)"]) <-->|WebRTC / Audio| LK["LiveKit Room"]
    LK --> VAD["Silero VAD\n(min_silence_duration=0.1s)"]
    VAD --> STT["AssemblyAI STT\n(word_boost: Supabase)"]
    STT --> LLM["OpenAI GPT-4o\n(Agent & Tool Router)"]
    LLM -->|Fresh web data| FC["firecrawl_search\n(FirecrawlApp)"]
    LLM -->|Database queries| MCP["MCPToolset (StdioTransport)\n@supabase/mcp-server-supabase"]
    FC --> LLM
    MCP --> LLM
    LLM --> TTS["OpenAI TTS\n(voice: ash)"]
    TTS --> LK
```

### How It Works

1. **Voice Pipeline (`AgentSession`)**:
   - **VAD**: `silero.VAD.load(min_silence_duration=0.1)` detects speech boundaries.
   - **STT**: `assemblyai.STT(word_boost=["Supabase"])` transcribes user speech with boosted recognition for `"Supabase"`.
   - **LLM**: `openai.LLM(model="gpt-4o")` reasons over the transcript and decides whether to respond directly or invoke a tool.
   - **TTS**: `openai.TTS(voice="ash")` synthesizes the spoken response.
2. **Dynamic MCP-to-LiveKit Tool Bridge (`build_livekit_tools`)**:
   - Spawns `@supabase/mcp-server-supabase@latest` over stdio using `npx` and `MCPToolset(StdioTransport(...))`.
   - Discovers available MCP tools via `server.list_tools()`.
   - Converts each MCP tool's JSON Schema (`input_schema`) into a typed Python function signature and Google-style docstring, wrapping `server.direct_call_tool(...)` as a LiveKit `@function_tool`.
   - Intentionally skips `deploy_edge_function` and normalizes `list_tables` so `schemas` defaults to `[]`.
3. **Web Search Tool (`firecrawl_search`)**:
   - Wraps `FirecrawlApp.crawl_url` inside `asyncio.get_event_loop().run_in_executor(...)` to scrape Google search results in `text` and `markdown` formats (default `limit=5`).

---

## Project Structure

```text
MCP VOICE AGENT/
├── agent.py            # Main LiveKit voice agent, Firecrawl tool, and MCP tool bridge
├── requirements.txt    # Python dependencies
├── setup.sh            # Quick-start setup script (Unix/macOS)
├── .env.example        # Environment variable template
├── .env                # Local environment variables (gitignored; create from .env.example)
├── .gitignore          # Git ignore rules
└── README.md           # Project documentation
```

---

## Prerequisites

- **Python 3.10+** (verified with Python 3.12)
- **Node.js & `npx`** (required at runtime to launch `@supabase/mcp-server-supabase@latest`)
- **API Keys & Credentials**:
  - **LiveKit**: `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` ([LiveKit Cloud](https://cloud.livekit.io/) or self-hosted)
  - **OpenAI**: `OPENAI_API_KEY` (used for GPT-4o LLM and `ash` TTS)
  - **AssemblyAI**: `ASSEMBLYAI_API_KEY` (used for real-time STT)
  - **Supabase**: `SUPABASE_ACCESS_TOKEN` (personal access token for the Supabase MCP server)
  - **Firecrawl**: `FIRECRAWL_API_KEY` (used for web search/crawling)

---

## Setup & Installation

### Windows (PowerShell)

```powershell
# 1. Create and activate a virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create .env from template and add your API keys
Copy-Item .env.example .env
```

### macOS / Linux (Bash)

```bash
# 1. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create .env from template and add your API keys
cp .env.example .env
```

Alternatively, you can run `bash setup.sh` on macOS/Linux after configuring `.env`.

---

## Environment Variables

Edit `.env` and fill in all required values:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `LIVEKIT_URL` | WebSocket URL for your LiveKit server | `wss://your-project.livekit.cloud` |
| `LIVEKIT_API_KEY` | LiveKit API key | `APIxxxxxxxx` |
| `LIVEKIT_API_SECRET` | LiveKit API secret | `your-secret` |
| `OPENAI_API_KEY` | OpenAI API key (LLM & TTS) | `sk-...` |
| `ASSEMBLYAI_API_KEY` | AssemblyAI API key (STT) | `your-assemblyai-key` |
| `SUPABASE_ACCESS_TOKEN` | Supabase Personal Access Token for MCP | `sbp_...` |
| `FIRECRAWL_API_KEY` | Firecrawl API key for web search | `fc-...` |

> **Note:** `agent.py` validates `FIRECRAWL_API_KEY` and `SUPABASE_ACCESS_TOKEN` at startup and raises an `EnvironmentError` if either is missing.

---

## Running the Agent

Activate your virtual environment first, then run `agent.py` using the LiveKit Agents CLI:

- **Development mode** (auto-reloads on code changes, connects to LiveKit):
  ```bash
  python agent.py dev
  ```
- **Console mode** (local terminal audio/text testing):
  ```bash
  python agent.py console
  ```
- **Production mode**:
  ```bash
  python agent.py start
  ```
- **Other CLI commands**:
  - `python agent.py connect` — Connect the agent to a specific LiveKit room.
  - `python agent.py download-files` — Pre-download local plugin model files (e.g., Silero VAD).
  - `python agent.py --help` — View all available CLI options and subcommands.

---

## Troubleshooting

- **`EnvironmentError: Please set FIRECRAWL_API_KEY env var.` / `SUPABASE_ACCESS_TOKEN`**:
  Ensure `.env` exists in the project root and contains non-empty values for all required keys.
- **`npx` not found or Supabase MCP server fails to start**:
  Verify Node.js and `npx` are installed and available on your `PATH` (`node --version` and `npx --version`), and that your `SUPABASE_ACCESS_TOKEN` is valid.
- **Audio / LiveKit connection issues**:
  Confirm `LIVEKIT_URL` starts with `wss://` (or `ws://` for local LiveKit) and that `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` match your LiveKit project.

---

## Contribution

Contributions are welcome! Feel free to fork this repository and submit pull requests with your improvements.
