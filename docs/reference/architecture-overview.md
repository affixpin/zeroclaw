# ZeroClaw Architecture Overview

ZeroClaw is a **Rust-first autonomous agent runtime** — a system that connects
an LLM (like Claude, GPT-4, Gemini, or a local Ollama model) to messaging
platforms, tools, persistent memory, and even hardware peripherals. It runs as
a CLI, an HTTP gateway, or a long-running daemon.

---

## How It Works (End-to-End)

```
User sends message (Telegram / Discord / Slack / CLI / HTTP API)
        │
        ▼
┌───────────────┐
│   Channel     │  Receives the message, extracts sender + content
└──────┬────────┘
       │
       ▼
┌───────────────┐
│  Memory Recall│  Searches persistent memory for relevant context
└──────┬────────┘
       │
       ▼
┌───────────────┐
│  Agent Loop   │  Builds system prompt → calls LLM → parses tool calls
│  (max 10 iter)│  → executes tools → feeds results back → repeats
└──────┬────────┘
       │
       ▼
┌───────────────┐
│  Channel Send │  Delivers the final response back to the user
└──────┬────────┘
       │
       ▼
┌───────────────┐
│  Memory Save  │  Auto-stores the conversation for future recall
└───────────────┘
```

### Step by Step

1. **Message arrives** through a Channel (Telegram bot, Discord webhook,
   Slack app, CLI stdin, or the HTTP gateway).
2. **Memory recall** fetches the most relevant past entries for context
   (hybrid keyword + vector search).
3. **System prompt** is assembled: agent identity, recalled memories,
   available tool specs, and optional hardware/RAG context.
4. **Agent loop** sends the conversation history to the LLM provider.
   The LLM can return plain text (done) or tool calls (keep going).
5. **Tool execution**: each requested tool runs (with security checks),
   and results are appended to the conversation history.
6. **Loop repeats** until the LLM stops requesting tools or the iteration
   limit is hit.
7. **Response delivered** back through the originating channel.
8. **Memory auto-save** stores the exchange for future context.

---

## Core Architecture: Traits All the Way Down

Every major subsystem is defined by a Rust **trait** (interface). You extend
ZeroClaw by implementing a trait and registering it in the corresponding
factory. This keeps the core small and the extensions pluggable.

| Subsystem        | Trait              | Location                        | What It Does                             |
|------------------|--------------------|---------------------------------|------------------------------------------|
| **Providers**    | `Provider`         | `src/providers/traits.rs`       | LLM API abstraction (chat, stream, tools)|
| **Channels**     | `Channel`          | `src/channels/traits.rs`        | Messaging platform I/O                   |
| **Tools**        | `Tool`             | `src/tools/traits.rs`           | Capabilities the agent can invoke        |
| **Memory**       | `Memory`           | `src/memory/traits.rs`          | Persistent context storage & recall      |
| **Observers**    | `Observer`         | `src/observability/traits.rs`   | Telemetry, metrics, logging              |
| **Runtime**      | `RuntimeAdapter`   | `src/runtime/traits.rs`         | Platform capability declarations         |
| **Peripherals**  | `Peripheral`       | `src/peripherals/traits.rs`     | Hardware board integration               |

---

## Subsystem Details

### Providers (`src/providers/`)

Uniform interface over 15+ LLM backends:

- **OpenAI** (GPT-4, o-series)
- **Anthropic** (Claude)
- **Google Gemini**
- **Ollama** (local models)
- **OpenRouter**, **Azure OpenAI**, **AWS Bedrock**, **Fireworks**,
  **Together**, **DeepSeek**, **Qwen**, **MiniMax**, **Groq**, **Cerebras**,
  **Kimi**

Key capabilities declared per provider: native tool calling, vision,
prompt caching, streaming. A factory function (`create_provider`) dispatches
on a string name from config.

### Channels (`src/channels/`)

20+ messaging platform integrations:

- Telegram, Discord, Slack, WhatsApp, Matrix, Signal, IRC
- Email, Bluesky, Reddit, Lark, DingTalk, WeCom, and more

Each channel implements `listen()` (receive) and `send()` (reply), plus
optional features like typing indicators, message drafts, reactions, and
threading. The orchestrator runs channels concurrently with per-sender
conversation history, automatic reconnection with exponential backoff, and
health heartbeats.

### Tools (`src/tools/`)

~50 tools the agent can invoke:

| Category    | Examples                                                  |
|-------------|-----------------------------------------------------------|
| **Shell**   | Execute commands, git operations                          |
| **File**    | Read, write, edit, glob search, content search            |
| **Memory**  | Store, recall, forget entries                             |
| **Browser** | Web fetch, web search, screenshots                        |
| **HTTP**    | Arbitrary API requests                                    |
| **Cloud**   | Google Workspace, Microsoft 365, Notion                   |
| **Cron**    | Schedule recurring tasks                                  |
| **Hardware**| GPIO read/write, sensor reads, PWM control                |
| **MCP**     | External tool servers via Model Context Protocol          |

Each tool receives a `SecurityPolicy` reference and respects workspace
boundaries, tool freezes, and domain restrictions.

### Memory (`src/memory/`)

Multiple backends with a unified store/recall/forget interface:

- **SQLite** — local, zero-config
- **Lucid** — hybrid SQLite + vector search (default recommended)
- **Markdown** — human-readable flat files
- **PostgreSQL** — distributed deployments
- **Qdrant** — dedicated vector database

Memory entries are categorized (Core, Daily, Conversation, Custom) and
optionally session-scoped. The recall path uses relevance scoring, and
a hygiene system handles retention and consolidation.

### Gateway (`src/gateway/`)

An **Axum-based HTTP/WebSocket server** for programmatic access:

- REST endpoints for chat, memory, tool invocation
- WebSocket and SSE streaming for real-time responses
- Device pairing protocol (cryptographic binding before access)
- Sliding-window rate limiting per IP
- 64 KB body limit, 30s request timeout, HSTS headers

### Security (`src/security/`)

Multi-layered security model:

- **Autonomy levels**: Supervised (approval required), Autonomous, Restricted
- **Workspace boundaries**: directory confinement for file operations
- **Sandboxing**: Docker, Firejail, Bubblewrap, or Landlock (auto-detected)
- **E-Stop**: emergency tool freeze, domain block, network kill, or full shutdown
- **Secrets**: encrypted credential storage, credential scrubbing from outputs
- **Prompt guard**: token limit safety, injection detection
- **Audit**: security event logging
- **IAM**: role-based access control, OIDC integration

### Runtime (`src/runtime/`)

Declares what the execution environment can do:

- **Native** — full shell, filesystem, long-running processes
- **Docker** — containerized with explicit resource limits
- **Serverless** — restricted, time-limited, no shell

Tools query runtime capabilities and disable themselves when unsupported.

### Peripherals (`src/peripherals/`)

Hardware board integration:

- **STM32 Nucleo** (serial over USB)
- **Raspberry Pi GPIO** (sysfs/libgpiod)
- **Arduino Uno** (serial)
- **ESP32** (serial)

Connected boards expose tools (GPIO, ADC, PWM, I2C/SPI sensors) that merge
into the agent's tool registry. A RAG system provides pin aliases and
datasheet context.

### Observability (`src/observability/`)

Pluggable telemetry:

- **Log** — structured logging
- **Verbose** — pretty console output
- **Prometheus** — metrics scraping endpoint
- **OpenTelemetry** — OTLP export
- **Noop** — production default (no overhead)

Tracked events: agent start/end, LLM requests/responses, tool calls,
channel messages, cache hits, errors. Metrics include latency, token usage,
active sessions, queue depth.

---

## Execution Modes

| Mode            | Command                        | Description                                         |
|-----------------|--------------------------------|-----------------------------------------------------|
| **Interactive** | `zeroclaw agent`               | REPL-style chat in the terminal                     |
| **One-shot**    | `zeroclaw agent -m "query"`    | Single question, printed answer, exit               |
| **Gateway**     | `zeroclaw gateway start`       | HTTP/WS server for API access                       |
| **Daemon**      | `zeroclaw daemon`              | Supervised: gateway + channels + cron + heartbeats  |
| **Channel**     | `zeroclaw channel start`       | Run specific channel listeners                      |
| **Memory**      | `zeroclaw memory list`         | Query/manage persistent memory                      |
| **Cron**        | `zeroclaw cron list`           | Manage scheduled autonomous tasks                   |
| **Peripheral**  | `zeroclaw peripheral list`     | Manage hardware boards                              |
| **Service**     | `zeroclaw service install`     | OS-level daemon (systemd/launchd)                   |

---

## Configuration

TOML-based configuration with sections for every subsystem:

```toml
[agent]
model = "claude-sonnet-4-20250514"
temperature = 0.7
max_iterations = 10

[provider.anthropic]
api_key = "sk-..."

[memory]
backend = "lucid"

[channels.telegram]
token = "..."

[security]
autonomy = "autonomous"
```

`zeroclaw onboard` provides a guided setup wizard for first-time
configuration.

---

## Key Design Decisions

- **Trait-driven extensibility**: every subsystem is an interface, not a
  concrete implementation. Adding a new LLM provider or messaging platform
  is implementing a trait and registering it.
- **Async-first on Tokio**: all I/O is non-blocking. Channels, tools, and
  providers run concurrently.
- **Security by default**: every tool receives a security policy. Credentials
  are scrubbed from outputs. Sandboxing is auto-detected.
- **Context window management**: automatic history compaction keeps the
  conversation within token budgets.
- **Streaming everywhere**: SSE/WebSocket for the gateway, draft updates
  for channels, chunked deltas for real-time feedback.
