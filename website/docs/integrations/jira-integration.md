---
sidebar_position: 5
---

<!-- markdownlint-disable MD013 -->

# Jira Integration

Connect a Jira Cloud site to Ever Gauzy with OAuth 2.0, map its projects to Gauzy projects, and keep their issues and
Gauzy tasks in sync. The sync is part of the `@gauzy/plugin-integration-jira` plugin and stays off until the server
enables it.

## Features

- **Issue sync**: each Jira issue becomes a Gauzy task. Title, description, status, priority and due date stay in sync
  both ways; a status moves by the Jira transition that reaches it.
- **Project mapping**: map each Jira project to a Gauzy project, with a direction (inbound, outbound or both) and an
  optional issue-type filter.
- **Status mapping**: choose the task status for each Jira status category (to do, in progress, done), or for a named
  Jira status.
- **Import**: full or incremental, resumable, with a report for each run. A scheduled import runs every 15 minutes by
  default.
- **Live updates**: a Jira webhook delivers changes as they happen.
- **More with each issue**: the assignee (matched by e-mail), labels (as tags), comments, attachments (as links),
  sub-tasks and issue links come in from Jira.
- **Conflicts**: a field changed on both sides keeps Jira's value and records the task's, so you can choose which one
  to keep.

## Setup

1. In the Atlassian developer console, create an OAuth 2.0 (3LO) integration with the Jira API permissions
   `read:jira-work`, `write:jira-work`, `read:jira-user` and `manage:jira-webhook`. Register the callback
   `https://api.yourdomain.com/api/integration/jira/callback`.
2. Set the server environment and restart the API:

```bash
JIRA_ENABLED=true
JIRA_CLIENT_ID=your-atlassian-oauth-client-id
JIRA_CLIENT_SECRET=your-atlassian-oauth-client-secret
# Optional, default API_BASE_URL + /api/integration/jira/callback
JIRA_REDIRECT_URL=https://api.yourdomain.com/api/integration/jira/callback
# Optional, minutes between scheduled imports (default 15, 0 = no scheduled import)
JIRA_IMPORT_INTERVAL_MINUTES=15
```

Any value of `JIRA_ENABLED` other than `true` keeps the sync off: no route, no table and no request to Jira. The other
variables, with their defaults, are in the Ever Gauzy `.env.sample`.

### Connect a site

1. Open **Integrations → Jira** and connect. Atlassian asks you to authorize the app.
2. If your account reaches several Jira sites, pick one. Nothing syncs until a site is chosen.
3. Map each Jira project to a Gauzy project, and choose its direction and status map.
4. Run the first import.

## Sync Direction

Each project mapping has its own direction:

| Direction  | What it does                                                                     |
| ---------- | -------------------------------------------------------------------------------- |
| `inbound`  | Jira issues come into Gauzy as tasks, by import and webhook                      |
| `outbound` | A task change edits the Jira issue's fields and moves its status by a transition |
| `both`     | Both of the above                                                                |

Title, description, status, priority and due date go both ways. The assignee, labels, comments, attachments,
sub-tasks and issue links come in from Jira only.

## Related Pages

- [Integrations Overview](/integrations/integrations-overview)
- [Task Management](/features/task-management)
- [Project Management](/features/project-management)
