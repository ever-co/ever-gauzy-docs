---
sidebar_position: 1
---

<!-- markdownlint-disable MD013 -->

# Integrations Overview

Ever Gauzy integrates with third-party services for source control, issue tracking, time tracking, freelance work,
automation, and AI. Each integration is a plugin in the Ever Gauzy repository (`packages/plugins/integration-*`).

## Available Integrations

### Source control and issue trackers

| Integration | What it connects                                                    |  Sync Direction   | Guide                                                                                                   |
| ----------- | ------------------------------------------------------------------- | :---------------: | ------------------------------------------------------------------------------------------------------- |
| **GitHub**  | Issues (both ways), pull requests linked to tasks, repositories     |  Bi-directional   | [GitHub Integration](/integrations/github-integration)                                                  |
| **Jira**    | Jira Cloud projects and issues                                      |  Bi-directional   | [Jira Integration](/integrations/jira-integration)                                                      |
| **Linear**  | Teams and issues                                                    |  Bi-directional   | [Plugin README](https://github.com/ever-co/ever-gauzy/tree/develop/packages/plugins/integration-linear) |
| **Asana**   | Projects and tasks (sections as statuses)                           |  Bi-directional   | [Plugin README](https://github.com/ever-co/ever-gauzy/tree/develop/packages/plugins/integration-asana)  |
| **Trello**  | Boards and cards (lists as statuses)                                |  Bi-directional   | [Plugin README](https://github.com/ever-co/ever-gauzy/tree/develop/packages/plugins/integration-trello) |
| **Plane**   | The Plane project-management app, served from Gauzy data by a proxy | Plane → Gauzy API | [Plugin README](https://github.com/ever-co/ever-gauzy/tree/develop/packages/plugins/integration-plane)  |

### Time tracking and freelance marketplaces

| Integration  | What it connects                                                                             | Sync Direction | Guide                                                      |
| ------------ | -------------------------------------------------------------------------------------------- | :------------: | ---------------------------------------------------------- |
| **Upwork**   | Contracts, work diary (time and screenshots), earnings, expenses                             |     Import     | [Upwork Integration](/integrations/upwork-integration)     |
| **HubStaff** | Projects, tasks, time logs, activity, screenshots                                            |     Import     | [HubStaff Integration](/integrations/hubstaff-integration) |
| **WakaTime** | Coding activity (heartbeats) from WakaTime editor plugins, received by the Gauzy Desktop app |    Inbound     | [Wakatime Integration](/integrations/wakatime-integration) |

### Automation and AI

| Integration      | What it connects                                                                                                     |   Sync Direction   | Guide                                                      |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- | :----------------: | ---------------------------------------------------------- |
| **Zapier**       | Timer started/stopped triggers (webhooks); Zapier actions call the Gauzy API (OAuth)                                 |   Bi-directional   | [Zapier Integration](/integrations/zapier-integration)     |
| **Make.com**     | Make organizations, teams, connections and scenarios managed from Gauzy (OAuth); timer events sent to a Make webhook |    Gauzy → Make    | [Make Plugin](/plugins-built-in/make-plugin)               |
| **Activepieces** | Connections and MCP servers managed from Gauzy; the Gauzy piece calls Gauzy (OAuth)                                  |   Bi-directional   | [Activepieces Integration](/integrations/activepieces)     |
| **Sim**          | Sim Studio AI workflows, run on demand or on Gauzy events                                                            |    Gauzy → Sim     | [Sim Plugin](/plugins-built-in/sim-plugin)                 |
| **Gauzy AI**     | Job matching and employee performance analysis                                                                       | Gauzy ↔ AI service | [Gauzy AI Integration](/integrations/gauzy-ai-integration) |

### Ever apps

| Integration    | What it connects                                             |   Sync Direction   | Guide                                                                                                       |
| -------------- | ------------------------------------------------------------ | :----------------: | ----------------------------------------------------------------------------------------------------------- |
| **Ever Works** | Tasks, teams, goals, missions, ideas, docs, agents and inbox |   Bi-directional   | [Ever Works Integration](/integrations/ever-works-integration)                                              |
| **Ever Async** | Task links and status of the projects you share (read-only)  | Gauzy → Ever Async | [Plugin README](https://github.com/ever-co/ever-gauzy/tree/develop/packages/plugins/integration-ever-async) |

## Which integration do I need?

| I want to…                                                     | Start with                                                                                                                                       |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Keep tasks in step with a code host or issue tracker           | [GitHub](/integrations/github-integration), [Jira](/integrations/jira-integration), Linear, Asana or Trello                                      |
| Bring freelance or tracked hours into timesheets               | [Upwork](/integrations/upwork-integration) or [HubStaff](/integrations/hubstaff-integration)                                                     |
| Track coding time from my editor (with Gauzy Desktop)          | [WakaTime](/integrations/wakatime-integration)                                                                                                   |
| Send Gauzy events to another tool                              | [Webhooks](/integrations/webhooks), or [Zapier](/integrations/zapier-integration) and [Make.com](/plugins-built-in/make-plugin) for timer events |
| Act on Gauzy data from automation flows, or manage MCP servers | [Zapier](/integrations/zapier-integration) or [Activepieces](/integrations/activepieces)                                                         |
| Connect a system that none of the guides cover                 | [Custom Integrations](/integrations/custom-integrations), [Webhooks](/integrations/webhooks) and the [REST API](/api/rest-api)                   |

## Integration Architecture

```
External Service
     │
     ├── Webhooks ──→ Integration Handler ──→ Create/Update Entities
     │
     └── API Polling ──→ Sync Service ──→ Create/Update Entities
```

## Entity Synchronization

Integrations map external entities to Gauzy entities:

| External          | Gauzy Entity  | Mapping                                        |
| ----------------- | ------------- | ---------------------------------------------- |
| GitHub Issue      | Task          | title, description, status                     |
| GitHub PR         | Task (linked) | PR reference                                   |
| Upwork Contract   | Employee      | billing, hours                                 |
| HubStaff Activity | TimeLog       | duration, screenshots                          |
| Jira Issue        | Task          | title, priority, status                        |
| Linear Issue      | Task          | title, description, status, priority, due date |
| Asana Task        | Task          | section as status                              |
| Trello Card       | Task          | list as status                                 |

## Integration Settings

Each connected integration (`IntegrationTenant`) stores:

| Field            | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| `name`           | Integration name (`IntegrationEnum`)                                |
| `entitySettings` | Which entities to sync                                              |
| `settings`       | Configuration as name/value pairs (`settingsName`, `settingsValue`) |
| `lastSyncedAt`   | Last sync timestamp                                                 |
| `isActive`       | Active/disabled status                                              |

## Configuration

Environment variables for the integrations that have a guide on this site, as named in the Ever Gauzy `.env.sample`.
That file lists every variable with its default, including the sections for Zapier, Make.com, Sim and Ever Works.

```bash
# GitHub (GitHub App)
GAUZY_GITHUB_CLIENT_ID=your-github-app-client-id
GAUZY_GITHUB_CLIENT_SECRET=your-github-app-client-secret
GAUZY_GITHUB_APP_ID=your-github-app-id
GAUZY_GITHUB_APP_NAME=your-github-app-name
GAUZY_GITHUB_APP_PRIVATE_KEY=base64-encoded-private-key
GAUZY_GITHUB_WEBHOOK_SECRET=webhook-secret
GAUZY_GITHUB_REDIRECT_URL=https://api.yourdomain.com/api/integration/github/callback

# Upwork
UPWORK_API_KEY=your-upwork-key
UPWORK_API_SECRET=your-upwork-secret
UPWORK_REDIRECT_URL=https://api.yourdomain.com/api/integrations/upwork/callback

# HubStaff
HUBSTAFF_CLIENT_ID=your-hubstaff-id
HUBSTAFF_CLIENT_SECRET=your-hubstaff-secret
HUBSTAFF_REDIRECT_URL=https://api.yourdomain.com/api/integration/hubstaff/callback

# Jira Cloud (off unless JIRA_ENABLED=true)
JIRA_ENABLED=true
JIRA_CLIENT_ID=your-atlassian-oauth-client-id
JIRA_CLIENT_SECRET=your-atlassian-oauth-client-secret
JIRA_REDIRECT_URL=https://api.yourdomain.com/api/integration/jira/callback

# Linear, Asana, Trello and Ever Works are off unless LINEAR_ENABLED, ASANA_ENABLED,
# TRELLO_ENABLED or EVER_WORKS_ENABLED is true

# Activepieces
ACTIVEPIECES_BASE_URL=https://cloud.activepieces.com
GAUZY_ACTIVEPIECES_API_KEY=your-activepieces-api-key
```

See each integration's guide for its own settings.

## Related Pages

- [GitHub Integration](/integrations/github-integration)
- [Upwork Integration](/integrations/upwork-integration)
- [HubStaff Integration](/integrations/hubstaff-integration)
- [Jira Integration](/integrations/jira-integration)
- [Webhooks](/integrations/webhooks) — outgoing events
- [Custom Integrations](/integrations/custom-integrations) — build your own
- [Activepieces Integration](/integrations/activepieces) — open-source automation
- [Activepieces Plugin](/plugins-built-in/activepieces-plugin) — plugin reference
- [Zapier Plugin](/plugins-built-in/zapier-plugin) — plugin reference
- [Make Plugin](/plugins-built-in/make-plugin) — plugin reference
- [Sim Plugin](/plugins-built-in/sim-plugin) — plugin reference
- [Integration Endpoints](/api/integration-endpoints) — API reference
