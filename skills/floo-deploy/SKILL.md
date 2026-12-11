---
name: floo-deploy
description: "Build and deploy a production web app with Floo via MCP: hosting, Postgres, auth, scheduled jobs and storage, managed through the remote Floo MCP server"
license: MIT
compatibility: [macOS, Linux]
user-invocable: true
metadata:
  version: 0.1.0
  author: Floo
  tags: [deployment, hosting, postgres, cron, mcp, floo]
  requires_tools: [memory, file, terminal]
  required_environment_variables:
    - name: FLOO_KEY
      prompt: "Your Floo API key"
      help_url: "https://getfloo.com/docs/guides/mcp"
---

# floo-deploy

This skill builds and runs a production web app on Floo through its remote
MCP server. Floo gives the app hosting, a managed Postgres database, sign-in
for people and agents, scheduled jobs, and file storage, so Hermes can ship
a working app instead of leaving a prototype on the local machine.

## Setup

Configure the Floo MCP server in `configs/hermes.yaml`, following the
`mcp.servers` example already in `configs/hermes.yaml.example`. Floo is a
remote server (Streamable HTTP), so there is no local command to run:

```yaml
mcp:
  servers:
    floo:
      url: https://api.getfloo.com/mcp
      headers:
        Authorization: "Bearer ${FLOO_KEY}"
```

Set `FLOO_KEY` to your Floo API key in the environment (or complete the
OAuth flow instead, if your Hermes build supports it for remote MCP
servers). Under a strict OpenShell policy, also allow outbound access to
`api.getfloo.com`.

## When to invoke

- When the user asks to build, deploy, or publish a web app, dashboard, or
  internal tool ("build me a tracker for X and put it online")
- When the user asks to add a database, sign-in, a scheduled job, or file
  storage to an app already running on Floo
- When the user asks for the status, URL, or logs of a Floo app

## Steps to execute

1. **Clarify the app**
   - Identify: what the app does, who uses it, what data it stores, and
     whether it needs sign-in, scheduled jobs, or file uploads
   - Check MEMORY.md for existing Floo apps, org, and naming conventions
   - If the scope is ambiguous, ask one clarifying question

2. **Check what already exists**
   - Use the Floo MCP tools to list the user's apps before creating a new
     one, so a redeploy updates the existing app instead of duplicating it
   - Record the app name and URL in memory once known

3. **Build the app**
   - Write the app code locally with the `file` and `terminal` tools
   - Keep secrets out of the code: pass them as Floo environment variables
     through the MCP tools, never commit them

4. **Deploy through Floo**
   - Create the app (or select the existing one) with the Floo MCP tools,
     attaching Postgres, auth, scheduled jobs, or storage only as needed
   - Deploy the code and wait for the deploy to report success
   - If the deploy fails, read the Floo logs, fix the cause, and redeploy;
     report the failure plainly if it cannot be fixed

5. **Confirm to user**
   - Report the live URL and what was provisioned (database, auth, jobs)
   - Note anything still needed, such as inviting users or setting a secret

6. **Remember it**
   - Record the app name, URL, and purpose in MEMORY.md so later requests
     ("update the tracker", "check the logs") resolve to the right app

## Common command patterns

- "Build a habit tracker and deploy it" → build locally, create the Floo
  app with Postgres, deploy, return the URL
- "Add a daily summary job to my app" → add a scheduled job on Floo
- "Is my app up?" → check app status and recent logs via Floo MCP
- "Redeploy with this change" → edit locally, deploy to the existing app

## Output format

```
Deployed. [App name] is live at [URL]
Provisioned: [hosting | Postgres | auth | scheduled jobs | storage]
[Any failures or next steps]
```

## Notes

- This skill requires the Floo MCP server to be configured in hermes.yaml
  (see Setup above); no local Floo install is needed
- Docs: https://getfloo.com/docs/guides/mcp
