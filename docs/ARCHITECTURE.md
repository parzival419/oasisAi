# OasisAI — Architecture Overview

## Design Philosophy

OasisAI is built around three core principles:

1. **Self-hosted first** — Core operations run entirely on private infrastructure. No conversation data, memory, or infrastructure details leave the network.

2. **Separation of concerns** — The AI brain (conversation, memory, reasoning) and the automation hands (command execution, monitoring, integrations) operate independently. This allows each layer to be upgraded, replaced, or scaled without affecting the other.

3. **Human-readable state** — Memory, persona, and configuration are stored in plain Markdown and YAML files. No opaque databases for critical state. Everything is auditable, version-controllable, and manually editable.

## System Components

### Agent Runtime
The central orchestrator that manages conversations, maintains persistent memory, handles tool routing, and serves as the Discord gateway. Responsible for persona enforcement, context compression, and session management.

### Inference Engine
A dedicated machine running local LLM models via an OpenAI-compatible API. Model selection is optimized for the balance between capability, context window requirements, and inference speed on consumer hardware.

### Automation Engine
A separate workflow automation platform handles structured tasks: scheduled health checks, multi-step command sequences, external API integrations, and alert routing. Triggered by webhooks, cron schedules, or Discord commands.

### Mesh VPN
A zero-config mesh network connects all managed machines — local and remote — under stable, persistent IP addresses. Enables secure remote management without port forwarding, dynamic DNS, or traditional VPN infrastructure.

### Chat Interface
Discord serves as the primary interface with native threading, reactions, file sharing, and mobile access. The assistant creates threads automatically for organized conversation history.

## Data Flow

```
User Message (Discord)
       │
       ▼
 Gateway Service ──────── Persona (SOUL.md)
       │                  Memory (MEMORY.md, USER.md)
       │                  Tool Definitions
       ▼
 Agent Runtime
       │
       ├── Memory Query ──── Persistent memory store
       ├── Terminal Call ──── SSH to managed machines
       ├── Automation ────── Webhook to workflow engine
       └── Direct Response
       │
       ▼
 Discord Thread (formatted response)
```

## Memory Architecture

OasisAI uses a layered memory system:

- **Persona Layer** — Defines identity, behavioral rules, and infrastructure knowledge. Loaded fresh on every message.
- **Long-term Memory** — Accumulated facts about the user, their environment, and project history. Persists across sessions.
- **User Profile** — Structured data about the primary user. Automatically maintained.
- **Session Context** — Conversation history within the current session. Compressed when approaching context limits.

All memory layers are stored as human-readable Markdown files that can be directly inspected and edited.

## Security Model

- All LLM inference runs locally — no data sent to external AI providers for core operations
- SSH access to managed machines uses key-based authentication
- Discord gateway authenticates against an allowlist of authorized user IDs
- Tailscale provides WireGuard-based encryption for all cross-network traffic
- Sensitive credentials stored in environment files excluded from version control
- Tool execution follows an approval workflow for destructive operations

## Scalability Considerations

The architecture is designed to scale from a single home lab to multi-client managed service deployments:

- Each client network connects via the mesh VPN with isolated access controls
- Monitoring workflows can be templated and deployed per-client
- Memory and persona configurations are per-instance
- The inference engine can be shared across instances or dedicated per-deployment

---

*This document provides a high-level architectural overview. Implementation details, configurations, and deployment procedures are maintained internally by Stage One Cloud.*
