# Architecture

This document describes the implementation in the repository, including orchestration boundaries, event flows, integrations, structured data, and security considerations.

## System Context

The system has one n8n orchestration control plane and two primary entry paths:

1. **Document-driven prospecting:** a PDF file is created in Google Drive, triggering the Business Development Manager.
2. **Voice-driven sales operations:** ElevenLabs calls n8n webhooks for deal recording and demo scheduling.

```mermaid
flowchart TB
    subgraph External["External Channels"]
        DRIVE["Google Drive"]
        CALLER["Caller"]
        ELEVEN["ElevenLabs Voice Agent"]
    end

    subgraph N8N["n8n Orchestration"]
        BDM["Business Development Manager"]
        PROS["Prospecting Sub-Agent"]
        REV["RevOps Sub-Agent"]
        SDR["SDR Sub-Agent"]
        DEAL["Deal Recording Sub-Agent"]
        DEMO["Demo Booking Sub-Agent"]
    end

    subgraph Services["Business Services"]
        FIRE["Firecrawl MCP"]
        HUNT["Hunter.io MCP"]
        CRM["Pipedrive"]
        MAIL["Gmail"]
        CAL["Google Calendar"]
        PUSH["Pushover"]
    end

    DRIVE -->|"PDF fileCreated event"| BDM
    BDM --> PROS
    PROS --> FIRE
    PROS --> HUNT
    BDM --> REV
    REV --> CRM
    BDM --> SDR
    SDR --> CRM
    SDR --> MAIL

    CALLER --> ELEVEN
    ELEVEN -->|"deal_recording POST"| DEAL
    ELEVEN -->|"demo_booking POST"| DEMO
    DEAL --> CRM
    DEMO --> CAL
    DEAL --> PUSH
    DEMO --> MAIL
    BDM --> PUSH
```

## Component Architecture

### Business Development Manager

The workflow file `workflows/Business Development Manager.json` contains:

- A Google Drive Trigger configured for file creation in a specific watched folder.
- A Google Drive download operation.
- Extract from File with the PDF operation.
- A LangChain AI agent using an OpenAI chat model.
- Three n8n workflow tools for the prospecting, RevOps, and SDR sub-agents.
- A structured output parser.
- Conditional success handling and Pushover notifications.

The agent's instructions define an ordered process: generate a prospecting query from the ICP text, call the prospecting sub-agent, store each result using RevOps, and then call SDR once.

### Prospecting Sub-Agent

The workflow `workflows/prospecting sub-agent.json` accepts a `query` input and uses:

- OpenRouter chat model.
- An MCP client for the Firecrawl endpoint.
- An MCP client for Hunter.io.
- A structured output parser that requires a `prospects` array.

Each prospect includes `firstname`, `lastname`, `company`, `role`, `email`, and `rationale`. Firecrawl supports web discovery/scraping, and Hunter.io supports contact and likely-email discovery.

### RevOps Sub-Agent

The workflow `workflows/Revops-Sub-Agent.json` accepts a free-form `sales_lead_description`. An OpenAI agent and structured parser normalize it into:

```json
{
  "name": "Full name",
  "company": "Company name",
  "role": "Job title",
  "email": "Email address"
}
```

It then creates Pipedrive data in this order:

```mermaid
flowchart LR
    DESCRIPTION["Lead Description"] --> AGENT["AI Normalizer"]
    AGENT --> JSON["Structured Lead JSON"]
    JSON --> ORG["Pipedrive Organization"]
    JSON --> PERSON["Pipedrive Person"]
    ORG --> LEAD["Pipedrive Lead"]
    PERSON --> LEAD
```

The person receives the normalized email. The lead is associated with the created organization and person IDs.

### SDR Sub-Agent

The workflow `workflows/SDR Sub-Agent.json` uses an AI agent, Pipedrive person retrieval, and Gmail draft creation.

The agent reads all Pipedrive person records and creates an HTML draft for each person. It instructs the model to:

- Use the person's Pipedrive email as the recipient.
- Write a concise draft for AccountAI's accounting software.
- Include the configured call number for interested recipients.
- Avoid unsupported product claims.
- Create drafts only, never send them.

### Deal Recording Sub-Agent

The workflow `workflows/Deal Recording Sub-Agent.json` receives a POST containing `name` at a n8n webhook. Its OpenAI agent searches Pipedrive for matching persons and returns `found`, `id`, `company`, and `name`.

If a person is found, the workflow creates a Pipedrive deal titled with the person's name and may send a Pushover success/attention notification. If no person is found, the current implementation does not create a deal.

```mermaid
sequenceDiagram
    participant V as ElevenLabs Voice Agent
    participant W as Deal Recording Webhook
    participant AI as n8n AI Agent
    participant P as Pipedrive

    V->>W: POST name
    W->>AI: Caller name
    AI->>P: Retrieve persons
    P-->>AI: Candidate records
    AI-->>W: Structured found/id/name/company
    alt Person found
        W->>P: Create deal associated with person
        P-->>W: Deal result
    else Person not found
        W-->>V: No matching person
    end
```

### Demo Booking Sub-Agent

The workflow `workflows/Demo Booking Sub-Agent.json` receives `name` and `timeslot` on a webhook. It uses an OpenAI agent with Google Calendar availability and event creation tools.

The agent:

- Checks whether the requested timeslot is available.
- Uses a default 30-minute duration.
- Creates a calendar event only if the slot is available.
- Returns `{ "success": true/false, "summary": "..." }`.
- Triggers a Gmail notification based on the outcome.
- Responds to the ElevenLabs webhook with the summary.

```mermaid
sequenceDiagram
    participant V as ElevenLabs Voice Agent
    participant W as Demo Booking Webhook
    participant AI as n8n AI Agent
    participant C as Google Calendar

    V->>W: POST name and timeslot
    W->>AI: Booking request
    AI->>C: Check availability
    C-->>AI: Available or unavailable
    alt Available
        AI->>C: Create 30-minute demo event
        C-->>AI: Event result
        AI-->>W: success=true and summary
    else Unavailable
        AI-->>W: success=false and reason
    end
    W-->>V: Summary text
```

## Document-Driven Data Flow

```mermaid
flowchart TD
    A["PDF created in watched Google Drive folder"] --> B["Google Drive Trigger"]
    B --> C["Download file"]
    C --> D["Extract PDF text"]
    D --> E["Business Development Manager prompt"]
    E --> F["Prospecting Sub-Agent"]
    F --> G["Structured prospect array"]
    G --> H{"For each prospect"}
    H --> I["RevOps Sub-Agent"]
    I --> J["Pipedrive organization"]
    I --> K["Pipedrive person"]
    I --> L["Pipedrive lead"]
    L --> M["SDR Sub-Agent"]
    M --> N["Gmail HTML drafts"]
```

The PDF text is fed directly into the top-level agent. Structured output parsers are used at the prospecting, RevOps, Business Development Manager, deal-recording, and demo-booking stages to make workflow decisions and tool calls predictable.

## ElevenLabs Integration

The ElevenLabs agent instructions define an account-executive role and two webhook tools:

| Tool | n8n workflow | Input |
|---|---|---|
| `deal_recording` | `Deal Recording Sub-Agent.json` | Caller name |
| `demo_booking` | `Demo Booking Sub-Agent.json` | Caller name and requested timeslot |

The voice agent is configured to collect a full name before deal recording and to prefer a 2 PM PT weekday timeslot. Tool definitions contain placeholder URLs and no authorization header, so deployment requires replacing the URLs and adding authentication appropriate to the environment.

## MCP Integration

The prospecting sub-agent uses n8n MCP client nodes:

- Firecrawl is reached through an n8n variable-based URL.
- Hunter.io is reached through the MCP endpoint with bearer authentication.
- MCP tool availability depends on the credentials/configuration made available to each n8n instance.

The MCP clients make external research capabilities available to the language model as tools. The model remains responsible for producing the final structured five-prospect response.

## Security Architecture

### Credential Management

n8n credentials are used for:

- OpenAI
- OpenRouter
- Pipedrive
- Gmail
- Google Drive
- Google Calendar
- Pushover
- Hunter.io bearer authentication

Firecrawl uses an n8n variable in the MCP endpoint. Repository exports should contain credential references and placeholders, never secret values.

The `.gitignore` excludes `.env`, `.env.*`, virtual environments, logs, IDE configuration, and local configuration artifacts.

### Webhook Security

The repository's exported ElevenLabs tool definitions currently contain placeholder webhook URLs and the n8n webhook nodes do not include an exported authorization scheme. These endpoints should not be deployed without adding at least one production control:

- n8n Header Auth or another supported authentication mechanism.
- A secret query or header value that is validated in a pre-processing node.
- A signing mechanism shared between ElevenLabs/n8n and a strict HMAC validation step.
- Network-level restrictions where the deployment permits them.

The generated webhook path should be treated as sensitive. Do not publish test or production webhook URLs in screenshots, source, issues, or documentation.

### Data Handling

- Prefer least-privilege OAuth scopes for Gmail, Drive, and Calendar.
- The SDR workflow creates drafts rather than sending messages, keeping outbound review under human control.
- Candidate PII should be minimized in prompt logs and notification text.
- Pipedrive write operations should use a dedicated integration account or least-privilege access.
- Review MCP and model-provider retention policies before processing regulated or confidential prospect data.
- Rotate credentials and remove stale integration access during offboarding.

## Reliability and Failure Boundaries

The repository exports include success-structured fields and Pushover/Gmail branches, but do not define a complete production retry or dead-letter strategy.

For a hardened deployment, treat these boundaries explicitly:

- Validate webhook payload shape before AI processing.
- Retry transient provider/API failures with bounded retry counts.
- Separate retryable service failures from invalid user input or unavailable calendar slots.
- Log workflow and provider identifiers without secret or PII values.
- Use monitoring/alerting for webhook failures and CRM write failures.
- Avoid duplicate Pipedrive writes with external-id or deduplication rules.

## Repository-Owned Assets

The implementation and visual evidence are separated into:

- `workflows/` — n8n workflow exports.
- `elevenlabs/` — agent role instructions and sanitized tool definitions.
- `screenshots/` — workflow diagrams captured from n8n.
- `docs/` — architecture and setup documentation.
