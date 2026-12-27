# Agentic AI Sales Automation

[![n8n](https://img.shields.io/badge/Orchestration-n8n-EA4B71)](https://n8n.io/)
[![AI](https://img.shields.io/badge/AI-OpenAI%20%7C%20OpenRouter-412991)](https://openai.com/)
[![CRM](https://img.shields.io/badge/CRM-Pipedrive-2D2D2D)](https://www.pipedrive.com/)
[![Voice](https://img.shields.io/badge/Voice-ElevenLabs-000000)](https://elevenlabs.io/)

> An end-to-end, event-driven sales automation portfolio project that combines specialized AI agents, MCP research tools, CRM operations, email drafting, calendar scheduling, and voice-agent workflows.

## Project Overview

This repository implements a multi-agent sales system using n8n. A Business Development Manager orchestrates five specialized sub-agents to turn a prospect profile into researched leads, structured CRM records, and personalized outreach drafts. Separate voice-driven workflows allow an ElevenLabs Account Executive to record a prospective deal and schedule a demo.

The implementation is designed to separate responsibilities:

- **Research:** discover prospects and supporting information.
- **Enrichment:** infer structured lead details and likely contact information.
- **CRM operations:** normalize and create organization, person, and lead records.
- **Outreach:** retrieve CRM contacts and create draft emails without sending them.
- **Voice operations:** capture a caller's name, create or locate a Pipedrive deal, check calendar availability, and schedule a demo.

## Business Objectives

- Accelerate prospect discovery from an uploaded or watched Ideal Customer Profile.
- Standardize lead data before it enters Pipedrive.
- Reduce repetitive CRM and outreach preparation work.
- Give a voice agent direct, tool-based access to CRM and calendar workflows.
- Keep outbound sending under human control by creating Gmail drafts rather than sending email.
- Produce structured, machine-readable outcomes for downstream workflow decisions.

## Technology Stack

| Area | Technology |
|---|---|
| Workflow orchestration | n8n |
| AI agent framework | n8n LangChain nodes |
| Language models | OpenAI chat model nodes; OpenRouter for the prospecting sub-agent |
| External research | Firecrawl MCP and Hunter.io MCP |
| CRM | Pipedrive organizations, persons, leads, and deals |
| Outreach | Gmail OAuth and Gmail draft creation |
| Document ingestion | Google Drive Trigger and n8n Extract from File for PDFs |
| Calendar | Google Calendar availability and event creation |
| Voice | ElevenLabs Account Executive voice agent |
| Notifications | Pushover nodes |
| Structured outputs | n8n Structured Output Parser |

## Architecture at a Glance

```mermaid
flowchart LR
    PDF["ICP PDF in Google Drive"] --> GDT["Google Drive Trigger"]
    GDT --> DL["Download PDF"]
    DL --> EXT["Extract Text"]
    EXT --> BDM["Business Development Manager"]
    BDM --> PROSPECT["Prospecting Sub-Agent"]
    PROSPECT --> FIRE["Firecrawl MCP"]
    PROSPECT --> HUNTER["Hunter.io MCP"]
    BDM --> REVOPS["RevOps Sub-Agent"]
    REVOPS --> PIPEDRIVE["Pipedrive CRM"]
    BDM --> SDR["SDR Sub-Agent"]
    SDR --> PIPEDRIVE
    SDR --> GMAIL["Gmail Drafts"]

    CALL["ElevenLabs Voice Agent"] --> DEAL["Deal Recording Webhook"]
    CALL --> DEMO["Demo Booking Webhook"]
    DEAL --> PIPEDRIVE
    DEMO --> CAL["Google Calendar"]
```

## Multi-Agent Workflow

### Business Development Manager

The **Business Development Manager** is the portfolio's top-level orchestrator. It watches a configured Google Drive folder for newly created files, downloads the file, extracts PDF text, and sends that text to an AI agent. The agent uses the extracted Ideal Customer Profile to call:

1. **Prospecting Sub-Agent** once to research potential customers.
2. **RevOps Sub-Agent** once per discovered prospect to create CRM records.
3. **SDR Sub-Agent** once to draft outreach for CRM contacts.

The workflow also uses structured success/output fields and Pushover branches to indicate success or a condition requiring attention.

### Specialized Sub-Agents

| Sub-agent | Responsibility | Core integrations |
|---|---|---|
| **Prospecting** | Converts a prospecting query into up to five qualified prospect records with names, companies, roles, predicted emails, and rationale. | OpenRouter, Firecrawl MCP, Hunter.io MCP |
| **RevOps** | Converts free-form lead descriptions into structured name, company, role, and email fields; creates Pipedrive organization, person, and lead records. | OpenAI, Pipedrive |
| **SDR** | Retrieves Pipedrive person records and creates HTML Gmail drafts for every person. Drafts are not sent automatically. | OpenAI, Pipedrive, Gmail |
| **Deal Recording** | Receives a caller name through a webhook, searches Pipedrive persons, matches a duplicate where needed, and creates a deal for the matched person. | ElevenLabs webhook, OpenAI, Pipedrive, Pushover |
| **Demo Booking** | Receives caller name and requested timeslot, checks Google Calendar availability, creates a 30-minute event when available, and returns a structured success summary. | ElevenLabs webhook, OpenAI, Google Calendar, Gmail |

## External Integrations

### MCP: Firecrawl and Hunter.io

The prospecting sub-agent exposes two MCP client tools:

- **Firecrawl MCP** performs internet search and website scraping using a Firecrawl API key embedded in the n8n variable-based MCP endpoint.
- **Hunter.io MCP** provides contact discovery and likely-email capabilities through bearer authentication.

The agent has a 30-iteration limit and is instructed to return five prospects in a structured JSON shape. Credentials are configured in n8n rather than committed to workflow JSON.

### Pipedrive and Gmail Outreach

The RevOps sub-agent creates:

1. A Pipedrive organization.
2. A Pipedrive person associated with the organization.
3. A Pipedrive lead associated with both records.

The SDR sub-agent reads Pipedrive person records and invokes the Gmail draft tool for each contact. It creates HTML drafts attributed to the configured sender and includes the Pipedrive contact email as the draft recipient. The repository's implementation explicitly does not send outreach.

### ElevenLabs Voice Agent

The supplied ElevenLabs configuration describes an Account Executive agent for AccountAI:

- Voice platform: ElevenLabs
- Model: DeepSeek Flash 4.1
- Voice: Eric
- Language: English

The agent greets callers, captures a first and last name, records a potential Pipedrive deal, asks for a preferred timeslot, and attempts demo booking. It uses:

- `deal_recording` → Pipedrive deal-recording n8n webhook
- `demo_booking` → Google Calendar demo-booking n8n webhook

The ElevenLabs tool definitions use placeholder webhook URLs and must be updated for each deployed n8n instance.

## Event-Driven PDF Ingestion

The Business Development Manager starts on Google Drive `fileCreated` events for a specific watched folder. n8n downloads the new file and uses Extract from File with its PDF operation. The extracted text becomes the AI agent's ICP input.

The agent then coordinates sub-agents and returns structured workflow outcomes. The prospecting and lead transformation stages use structured output parsers, providing consistent JSON fields for code and downstream n8n nodes.

## Workflow Screenshots

### Business Development Manager

![Business Development Manager workflow](screenshots/business-development-manager.png)

### Prospecting Sub-Agent

![Prospecting sub-agent workflow](screenshots/prospecting-sub-agent.png)

### RevOps Sub-Agent

![RevOps sub-agent workflow](screenshots/revops-sub-agent.png)

### SDR Sub-Agent

![SDR sub-agent workflow](screenshots/sdr-sub-agent.png)

### Deal Recording Sub-Agent

![Deal recording sub-agent workflow](screenshots/deal-recording-sub-agent.png)

### Demo Booking Sub-Agent

![Demo booking sub-agent workflow](screenshots/demo-booking-sub-agent.png)

## Repository Structure

```text
agentic-ai-sales-automation/
├── workflows/
│   ├── Business Development Manager.json
│   ├── prospecting sub-agent.json
│   ├── Revops-Sub-Agent.json
│   ├── SDR Sub-Agent.json
│   ├── Deal Recording Sub-Agent.json
│   └── Demo Booking Sub-Agent.json
├── elevenlabs/
│   ├── agent-instructions.md
│   ├── deal-recording-tool.json
│   └── demo-booking-tool.json
├── screenshots/
│   └── six workflow screenshots
└── docs/
    ├── architecture.md
    └── setup-guide.md
```

## Getting Started

See the **[Setup Guide](docs/setup-guide.md)** for n8n installation, workflow import, credential configuration, webhook deployment, and ElevenLabs setup.

Architecture and data-flow detail is available in **[Architecture](docs/architecture.md)**.

## Security and Credential Handling

- Never commit API keys, OAuth secrets, bearer tokens, or private webhook endpoints.
- Use n8n credential records and n8n variables for integration configuration.
- The workflow exports contain credential names and sanitized or placeholder values, not secrets.
- Add webhook authentication and an allowlist in front of production voice/webhook endpoints.
- Restrict Pipedrive, Google, Gmail, Hunter.io, Firecrawl, and ElevenLabs permissions to the minimum required scope.
- Review outreach drafts before sending and keep PII, customer data, and call information out of logs where possible.

For production hardening and deployment considerations, see [Architecture](docs/architecture.md).

## Potential Future Enhancements

- Add explicit webhook authentication and request signing.
- Add CRM deduplication and owner assignment rules.
- Persist an audit trail for each lead and outreach draft.
- Add human approval before creating CRM leads or scheduling external meetings.
- Expand calendar conflict handling, timezone normalization, and alternate-slot suggestions.
- Add structured logging, retry policies, dead-letter handling, and per-workflow monitoring.
- Parameterize the watched Drive folder, model choices, sender identity, notification recipients, and demo duration.
- Add automated tests for structured outputs and representative call/PDF payloads.
- Extend prospect scoring and opt-out/compliance workflows.

## Acknowledgment

This project was inspired by and built while learning from Ed Donner's Udemy course, **"AI Builder: Create Agents, Voice Agents & Automations in n8n."**
