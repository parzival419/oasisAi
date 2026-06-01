# Changelog

All notable milestones for OasisAI are documented here.

## [0.3.0] — 2026-05-31

### Added
- Tailscale mesh VPN integration on server node
- Remote terminal execution via Discord (in progress)
- Tool loop guardrails to prevent runaway agent behavior
- Terminal command rules in persona configuration

### Changed
- Migrated from n8n-only pipeline to hybrid architecture (Hermes + n8n)
- Updated memory files with Tailscale networking details
- Optimized agent iteration limits for tool-calling workflows

## [0.2.0] — 2026-05-30

### Added
- Hermes Agent as primary AI runtime (replacing stateless n8n pipeline)
- Persistent memory system (MEMORY.md, USER.md)
- Custom persona via SOUL.md with infrastructure knowledge
- Discord gateway as systemd service (survives reboots)
- Automatic thread creation in Discord
- Context compression for long conversations
- Session reset on inactivity and daily schedule

### Fixed
- Python_tag tool-call syntax leaking into Discord responses
- Memory toolset not loaded for Discord platform
- Context window configuration for local models on Ollama

### Removed
- bridge.js Discord relay (replaced by Hermes gateway)
- Direct n8n-to-Discord pipeline for AI responses (kept for automation)

## [0.1.0] — 2026-05-29

### Added
- Initial n8n webhook pipeline (Discord → Ollama → Discord)
- bridge.js Discord message relay
- Ollama inference integration with Mercury
- OasisAI persona system prompt
- Response sanitization (newline handling, character limits)

### Fixed
- Ollama endpoint pointing to wrong machine
- Missing Content-Type header in HTTP Request node
- Webhook body nested under body.message
- Discord output node using hardcoded test message
- Cross-node expression references failing in live execution
- AI responses breaking JSON formatting
- Discord 2000 character limit overflow
