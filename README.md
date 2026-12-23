# Sweeppea MCP Server — Documentation

> **Version:** 1.26.0 | **Tools:** 117 | **Categories:** 21 | **Protocol:** MCP 2026-07-28

Sweeppea MCP Server is a Model Context Protocol (MCP) server for AI-powered sweepstakes management. It provides 117 tools across 21 categories to manage sweepstakes, participants, official rules, winners, billing, calendar events, support tickets, and more — all accessible through any MCP-compatible AI client via Streamable HTTP transport.

> **Availability:** This MCP server is available exclusively for Sweeppea clients in the United States and Canada.

---

## Quick Start

### Claude Code (CLI)

```bash
claude mcp add sweeppea https://mcp.sweeppea.com/ \
  --transport http \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Connection Details

| Property | Value |
|---|---|
| Endpoint | `https://mcp.sweeppea.com/` |
| Protocol | MCP 2026-07-28 (Streamable HTTP); 2025-11-25 and earlier also supported |
| Auth | Bearer token (Sweeppea API key) |
| Format | JSON-RPC 2.0 |

---

## Tool Categories

| # | Category | Tools | Description |
|---|---|---|---|
| 1 | [Account](./01-account-tools.md) | 4 | Profile, business info, plan details, health check |
| 2 | [Sweepstakes](./02-sweepstakes-tools.md) | 7 | Create, update, clone, pause, delete sweepstakes |
| 3 | [Participants](./03-participant-tools.md) | 6 | Add, search, list, count, delete participants |
| 4 | [Entry Page](./04-entry-page-tools.md) | 3 | Form fields, settings, configuration |
| 5 | [Groups](./05-group-tools.md) | 4 | Participant segmentation and organization |
| 6 | [Notes](./06-notes-tools.md) | 5 | Encrypted notes management |
| 7 | [Calendar](./07-calendar-tools.md) | 5 | Campaign milestone calendar events |
| 8 | [Rules](./08-rules-tools.md) | 5 | Official rules documents and wizard |
| 9 | [Billing & Wallet](./09-billing-wallet-tools.md) | 4 | Usage, wallet and billing transactions, data transfer |
| 10 | [Support Tickets](./10-support-ticket-tools.md) | 8 | Create and manage support requests, add notes to open tickets |
| 11 | [Winners](./11-winner-tools.md) | 5 | Draw winners, schedule drawings |
| 12 | [Documentation](./12-documentation-tools.md) | 1 | Search help articles |
| 13 | [Utilities](./13-utility-tools.md) | 5 | States, ZIP codes, area codes, countries, timezones |
| 14 | [To-Do](./14-todo-tools.md) | 4 | Internal task management (admin only) |
| 15 | [Testing](./15-testing-tools.md) | 1 | Connection verification |
| 16 | [Files](./16-file-tools.md) | 5 | Upload, list, delete, share files, and generate short-lived URLs |
| 17 | [Invoices](./17-invoice-tools.md) | 5 | Create, list, update, cancel and delete invoices (account-gated module) |
| 18 | [Surveys](./18-survey-tools.md) | 7 | Surveys attached to sweepstakes: questions, responses, reports (account-gated module) |
| 19 | [Codes & Coupons](./19-codes-tools.md) | 14 | Import or generate codes, assign, redeem, settings and delivery (account-gated module) |
| 20 | [Messaging](./20-messaging-tools.md) | 12 | Campaigns, delivery reports, suppression list and direct messages (account-gated module) |
| 21 | [Drip Campaigns](./21-drip-campaigns-tools.md) | 7 | Automated email/SMS sequences: read, report, enrollments, pause, resume, remove a contact (account-gated module) |

---

## Platform Setup

See [Platform Setup Guide](./platform-setup.md) for configuration instructions for:
- Claude Code (CLI)
- Claude Desktop / Cowork
- Cursor
- Windsurf
- GitHub Copilot (VS Code)
- Gemini CLI
- Agent Zero
- Antigravity by Google

---

## Legal & Compliance

See [Legal Compliance Guide](./legal-compliance.md) for:
- Mandatory checklist for a legally compliant sweepstakes
- AMOE requirements
- State registration and bonding rules
- Industry-specific restrictions (alcohol, cannabis)

The server also publishes these rules as a skill, `sweeppea-compliance`. Clients that support MCP skills load it on their own; any other client can read it with `resources/read` at `skill://sweeppea-compliance/SKILL.md`.

---

## AI Agent Operational Guide

See [AI Agent Guide](./ai-agent-guide.md) for:
- Step-by-step workflow for AI agents
- Critical guardrails and prohibited promotions
- Automatic compliance decisions
- Tool chaining best practices

---

## Useful Links

- **MCP Docs (Web):** https://mcpdocs.sweeppea.com/
- **MCP Endpoint:** https://mcp.sweeppea.com/
- **Sweeppea Platform:** https://www.sweeppea.com
- **Tool Showcase:** https://mcpdocs.sweeppea.com/showcase.html

---

## The Sweeppea Developer Ecosystem

Three clients, one platform, one API key — all of them talk to the Sweeppea REST API v3.

| | For | Docs |
|---|---|---|
| **MCP Server** | AI assistants (Claude, Cursor, Windsurf, Gemini CLI…) | https://mcpdocs.sweeppea.com/ |
| **CLI** | Your shell and CI — `npx @sweeppea/cli` | https://clidocs.sweeppea.com/ |
| **REST API v3** | Direct HTTP integration (OpenAPI spec included) | https://apidocs.sweeppea.com/ |
