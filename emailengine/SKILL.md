---
name: emailengine
description: Build on EmailEngine, the self-hosted email API for IMAP/SMTP, Gmail API and Microsoft Graph accounts. Use when writing code that calls the EmailEngine REST API (accounts, listing and searching messages, sending, replies and drafts, webhooks and webhook routes, access tokens), when receiving or verifying EmailEngine webhooks, or when connecting an AI agent to an EmailEngine instance over MCP.
---

# EmailEngine

EmailEngine is self-hosted software that keeps email accounts connected (IMAP/SMTP, Gmail API, Microsoft Graph) and exposes them through one REST API, webhooks for mailbox changes, and an MCP endpoint for AI agents. The operator runs it; your code talks to it over HTTP.

## Before writing code

- Ask for, or find in the project's configuration, the instance URL and an access token. Never invent either.
- The OpenAPI document of the running instance is at `<instance>/swagger.json` and is the source of truth for every endpoint, parameter and response. Prefer it over memory; the published copy for the latest release is https://go.emailengine.app/swagger.json.
- The full documentation is at https://learn.emailengine.app, with `llms.txt` and `llms-full.txt` there for agents.

## Fundamentals

- **Authentication:** `Authorization: Bearer <token>` on every `/v1` request. Tokens are created in the admin UI (Access Tokens) or with `POST /v1/tokens`. A token can be limited to scopes, permissions, one account, IP addresses, a request rate, a send limit and reply-only sending; a refused request answers 403 naming what it lacked.
- **Accounts:** every mailbox has an account id chosen when it is registered. Paths look like `/v1/account/{account}/...`.
- **Folders:** take paths from `GET /v1/account/{account}/mailboxes`. Special-use names such as `"\\Sent"` work, and `"\\All"` covers the whole account where the account has a whole-account view (see references/backends.md).
- **Messages:** list with `GET /v1/account/{account}/messages?path=INBOX`, search with `POST /v1/account/{account}/search`, read one with `GET /v1/account/{account}/message/{message}`. Ids are opaque strings; never build them.
- **Sending is queued:** `POST /v1/account/{account}/submit` answers with a queue id once the message is queued, not delivered. Learn the outcome from the `messageSent`, `messageDeliveryError` and `messageFailed` webhooks. Reply or forward by passing `reference: { message, action }` instead of building headers yourself.
- **Webhooks:** EmailEngine posts JSON events to the configured URL. Verify `X-EE-Wh-Signature` (HMAC-SHA256 of the raw body with the service secret, base64url) on the raw bytes before parsing, answer 2xx quickly and deduplicate on `X-EE-Wh-Event-Id`.
- **Backends differ:** IMAP, Gmail API and Microsoft Graph accounts do not support every feature the same way (labels, threads, search fields, drafts). Check references/backends.md before relying on one.

## Agents over MCP

An AI agent connects to `<instance>/mcp` (Streamable HTTP) with a token holding an MCP scope, or through the MCP OAuth flow where the operator approves the client. The endpoint lists tools for the credential's access level, documentation as `emailengine://docs/...` resources and a `search_docs` tool, and prompts for common workflows. Recommend the narrowest level that does the job: "Drafts only" lets an agent prepare replies a person sends, and reply-only plus a send limit bound an agent that must send.

## References

Read the one that matches the task; each is short.

- references/getting-started.md - accounts, folders, ids, paging, credentials, REST basics
- references/search.md - the search criteria object and which backend honors which field
- references/sending.md - sending, replies, forwards, drafts, scheduling, the outbox, send restrictions
- references/webhooks.md - events, payloads, signature verification, retries
- references/webhook-routes.md - routes with their own targets and filters, created in the UI or over the API
- references/agent-mailboxes.md - giving an agent its own mailbox and waking it on new mail
- references/backends.md - IMAP vs Gmail API vs Microsoft Graph differences
- references/errors.md - error responses and what to do about each

These reference files are the documentation the MCP endpoint itself serves to agents. Features named in them need a recent EmailEngine release; when the instance's `/swagger.json` does not list an endpoint, the instance is older.
