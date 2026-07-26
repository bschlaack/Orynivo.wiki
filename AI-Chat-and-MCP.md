# AI Chat and MCP

## Embedded AI Chat

Orynivo can connect to OpenAI-compatible `/v1/chat/completions` endpoints,
including local providers such as LM Studio and Ollama. Configure:

- endpoint URL
- optional API key
- model name
- maximum output tokens

The chat streams responses and can call enabled Orynivo tools directly.

## MCP server

The embedded MCP server binds only to localhost and exposes its endpoint at:

```text
http://localhost:49200/mcp
```

The port and individual tool availability are configurable under
**Settings → Integration → MCP Server**.

## Tool categories

Tools cover playback, queue management, library search, playlists, playback
history, current time, and controlled web browsing.

Remote Orynivo tracks are represented to models by opaque `orynivo://`
references. API keys in queue and now-playing URLs are redacted before tool
output reaches a model.

## Web browsing

Page fetching permits only HTTP/HTTPS text content and applies SSRF protection,
connect-time address validation, redirect, response-size, and timeout limits.
SearXNG search is optional and explicitly configured by the user.
