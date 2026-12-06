# 🎙️ MCP-Powered Voice Agent — Real-Time Agentic AI

**An intelligent, real-time conversational voice agent integrating the Model Context Protocol (MCP), live web retrieval, and database operations through natural language.**

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit-0099FF?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=for-the-badge)
![Firecrawl](https://img.shields.io/badge/Firecrawl-FF6B35?style=for-the-badge)
![AssemblyAI](https://img.shields.io/badge/AssemblyAI-5046E5?style=for-the-badge)

</div>

---

## 📖 Overview

MCP-Powered Voice Agent is a real-time agentic AI system that enables users to interact with external tools, databases, and web information through natural voice conversations.

Unlike traditional voice assistants that rely solely on pretrained knowledge, this agent dynamically determines when to retrieve live information, invoke external tools, or respond directly to user queries.

Built using **LiveKit Agents, OpenAI GPT-4o, AssemblyAI, Firecrawl, and Supabase MCP**, the system combines speech processing, intelligent tool routing, dynamic tool discovery, and conversational response generation into a unified architecture.

---

## ✨ Key Features

- **Real-Time Voice Interaction:** Bidirectional audio communication powered by LiveKit and WebRTC.
- **Intelligent Tool Routing:** GPT-4o determines whether a query requires web retrieval, database operations, or a direct conversational response.
- **Model Context Protocol Integration:** Connects the agent to Supabase through a standardized MCP server.
- **Dynamic Tool Discovery:** Automatically discovers available MCP tools and converts them into executable LiveKit function tools.
- **Live Web Retrieval:** Integrates Firecrawl to retrieve fresh information from the web.
- **Natural Language Database Operations:** Enables users to interact with Supabase using conversational voice commands, subject to available tool permissions.
- **Voice Activity Detection:** Uses Silero VAD to detect speech boundaries.
- **Speech-to-Text Processing:** Integrates AssemblyAI for real-time speech transcription.
- **Natural Voice Generation:** Uses OpenAI Text-to-Speech with the `ash` voice.
- **Asynchronous Tool Execution:** Offloads blocking Firecrawl operations to an executor.
- **Multiple Execution Modes:** Supports local console testing, development mode, and production worker execution.

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Voice Agent Framework | LiveKit Agents |
| Real-Time Communication | WebRTC |
| Large Language Model | OpenAI GPT-4o |
| Speech-to-Text | AssemblyAI |
| Text-to-Speech | OpenAI TTS |
| Voice Activity Detection | Silero VAD |
| Tool Integration Protocol | Model Context Protocol (MCP) |
| Database Platform | Supabase |
| Web Retrieval | Firecrawl |
| MCP Transport | StdioTransport |
| MCP Server Runtime | Node.js / npx |
| Asynchronous Processing | Python asyncio |
| Configuration | Environment Variables |

---

## 🏗️ System Architecture

The system follows a modular agentic architecture consisting of five primary stages:

1. Real-Time Voice Input
2. Speech Detection and Transcription
3. LLM Reasoning and Intelligent Tool Routing
4. External Tool Execution
5. Voice Response Generation

### Complete Architecture Flowchart

```mermaid
flowchart TD
    U(["User / Voice Input"])
    LK["LiveKit Room<br/>WebRTC Audio Streaming"]

    U -->|"Microphone Audio"| LK

    subgraph S1["Phase 1: Speech Processing"]
        VAD["Silero VAD<br/>Voice Activity Detection"]
        STT["AssemblyAI STT<br/>Speech-to-Text"]
        VAD --> STT
    end

    LK --> VAD

    subgraph S2["Phase 2: Agent Reasoning"]
        LLM["OpenAI GPT-4o<br/>Reasoning Engine"]
        ROUTER{"Tool Required?"}
        LLM --> ROUTER
    end

    STT -->|"User Transcript"| LLM

    subgraph S3["Phase 3: Live Web Retrieval"]
        FC["Firecrawl Search Tool"]
        EXEC["Async Executor"]
        WEB["Web Search & Crawling"]
        WR["Retrieved Web Content"]

        FC --> EXEC
        EXEC --> WEB
        WEB --> WR
    end

    subgraph S4["Phase 4: MCP Database Operations"]
        BRIDGE["Dynamic MCP Tool Bridge"]
        MCP["MCPToolset<br/>StdioTransport"]
        SERVER["Supabase MCP Server"]
        DB[("Supabase Database")]
        DR["Database Results"]

        BRIDGE --> MCP
        MCP --> SERVER
        SERVER --> DB
        DB --> DR
    end

    ROUTER -->|"Fresh Information"| FC
    ROUTER -->|"Database Operation"| BRIDGE
    ROUTER -->|"Direct Conversation"| RESPONSE

    WR -->|"Web Context"| LLM
    DR -->|"Database Context"| LLM

    subgraph S5["Phase 5: Response Generation"]
        RESPONSE["Context-Aware Response"]
        TTS["OpenAI Text-to-Speech<br/>Voice: ash"]
        AUDIO["Generated Audio"]

        RESPONSE --> TTS
        TTS --> AUDIO
    end

    AUDIO --> LK
    LK -->|"Spoken Response"| U

    style U fill:#1e3a8a,color:#fff,stroke:#1d4ed8
    style LK fill:#0891b2,color:#fff,stroke:#0e7490
    style VAD fill:#475569,color:#fff,stroke:#334155
    style STT fill:#7c3aed,color:#fff,stroke:#6d28d9
    style LLM fill:#2563eb,color:#fff,stroke:#1d4ed8
    style ROUTER fill:#c2410c,color:#fff,stroke:#ea580c
    style FC fill:#ea580c,color:#fff,stroke:#c2410c
    style MCP fill:#7c3aed,color:#fff,stroke:#6d28d9
    style DB fill:#15803d,color:#fff,stroke:#16a34a
    style TTS fill:#0f766e,color:#fff,stroke:#0d9488
    style RESPONSE fill:#15803d,color:#fff,stroke:#16a34a
```

---

## 🔄 Architecture & Workflow Explained

### Phase 1: Real-Time Voice Input

The user communicates with the agent through a LiveKit room.

LiveKit uses WebRTC to establish bidirectional audio communication between the user and the voice agent.

The incoming audio stream is forwarded to the speech-processing pipeline.

### Phase 2: Speech Detection & Transcription

**Voice Activity Detection — Silero VAD**

Silero identifies speech boundaries and determines when the user starts or stops speaking.

```python
silero.VAD.load(
    min_silence_duration=0.1
)
```

The configured minimum silence duration helps detect pauses in conversational speech.

**Speech-to-Text — AssemblyAI**

AssemblyAI converts incoming audio into text for further processing.

```python
assemblyai.STT(
    word_boost=["Supabase"]
)
```

Domain-specific word boosting helps improve recognition of technical terminology such as Supabase.

### Phase 3: LLM Reasoning & Tool Routing

The transcribed user query is passed to OpenAI GPT-4o.

```python
openai.LLM(model="gpt-4o")
```

The model determines which action is appropriate based on the user's intent.

| User Intent | Execution Path |
|---|---|
| General conversation | Direct LLM response |
| Current information | Firecrawl web retrieval |
| Database information | Supabase MCP tools |
| Database operations | Available MCP function tools |

The agent can use external tool results as additional context before generating its final response.

### Phase 4: External Tool Execution

The agent supports two primary external tool integrations.

#### Live Web Retrieval — Firecrawl

Firecrawl retrieves fresh information from web sources.

The `firecrawl_search` function performs the following operations:

- Constructs a web search request.
- Retrieves relevant web content.
- Extracts text and Markdown content.
- Returns retrieved information to the language model.

Blocking Firecrawl operations are executed using Python's asynchronous executor to avoid blocking the main event loop.

```python
asyncio.get_event_loop().run_in_executor(...)
```

#### Database Operations — Supabase MCP

The Model Context Protocol provides a standardized interface for connecting the agent to external database tools.

The agent launches the Supabase MCP server using Node.js and `npx`.

```bash
npx @supabase/mcp-server-supabase@latest
```

Communication between the agent and the MCP server is established through `StdioTransport`.

The agent discovers available tools dynamically and exposes them to GPT-4o through LiveKit function tools.

### Phase 5: Voice Response Generation

After processing the user query and any required tool results, GPT-4o generates a context-aware response.

OpenAI Text-to-Speech converts the response into natural audio.

```python
openai.TTS(voice="ash")
```

The generated audio is streamed back to the user through the LiveKit room.

---

## 🔌 Dynamic MCP Tool Discovery

One of the core technical components of the project is the dynamic MCP-to-LiveKit tool bridge.

Instead of manually implementing every external database tool, the agent discovers tools exposed by the MCP server and converts them into compatible LiveKit function tools.

### MCP Tool Integration Flowchart

```mermaid
flowchart TD
    A["Initialize MCPToolset"]
    B["Launch Supabase MCP Server"]
    C["Discover Tools<br/>server.list_tools()"]
    D["Read Tool JSON Schema"]
    E["Filter Unsupported Tools"]
    F["Normalize Tool Parameters"]
    G["Generate Typed Python Signature"]
    H["Generate Tool Docstring"]
    I["Wrap with LiveKit function_tool"]
    J["Register Tools with Agent"]
    K["GPT-4o Tool Selection"]
    L["server.direct_call_tool()"]
    M["MCP Tool Result"]
    N["Return Context to LLM"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N

    style A fill:#2563eb,color:#fff
    style C fill:#7c3aed,color:#fff
    style I fill:#0891b2,color:#fff
    style K fill:#c2410c,color:#fff
    style N fill:#15803d,color:#fff
```

### Tool Bridge Responsibilities

- Discover available MCP tools through `server.list_tools()`.
- Extract tool descriptions and JSON input schemas.
- Convert schema properties into typed Python function parameters.
- Generate Google-style function docstrings.
- Wrap MCP operations as LiveKit `@function_tool` functions.
- Execute selected tools using `server.direct_call_tool(...)`.
- Return tool results to the language model.

### Tool Filtering & Normalization

The current implementation intentionally:

- Excludes the `deploy_edge_function` tool.
- Normalizes the `list_tables` tool so its `schemas` parameter defaults to an empty list.

This demonstrates how external tool schemas can be adapted for compatibility with an agent framework.

Excluding one tool does not, by itself, make the remaining database tools read-only or safe for unrestricted public access.

---

## 🎯 Example Use Cases

| User Voice Query | Expected Agent Action |
|---|---|
| "What is the latest news in artificial intelligence?" | Retrieve live web information |
| "Explain how the Model Context Protocol works." | Generate a conversational explanation |
| "What tables are available in my database?" | Invoke the Supabase MCP tool |
| "Show me the schema of my database." | Retrieve database metadata |
| "How many records are in the customers table?" | Execute an available database query tool |
| "Summarize the information you found." | Generate a contextual response |

These are illustrative use cases. Database operations depend on the connected project, available tools, and configured permissions.

---

## 📂 Project Structure

```text
MCP-VOICE-AGENT/
│
├── agent.py
│   # Main LiveKit voice agent
│   # Speech processing pipeline
│   # GPT-4o reasoning engine
│   # Firecrawl web retrieval
│   # Dynamic MCP tool discovery
│   # MCP-to-LiveKit tool bridge
│
├── requirements.txt
│   # Python dependencies
│
├── setup.sh
│   # Unix/macOS setup script
│
├── .env.example
│   # Environment variable template
│
├── .env
│   # Local credentials (gitignored)
│
├── .gitignore
│   # Git exclusion rules
│
└── README.md
    # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

Before running the project, ensure that you have:

- Python 3.10 or higher (Python 3.12 verified)
- Node.js and npm
- `npx` available on your system
- A working microphone and audio output device
- LiveKit account or self-hosted server
- OpenAI API key
- AssemblyAI API key
- Firecrawl API key
- Supabase personal access token

### Step 1: Clone the Repository

Clone the repository from GitHub and navigate into the project directory.

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows PowerShell**

```powershell
.\venv\Scripts\Activate.ps1
```

**Windows CMD**

```cmd
venv\Scripts\activate.bat
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

Verify Node.js and npx installation:

```bash
node --version
npm --version
npx --version
```

### Step 4: Configure Environment Variables

Create a `.env` file using the provided template.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS**

```bash
cp .env.example .env
```

Configure the required credentials:

```dotenv
# LiveKit Configuration
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret

# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key

# AssemblyAI Configuration
ASSEMBLYAI_API_KEY=your_assemblyai_api_key

# Supabase MCP Configuration
SUPABASE_ACCESS_TOKEN=your_supabase_access_token

# Firecrawl Configuration
FIRECRAWL_API_KEY=your_firecrawl_api_key
```

**Important:** Never commit your `.env` file or actual API credentials to GitHub.

### Step 5: Download Required Model Files

```bash
python agent.py download-files
```

This pre-downloads supported local plugin model files, including those required by Silero VAD.

### Step 6: Start the Voice Agent

**Option A — Development Mode**

```bash
python agent.py dev
```

Starts the agent in development mode with automatic reloading.

**Option B — Console Mode**

```bash
python agent.py console
```

Runs the agent locally for terminal-based audio or text testing.

**Option C — Production Mode**

```bash
python agent.py start
```

Starts the LiveKit agent worker in production mode.

---

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `LIVEKIT_URL` | LiveKit WebSocket server URL |
| `LIVEKIT_API_KEY` | LiveKit authentication key |
| `LIVEKIT_API_SECRET` | LiveKit authentication secret |
| `OPENAI_API_KEY` | GPT-4o and text-to-speech access |
| `ASSEMBLYAI_API_KEY` | Real-time speech transcription |
| `SUPABASE_ACCESS_TOKEN` | Supabase MCP server authentication |
| `FIRECRAWL_API_KEY` | Web search and crawling access |

The application validates the Firecrawl API key and Supabase access token during startup.

### Obtain API Credentials

| Service | Platform |
|---|---|
| LiveKit | [LiveKit Cloud](https://cloud.livekit.io/) |
| OpenAI | [OpenAI Platform](https://platform.openai.com/) |
| AssemblyAI | [AssemblyAI](https://www.assemblyai.com/) |
| Supabase | [Supabase Dashboard](https://supabase.com/dashboard) |
| Firecrawl | [Firecrawl](https://www.firecrawl.dev/) |

---

## 📜 Available Commands

| Command | Description |
|---|---|
| `python agent.py dev` | Start development mode |
| `python agent.py console` | Run local console testing |
| `python agent.py start` | Start production worker |
| `python agent.py connect` | Connect to a specific LiveKit room |
| `python agent.py download-files` | Download required plugin model files |
| `python agent.py --help` | Display available CLI commands |

---

## 🧠 Core Technical Concepts

### Agentic AI

Unlike conventional conversational systems, an agentic AI system can select and execute external tools based on user intent.

The voice agent uses GPT-4o to determine when external information or database operations are necessary.

### Model Context Protocol (MCP)

MCP is a standardized protocol for connecting AI applications with external tools and data sources.

In this project, MCP provides the integration layer between the voice agent and Supabase database tools.

### Dynamic Function Calling

The agent dynamically converts MCP tool definitions into executable Python functions.

This approach reduces the need to manually implement individual tool integrations and enables the agent to discover capabilities exposed by the connected MCP server.

### Real-Time Voice Pipeline

The voice pipeline combines multiple specialized components:

| Component | Responsibility |
|---|---|
| WebRTC | Real-time audio communication |
| Silero VAD | Speech boundary detection |
| AssemblyAI | Audio-to-text transcription |
| GPT-4o | Reasoning and tool selection |
| OpenAI TTS | Text-to-audio generation |

Together, these components enable conversational interaction with external tools.

### Asynchronous Processing

External API requests can introduce delays into real-time applications.

The project uses asynchronous execution and an executor for blocking Firecrawl operations, helping maintain responsiveness during external tool calls.

---

## ⚡ Technical Highlights

- Developed a real-time conversational AI architecture integrating speech recognition, LLM reasoning, and speech synthesis.
- Implemented dynamic MCP tool discovery and JSON Schema-to-Python function conversion.
- Integrated Supabase database tools through a standardized MCP communication layer.
- Built an intelligent tool-routing mechanism using GPT-4o function calling.
- Integrated Firecrawl for live web retrieval and external context generation.
- Used asynchronous execution to offload blocking web retrieval operations.
- Configured domain-specific speech recognition through AssemblyAI word boosting.
- Supported local development, console testing, and production worker execution through LiveKit Agents.

---

## 🔐 Security & Configuration

The agent connects to external services and potentially sensitive database resources. Appropriate security controls are essential before public deployment.

Recommended security practices:

- Store all API credentials in environment variables.
- Exclude `.env` files from version control.
- Use project-scoped and read-only MCP access wherever possible.
- Apply least-privilege permissions to database operations.
- Introduce explicit user confirmation for destructive or write operations.
- Validate tool arguments before execution.
- Treat retrieved web content and tool outputs as untrusted data.
- Implement safeguards against prompt injection.
- Pin MCP server and dependency versions for reproducible deployments.
- Introduce authentication, rate limiting, and audit logging.

These recommendations represent additional hardening measures, not a claim that every safeguard is currently implemented.

---

## 🧪 Troubleshooting

| Issue | Recommended Solution |
|---|---|
| Missing API key error | Verify that `.env` exists and contains valid credentials |
| `npx` not found | Install Node.js and verify system PATH |
| MCP server fails to start | Check Node.js, Supabase token, and server configuration |
| LiveKit connection failure | Verify WebSocket URL and authentication credentials |
| Microphone not detected | Check operating system microphone permissions |
| Voice transcription failure | Verify AssemblyAI credentials and audio input |
| Web retrieval failure | Check Firecrawl credentials and API limits |
| TTS generation failure | Verify OpenAI credentials and service availability |

---

## 📊 Evaluation & Performance

The following metrics can be used to evaluate the voice agent's reliability and conversational performance.

| Metric | Purpose |
|---|---|
| End-to-End Latency | Time between user speech and agent response |
| Time to First Audio | Time until the agent begins speaking |
| Speech Recognition Accuracy | Accuracy of user transcription |
| Tool Selection Accuracy | Correct identification of the required tool |
| Tool Execution Success Rate | Percentage of successful external tool calls |
| Database Query Accuracy | Correctness of database-related results |
| Task Completion Rate | Percentage of successfully completed user requests |
| Cost per Conversation | Combined inference and external API costs |

Formal benchmark results have not yet been provided. These metrics define a proposed evaluation framework for future testing.

---

## 🔮 Future Enhancements

- **Interactive Web Dashboard:** Build a Next.js frontend with microphone controls, live transcripts, and conversation history.
- **Visual Tool Execution:** Display which tools the agent invokes and their execution status.
- **Multi-MCP Server Integration:** Extend support to GitHub, Slack, Notion, and other external tools.
- **Conversational Memory:** Introduce persistent session context and personalized interactions.
- **Human-in-the-Loop Approval:** Require confirmation before sensitive database operations.
- **Multi-Agent Architecture:** Introduce specialized agents for research, database operations, and task execution.
- **RAG Integration:** Connect internal documents and knowledge bases for grounded responses.
- **Observability Dashboard:** Track latency, token usage, tool failures, and conversation costs.
- **Automated Agent Evaluation:** Create reproducible benchmarks for tool selection, task completion, and response quality.
- **Prompt Injection Protection:** Introduce input validation and tool-level security policies.
- **Multilingual Voice Support:** Expand conversational capabilities across multiple languages.
- **Docker Deployment:** Package the agent and its dependencies for reproducible deployment.

---

## 🎯 Project Objective

The objective of MCP-Powered Voice Agent is to demonstrate how real-time conversational AI can move beyond traditional question answering and interact with external systems through standardized tool interfaces.

By combining **voice AI, agentic reasoning, dynamic tool discovery, live web retrieval, and Model Context Protocol**, the project establishes a foundation for building intelligent voice-driven automation systems.

---

## 🙏 Acknowledgements

This project builds upon the open-source MCP Voice Agent example from the [AI Engineering Hub](https://github.com/patchy631/ai-engineering-hub/tree/main/mcp-voice-agent).

Special thanks to the open-source communities behind LiveKit, Model Context Protocol, Supabase, Firecrawl, and Silero.

---

## 📄 License

Refer to the original project's license and retain any required attribution and license notices when redistributing or modifying its source code.

---

## 👨‍💻 Developer

**Harsh Gharewal**

AI Engineering | Agentic AI | Software Development

- [Portfolio](https://harshgharewal.vercel.app/)
- [GitHub](https://github.com/Harsh-Gharewal/)
- [LinkedIn](https://www.linkedin.com/in/harsh-gharewal/)

---

<div align="center">

**Building intelligent systems beyond traditional conversational AI.**

</div>