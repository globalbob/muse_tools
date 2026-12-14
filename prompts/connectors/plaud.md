---
title: Connect Plaud to Muse
version: 1.0.0
updated: 2026-12-14
target: Muse (Meta AI agent)
tested: yes
access: read-only
requires: Plaud account with Cloud Sync enabled
---

# Connect Plaud to Muse

Muse has no built-in Plaud connector. This prompt has Muse register a custom
connector that points at Plaud's official MCP server, then locks it to
read-only tools.

## Before you start

- Turn on Plaud Cloud Sync. Recordings will not appear without it.
- Your recordings pass through Plaud's MCP server, which Plaud hosts in the US.
- No secrets are in this prompt. Plaud uses OAuth with PKCE and dynamic client
  registration, so there is no client ID or secret to paste.

## Prompt

Copy everything inside the block below into Muse.

```text
Connect my Plaud account to Muse in one go. Muse has no built-in Plaud connector, so create a custom connector using Plaud's official MCP server.

Register it with these exact OAuth details:
- Provider name: plaud
- API host: mcp.plaud.ai
- Auth scheme: oauth2_code
- Issuer domain: mcp.plaud.ai
- Authorization URL: https://mcp.plaud.ai/authorize
- Token URL: https://mcp.plaud.ai/token
- Registration URL: https://mcp.plaud.ai/register (dynamic client registration)
- Resource: https://mcp.plaud.ai/mcp
- Token endpoint auth method: none (public client, PKCE)
- Scopes: openid profile

The issuer domain and scopes matter. Without them the connect page fails with "Missing required parameters."

Send me the secure connect link so I can sign in with my Plaud account and authorize. After I authorize:
1. Scaffold the connector docs for provider "plaud".
2. Build an MCP client helper for https://mcp.plaud.ai/mcp.
3. Run list-tools and allow only Plaud's read-only tools: get_current_user, list_files, get_file, get_note, get_transcript.
4. Verify the connection by listing my 5 most recent recordings and showing me their titles and dates.
5. Finish the connector doc with the connection details above so it can be reconnected later.

Note: Plaud Cloud Sync must be enabled on my account for recordings to appear. The connection is read-only: recordings, transcripts, summaries, and audio download links.
```

## What you should see

1. Muse replies with a connect link.
2. You sign in to Plaud and approve access.
3. Muse lists your 5 most recent recordings with titles and dates.

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Missing required parameters" on the connect page | Check that the issuer domain and scopes were included. |
| Connected, but no recordings | Turn on Plaud Cloud Sync and wait for a sync. |
| Muse calls a tool not on the list | Tell Muse to remove it. Only the 5 read-only tools should be allowed. |

## Revoke access

Ask Muse to remove the plaud connector. You can also sign out of the
connection from your Plaud account settings.

## Reference

- Plaud MCP docs: https://docs.plaud.ai/plaud-mcp-cli/mcp
