# Changelog

## [v0.3.1](https://github.com/runapi-ai/grok/releases/tag/v0.3.1) - 2026-12-09

### Fixed
- Document per-model Anthropic Messages and Gemini contents support across grok-4.5, grok-4.6, grok-4.7, and grok-4.20-0309-non-reasoning.


## [v0.3.0](https://github.com/runapi-ai/grok/releases/tag/v0.3.0) - 2026-09-30

### Added
- Add Grok 4.7 through Responses with text input, streaming function tools, structured output, and low through xhigh reasoning.


## [v0.2.7](https://github.com/runapi-ai/grok/releases/tag/v0.2.7) - 2026-09-29

### Added
- grok-4.7 joins the supported model table, documented for Chat Completions and Responses with low through xhigh reasoning and function tools, and for Anthropic Messages and Gemini contents through the compatibility reference.

### Changed
- Grok 4.6 Responses now accepts the hosted web_search tool alongside function tools, so Codex CLI works with Grok 4.6.

### Removed
- grok-4.3 (retired 2026-09-28) is no longer listed; requests for it return 410 model_retired.
  Migration: Use grok-4.5 or grok-4.6 through Chat Completions or Responses instead of grok-4.3.


## [v0.2.6](https://github.com/runapi-ai/grok/releases/tag/v0.2.6) - 2026-09-28

### Fixed
- Document Grok 4.6 Chat Completions with streaming function tools, tool results, and reasoning controls alongside Responses.


## [v0.2.5](https://github.com/runapi-ai/grok/releases/tag/v0.2.5) - 2026-08-21

### Added
- Document Grok 4.6 image input, structured output, reasoning levels, function tools, streaming completion, and unsupported hosted tools, file input, and stateful continuation.


## [v0.2.4](https://github.com/runapi-ai/grok/releases/tag/v0.2.4) - 2026-08-17

### Added
- Document Grok 4.6 image input, structured output, reasoning levels, function tools, streaming completion, and unsupported hosted tools, file input, and stateful continuation.


## [v0.2.3](https://github.com/runapi-ai/grok/releases/tag/v0.2.3) - 2026-08-12

### Changed
- Document Grok authentication, request, result verification, and stop boundaries in the primary recipe, with compatibility protocols loaded only when required.


## [v0.2.2](https://github.com/runapi-ai/grok/releases/tag/v0.2.2) - 2026-08-10

### Changed
- Complete marketplace distribution for the RunAPI Grok skill.


## [v0.2.1](https://github.com/runapi-ai/grok/releases/tag/v0.2.1) - 2026-07-21

### Added
- Document Grok 4.3 and 4.5 Responses requests, structured output, function tools, and streaming.


## [v0.2.0](https://github.com/runapi-ai/grok/releases/tag/v0.2.0) - 2026-07-20

### Added
- Add Grok 4.5 chat, streaming, reasoning, function tool, and structured output guidance.
