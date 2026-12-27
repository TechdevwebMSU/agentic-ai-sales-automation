# Setup Guide

This guide describes how to deploy the repository's n8n workflows and configure the ElevenLabs voice agent. The workflow JSON files are exports and contain integration references, workflow IDs, placeholder URLs, and placeholders that must be reselected or replaced in your n8n instance.

## Prerequisites

Before importing the workflows, prepare:

- An n8n instance (self-hosted or n8n Cloud).
- n8n LangChain and MCP client nodes available in the instance.
- An OpenAI account and API credential.
- An OpenRouter account and API credential.
- Pipedrive account and API credential.
- Google OAuth access for Google Drive, Gmail, and Google Calendar.
- Firecrawl API access.
- Hunter.io API/bearer access.
- An ElevenLabs account.
- Pushover access if you want to retain the notification branches.

Do not assume the workflow exports will activate successfully before credentials and node references are reconnected.

## 1. Clone the Repository

```bash
git clone https://github.com/TechdevwebMSU/agentic-ai-sales-automation.git
cd agentic-ai-sales-automation
```

Review the repository before deployment:

```text
workflows/                  n8n workflow exports
elevenlabs/                 voice-agent instructions and sanitized tool definitions
screenshots/                workflow screenshots
docs/                       documentation
```

## 2. Configure n8n Credentials

Create credentials from the n8n Credentials screen. Use dedicated credentials with only the access needed for this project.

| Credential | Use |
|---|---|
| OpenAI API | Top-level manager and RevOps, SDR, deal, and demo agents |
| OpenRouter API | Prospecting sub-agent |
| Pipedrive API | CRM organizations, persons, leads, and deals |
| Gmail OAuth2 | Gmail draft and notification nodes |
| Google Drive OAuth2 | PDF-triggered Drive file listing/download |
| Google Calendar OAuth2 | Availability checks and demo event creation |
| Pushover | Success/attention notifications |
| Hunter.io bearer auth | Hunter MCP client |

After creating credentials, open each workflow and reselect the matching credential on its provider nodes. The names shown in an export are not automatically transferred to a new n8n instance.

### Pipedrive

In Pipedrive, provide API access and verify that the integration can:

- Read persons.
- Create organizations.
- Create persons.
- Create leads.
- Create deals.
- Associate a lead/deal with the intended person and organization.

Review field mappings after import. Pipedrive account-specific IDs and credentials must be configured locally.

### Google OAuth

Create OAuth credentials in Google Cloud or use the OAuth mechanism available in n8n, then authorize:

- Google Drive for the watched folder and file download.
- Gmail for draft creation and notification messages.
- Google Calendar for availability and event creation.

In the Business Development Manager workflow:

1. Open **Google Drive Trigger**.
2. Select the Drive credential.
3. Select the intended folder.
4. Keep `fileCreated` as the trigger event.

In the demo workflow:

1. Open both Google Calendar nodes.
2. Select the deployment's calendar.
3. Replace the placeholder or locally configured notification recipient.
4. Review the event location and duration.

### Firecrawl

Create an n8n variable named `FIRECRAWL_API_KEY`.

Set the value to the Firecrawl API key for this deployment. The prospecting workflow uses this pattern:

```text
https://mcp.firecrawl.dev/{{ $vars.FIRECRAWL_API_KEY }}/v2/mcp
```

Do not place the key directly in the workflow. Rotate or remove it if it appears in execution logs or screenshots.

### Hunter.io

Create or select a bearer-auth credential for the Hunter.io MCP client in `workflows/prospecting sub-agent.json`.

Use the MCP endpoint with the credential selected on the **MCP Client1** node. The deployment must permit the model to invoke only the Hunter operations needed for prospect discovery.

### Pushover

If Pushover is used, replace the `YOUR_PUSHOVER_USER_KEY` placeholders in the workflow exports and configure a Pushover API credential.

Pushover is optional for core CRM and voice behavior. The workflows contain notification branches, but these nodes can be disabled or removed if Pushover is not required.

## 3. Import the n8n Workflows

Import in this dependency order:

1. `workflows/prospecting sub-agent.json`
2. `workflows/Revops-Sub-Agent.json`
3. `workflows/SDR Sub-Agent.json`
4. `workflows/Business Development Manager.json`
5. `workflows/Deal Recording Sub-Agent.json`
6. `workflows/Demo Booking Sub-Agent.json`

For each workflow:

1. Open n8n.
2. Choose **Import from File**.
3. Select the JSON file.
4. Reconnect credentials.
5. Reconnect workflow-tool references to the imported workflow IDs.
6. Replace placeholder IDs, addresses, calendar values, folders, and URLs.
7. Run a test execution before activation.

The workflow-tool nodes in the Business Development Manager refer to workflow IDs that belong to the source instance. After importing the sub-agents, open each workflow-tool node and select the corresponding workflow in the current n8n instance.

## 4. Test the Document-Driven Workflow

1. Activate or test the three sub-agent workflows.
2. Activate or test the Business Development Manager.
3. Select a specific Google Drive folder in the trigger.
4. Add a PDF containing an ICP or prospective-company profile.
5. Confirm that the trigger detects the file.
6. Confirm that the PDF text is extracted.
7. Review the prospecting JSON.
8. Verify Pipedrive organization, person, and lead creation.
9. Inspect created Gmail drafts.

The SDR workflow is designed to create drafts, not send them. Verify recipient, subject, HTML body, and sender context before manually sending or enabling any future send behavior.

## 5. Deploy the ElevenLabs Webhooks

The voice workflow exports are deployed webhook workflows:

- `Deal Recording Sub-Agent.json`
- `Demo Booking Sub-Agent.json`

For each workflow:

1. Import the workflow.
2. Configure Pipedrive/OpenAI/Google/Gmail credentials.
3. Open the **Webhook** node.
4. Generate or choose the n8n webhook path.
5. Save the workflow.
6. Test using n8n's test URL, then activate for the production URL.

Do not copy private or test webhook URLs into Git, screenshots, or shared documentation.

Before exposing a production endpoint, add authentication. The repository tool definitions contain `auth_connection: null` and `request_headers: []`; they are intentionally sanitized and are not production authentication by themselves.

The ElevenLabs tool request bodies are:

```json
{
  "name": "Caller name"
}
```

for deal recording, and:

```json
{
  "name": "Caller name",
  "timeslot": "Preferred textual timeslot"
}
```

for demo booking.

## 6. Configure ElevenLabs

Use [`elevenlabs/agent-instructions.md`](../elevenlabs/agent-instructions.md) as the source for the voice agent role:

- Platform: ElevenLabs
- LLM: DeepSeek Flash 4.1
- Voice: Eric
- Language: English
- Role: Account Executive for AccountAI

Configure the agent in ElevenLabs:

1. Create or open a voice agent.
2. Set the agent's first message to:
   `Hi thanks for calling AccountAI. Who am I speaking with, please?`
3. Paste the system instructions from `elevenlabs/agent-instructions.md`.
4. Add the `deal_recording` webhook tool using `elevenlabs/deal-recording-tool.json` as a reference.
5. Add the `demo_booking` webhook tool using `elevenlabs/demo-booking-tool.json` as a reference.
6. Replace each example URL with the deployed n8n production webhook URL.
7. Configure the required authentication headers or n8n authentication mechanism.
8. Keep `name` and `timeslot` as dynamic tool inputs.
9. Test the agent in ElevenLabs with a call or supported simulator.
10. Verify Pipedrive deal creation and Google Calendar availability before publishing.

The supplied configuration expects deal recording immediately after the caller's name is known. Demo booking should pass a descriptive timeslot and allow the n8n agent to verify availability before scheduling.

## 7. Credential and Secret Safety

- `.env`, `.env.*`, local virtual environments, logs, IDE settings, and local configuration are ignored by Git.
- Store provider keys in n8n credentials or n8n variables.
- Do not store API keys in workflow sticky notes or node text.
- Do not commit Google identifiers, Pipedrive tokens, Pushover keys, Firecrawl keys, Hunter credentials, ElevenLabs keys, or webhook URLs.
- If the sanitized ElevenLabs JSON is imported, replace example URLs before use.
- Use least-privilege OAuth scopes and rotate credentials periodically.
- Treat call transcripts, names, email addresses, CRM notes, and calendar details as PII.

## 8. Security and Production Hardening

Before production use:

1. Add authentication to both voice webhooks.
2. Validate request method and body shape.
3. Reject unexpected names or invalid timeslots.
4. Add timezone handling and calendar conflict controls.
5. Add retry limits and monitoring.
6. Add CRM deduplication.
7. Restrict Gmail sending/draft permissions.
8. Restrict Google Drive trigger access to the intended folder.
9. Add audit logging that excludes secrets and unnecessary PII.
10. Review provider retention and model-privacy terms.

The checked-in workflows use Pushover and Gmail notification branches in some paths. Replace or remove sample recipients and placeholder keys before activation.

## 9. Troubleshooting

### Workflow tool cannot find a sub-agent

Reopen each workflow-tool node in the Business Development Manager and select the imported sub-agent workflow in the current n8n instance. Exported workflow IDs are instance-specific.

### Pipedrive records are not created

Verify the Pipedrive credential, API permissions, required fields, and organization/person/lead ID mappings. Execute the RevOps sub-agent independently and inspect its structured output.

### Gmail drafts are missing

Verify Gmail OAuth consent, the Gmail credential, and the Pipedrive `email` values. The SDR sub-agent must successfully retrieve all person records before creating drafts.

### Google Calendar does not find or create availability

Confirm the calendar selected in each node, OAuth permissions, timezone interpretation, and whether the timeslot has a valid start and end. The workflow creates a 30-minute event unless a duration is provided.

### ElevenLabs receives an error

Confirm the production n8n URL is active, the webhook node accepts POST, authentication matches the tool configuration, and the payload field names match `name` and `timeslot`.

### Firecrawl or Hunter.io returns no tools

Verify MCP endpoint availability, n8n MCP node support, the Firecrawl n8n variable, and Hunter bearer authentication.
