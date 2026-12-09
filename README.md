<p align="center">
  <a href="https://github.com/runapi-ai/grok">
    <h3 align="center">Grok API Skill for RunAPI</h3>
  </a>
</p>

<p align="center">
  Call Grok 4.5, 4.6, and 4.7 with OpenAI-compatible clients through RunAPI.
</p>

<p align="center">
  <a href="https://runapi.ai/models/grok"><strong>Model Reference</strong></a> |
  <a href="https://github.com/runapi-ai/grok"><strong>Skill Repo</strong></a> |
  <a href="https://runapi.ai/models"><strong>All Models</strong></a>
</p>

<div align="center">

[![skills.sh](https://www.skills.sh/b/runapi-ai/grok)](https://www.skills.sh/runapi-ai/grok/grok)
[![ClawHub](https://img.shields.io/badge/ClawHub-runapi--grok-111827)](https://clawhub.ai/runapi-ai/runapi-grok)
[![License](https://img.shields.io/github/license/runapi-ai/grok)](https://github.com/runapi-ai/grok/blob/main/LICENSE)

</div>
<br/>

Configure the official OpenAI SDK or any compatible client with
`https://runapi.ai/v1`, send an exact Grok model id, and use one RunAPI balance
for chat, Responses, reasoning, tools, structured output, and streaming. Grok 4.6 and 4.7 are available through Chat Completions and Responses;
`grok-4.20-0309-non-reasoning` supports Chat Completions, Responses, and
Anthropic Messages (not Gemini `contents`); Grok 4.5 and 4.7 also serve the
Anthropic Messages and Gemini compatibility interfaces. This skill teaches
Claude Code, Codex, Gemini CLI, Cursor, and 50+ agents how to wire Grok
requests through RunAPI.

The canonical agent file is `skills/grok/SKILL.md`.

## Install the skill

```bash
npx skills add runapi-ai/grok -g
```

Or paste this prompt to your AI agent:

```text
Install the grok skill for me:

1. Clone https://github.com/runapi-ai/grok
2. Copy the skills/grok/ directory into your
   user-level skills directory (e.g. ~/.claude/skills/
   for Claude Code, ~/.codex/skills/ for Codex).
3. Verify that SKILL.md is present.
4. Confirm the install path when done.
```

## Use Grok on RunAPI

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_RUNAPI_TOKEN",
    base_url="https://runapi.ai/v1",
)

response = client.chat.completions.create(
    model="grok-4.5",
    messages=[{"role": "user", "content": "Review this rollout plan."}],
    reasoning_effort="high",
)
print(response.choices[0].message.content)
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_RUNAPI_TOKEN",
  baseURL: "https://runapi.ai/v1",
});

const response = await client.chat.completions.create({
  model: "grok-4.5",
  messages: [{ role: "user", content: "Review this rollout plan." }],
  reasoning_effort: "high",
});
console.log(response.choices[0].message.content);
```

This Grok 4.6 Responses example uses structured input and requests strict JSON.
No additional `test` field is part of the RunAPI request contract:

```python
response = client.responses.create(
    model="grok-4.6",
    input=[{
        "role": "user",
        "content": [{
            "type": "input_text",
            "text": "Return the highest rollout risk and its severity.",
        }],
    }],
    stream=False,
    reasoning={"effort": "xhigh"},
    text={
        "format": {
            "type": "json_schema",
            "name": "rollout_risk",
            "strict": True,
            "schema": {
                "type": "object",
                "properties": {
                    "risk": {"type": "string"},
                    "severity": {"type": "string", "enum": ["low", "medium", "high"]},
                },
                "required": ["risk", "severity"],
                "additionalProperties": False,
            },
        }
    },
)
print(response.output_text)
print(response.usage)
```

## Protocol compatibility

Grok 4.6 is available through RunAPI's OpenAI-compatible Chat Completions and
Responses interfaces only (it does not serve Anthropic Messages or Gemini
`contents`). Grok 4.6 Chat clients can use `reasoning_effort: high`,
`max_completion_tokens: 64000`, streaming, and function tools; include the
assistant's `tool_calls` and a matching `tool_call_id` for each tool result when
continuing a conversation.
Grok 4.7 accepts plain text only through Chat Completions, Responses,
Anthropic-compatible Messages, and Gemini `contents`; reasoning controls,
tools, structured output, and media input are not yet verified for it.
`grok-4.20-0309-non-reasoning` accepts plain text without reasoning controls
through Chat Completions, Responses, and Anthropic Messages (not Gemini
`contents`).
Grok 4.5 serves Chat Completions, Responses, Messages, and Gemini `contents`.
Use the exact protocol supported by the selected model.

Get a RunAPI API Key at <https://runapi.ai/api_keys>.

## Supported Grok models

| Model ID | Notes |
|---|---|
| `grok-4.20-0309-non-reasoning` | Verified text workloads without reasoning controls; Chat Completions, Responses, and Messages (no Gemini contents) |
| `grok-4.7` | Text through Chat Completions, Responses, Anthropic Messages, or Gemini contents; no reasoning controls, tools, structured output, or media input yet |
| `grok-4.6` | Chat Completions and Responses, four reasoning levels, streaming function tools and tool history; Responses image input and structured output |
| `grok-4.5` | Chat, coding, reasoning, tools, and structured output |

## References

- Grok API on RunAPI: <https://runapi.ai/models/grok>
- Provider page: <https://runapi.ai/providers/xai>
- Browse all models: <https://runapi.ai/models>

## Agent rules

- Keep API keys in `OPENAI_API_KEY` or a secret manager.
- Use the exact model id `grok-4.20-0309-non-reasoning`, `grok-4.5`, `grok-4.6`, or `grok-4.7`.
- Add `input_image` with a public `image_url` for Grok 4.6 image understanding; send text only to Grok 4.7.
- Grok 4.6 Responses accepts `function` tools and the hosted `web_search` tool (billed per call), so Codex CLI works with it.
- Do not send `input_file` or state fields such as `previous_response_id` for Grok 4.6 or 4.7.
- Send plain text to Grok 4.7 on every protocol; do not add reasoning controls, tools, or structured output yet.
- For Responses streams, wait for `response.completed`, terminal `usage`, and `[DONE]`.
- Link to the matching catalog variant page for pricing: <https://runapi.ai/models/grok/4.5>, <https://runapi.ai/models/grok/4.6>, or <https://runapi.ai/models/grok/4.7>.

## License

Licensed under the Apache License, Version 2.0.
