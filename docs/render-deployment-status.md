# Render Deployment Status

Last updated: 2026-12-08

This document records the Render deployment state of the portfolio's backend and agent projects. Secret values are intentionally not stored here.

## Deployment summary

| Project | Render service | Public URL | Status |
|---|---|---|---|
| Real Estate MCP Server | `real-estate-mcp` | https://real-estate-mcp-lq28.onrender.com/mcp | Live; Render hostname allowlist fixed; MCP initialize handshake still to be tested |
| Personal PDF Chatbot | `personal-pdf-chatbot` | https://personal-pdf-chatbot.onrender.com | Live; NVIDIA API key still required for chat |
| Diabetes API | `diabetes-api` | https://diabetes-api-bwxa.onrender.com | Live; `GET /health` verified |
| Multi AI Agent | `multi-ai-agent` | https://multi-ai-agent-0lxt.onrender.com | Live; login page verified |
| Business Chatbot | `AI-business-chatbot` | https://ai-business-chatbot-ek0o.onrender.com | Not healthy; invalid Supabase URL prevents startup |

## Per-project notes

### Real Estate MCP Server

- Transport: Streamable HTTP.
- MCP endpoint: `/mcp`.
- Intended client: MCP Inspector or another Streamable HTTP MCP client; this service does not include a standalone chat UI.
- Web-safe mode is enabled. Local document-ingestion and SQLite analysis-queue categories are disabled in web-safe mode.
- Anonymous requests receive the public role; private client-management tools remain role-restricted.
- Live integrations that incur provider charges are opt-in and remain disabled by default.
- Initial deployment succeeded, then the public `/mcp` endpoint returned `421 Invalid Host header` because FastMCP's default DNS-rebinding allowlist only accepts localhost. PR #17 added an allowlist for Render's `RENDER_EXTERNAL_HOSTNAME` and was merged; the follow-up deployment is live: https://github.com/kelly26ici/real-estate-mcp/pull/17
- A live GET to `/mcp` now passes host validation and returns the expected `406 Not Acceptable` because the probe did not send the MCP client's required `Accept: text/event-stream` header. A full MCP initialize/list-tools handshake still needs a real Streamable HTTP client.

### Personal PDF Chatbot

- Chainlit login page responds with HTTP 200.
- Login is configured for the demo account `recruiter`; use the deployment credentials supplied separately to the owner.
- Add `NVIDIA_API_KEY` in Render's Environment settings. Without it, the app can display its login page but cannot process PDF questions.
- Qdrant storage is local and session-scoped. Render's free filesystem is ephemeral, so uploaded document indexes are not durable across restarts or deployments.
- Chainlit is archived/upstream-maintenance-limited; this deployment is a portfolio demo rather than a long-term production recommendation.

### Diabetes API

- Deployment update succeeded.
- Health check verified: `GET https://diabetes-api-bwxa.onrender.com/health` returns HTTP 200 with `{"status":"ok","service":"diabetes-api"}`.
- Prediction route: `POST /diabetes_prediction`.
- This is a machine-learning demonstration API, not a clinically validated diagnostic service.

### Multi AI Agent

- Deployment update succeeded and the Chainlit login page responds with HTTP 200.
- Login is configured for the demo account `recruiter`; use the deployment credentials supplied separately to the owner.
- NVIDIA model credentials and Google token configuration are present in the service environment.
- Email-writing actions use human-in-the-loop approval. Gmail and Calendar actions are real external side effects; test cautiously with non-production accounts.
- Optional search providers without API keys are skipped at startup.

### Business Chatbot

- Existing `AI-business-chatbot` service was reused instead of creating a duplicate.
- The Render build now succeeds after correcting the unavailable `google-generativeai` pin to `0.8.6`.
- The app process still exits during startup because the configured `SUPABASE_URL` is invalid. Correct that value in Render's Environment settings, then redeploy.
- Add the matching Meta app secret as `WHATSAPP_APP_SECRET`. The updated webhook verifies Meta's `X-Hub-Signature-256` and rejects requests until this secret is configured.
- Required existing integration settings include Groq, Supabase, Upstash Redis, and WhatsApp Cloud API credentials.
- Health endpoint: `GET /health`; webhook endpoint: `/webhook`.

## Deployment code changes

The following deployment PRs were merged:

- Diabetes API: https://github.com/kelly26ici/diabetes-api/pull/2
- Business Chatbot: https://github.com/kelly26ici/business-chatbot/pull/1
- Personal PDF Chatbot: https://github.com/kelly26ici/personal-pdf-chatbot/pull/1
- Real Estate MCP Server: https://github.com/kelly26ici/real-estate-mcp/pull/16
- Multi AI Agent: https://github.com/kelly26ici/multi-ai-agent/pull/8

Business Chatbot dependency correction: commit https://github.com/kelly26ici/business-chatbot/commit/6eda5eb56379f2cea1cc690be3b678d089678aaf

## Workspace allocation

- Real Estate MCP Server: `dreamhomesellers`
- Personal PDF Chatbot: `Lavender`
- Existing Diabetes API and Business Chatbot: `Samantha`
- Existing Multi AI Agent: `multi-agent`

All new services were created on Render's free plan in the Frankfurt region. Existing services retain their configured regions. Free services can spin down when idle, and local filesystems are ephemeral.
