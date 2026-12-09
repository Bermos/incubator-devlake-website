---
title: "ServiceNow"
sidebar_position: 18
description: Config UI instruction for ServiceNow
---

Visit Config UI at: `http://localhost:4000`.

## Step 1 - Add Data Connections

### Step 1.1 - Authentication

#### Connection Name

Give your connection a unique name to help you identify it in the future.

#### Endpoint URL

The URL of your ServiceNow instance, e.g. `https://your-company.service-now.com/`.

#### Authentication Method

The plugin needs a ServiceNow user with read access to the `incident` and `cmdb_ci_service` tables (for example a service account with the `itil` role, or a custom role with read ACLs on both tables).

- **Basic Authentication**: the username and password are sent with every request.
- **OAuth 2.0 (password grant)**: DevLake exchanges the username and password, together with the client ID and client secret of an OAuth API endpoint registered in ServiceNow (**System OAuth > Application Registry > Create an OAuth API endpoint for external clients**), for an access token at `<instance>/oauth_token.do`. Tokens are renewed shortly before they expire.

#### Proxy (Optional)

If you need to use a proxy to access ServiceNow, enter the proxy URL here.

#### Fixed Rate Limit (Optional)

By default DevLake sends up to 18,000 requests per hour (the `API_REQUESTS_PER_HOUR` environment variable). If your instance has REST API rate limit rules that apply to the user, set a lower limit here. Requests that fail, including HTTP 429, are retried `API_RETRY` times (default 3).

#### Test and Save Connection

Click `Test Connection`. It checks the credentials and that the user can read both tables. If it succeeds, click `Save Connection`.

### Step 1.2 - Add Data Scopes

Choose the **business services** (`cmdb_ci_service` and its child classes, such as `cmdb_ci_service_business`) whose incidents you want to collect. Use the search box to find services by name: the search runs on the ServiceNow side, so it works with large CMDBs. If your service names carry a marker, such as `[P1]` for production, searching for the marker lists only those services.

An incident belongs to a scope when its **Business service** field is that service.

### Step 1.3 - Adding a Scope Config (Optional)

#### Extra incident filter

An optional [encoded query](https://www.servicenow.com/docs/r/platform-user-interface/c_EncodedQueryStrings.html) that is combined with the business service filter. Examples:

- `state!=8`: skip canceled incidents, so they don't count as failures in DORA.
- `priority<=2`: only P1 and P2 incidents.
- `state=7`: only closed incidents.

`^OR` conditions are supported. `^NQ` and `ORDERBY` are rejected, because a new query would bypass the business service filter. After changing the filter, collect the data in **full refresh** mode, so that incidents that no longer match are removed.

## Step 2 - Collect ServiceNow Data in a Project

### Step 2.1 - Create a Project

Collecting ServiceNow data requires creating a project first. Navigate to the **Projects** page from the side menu and create a new project. Enable the DORA metrics if you want incidents to count towards them.

### Step 2.2 - Add a ServiceNow Connection

In the project, add the ServiceNow connection and select the business services of the project.

### Step 2.3 - Set the Sync Policy (Optional)

- Data Time Range: the time range of incidents to collect, by their last update. The default is the past six months.
- Sync Frequency: how often to sync the data.
- Skip Failed Tasks: skip failed tasks instead of failing the whole pipeline.

### Step 2.4 - Start Data Collection

Click on **Collect Data**. The first run collects all incidents of the selected services that were updated within the time range. Later runs only collect the incidents updated since the previous run (by `sys_updated_on`).

## How incidents are mapped

| ServiceNow incident | DevLake `issues` | Note |
|---|---|---|
| `number` | `issue_key` | |
| `short_description` | `title` | |
| `state` | `status` | New → `TODO`; In Progress, On Hold → `IN_PROGRESS`; Resolved, Closed, Canceled → `DONE`. Custom states are `DONE` once `resolved_at` or `closed_at` is set. |
| `opened_at` | `created_date` | Falls back to `sys_created_on`. |
| `resolved_at` | `resolution_date` | Falls back to `closed_at` (for incidents canceled or closed without being resolved). |
| `priority`, `urgency`, `severity` | `priority`, `urgency`, `severity` | The labels, e.g. `1 - Critical`. |
| `cmdb_ci` | `component` | |
| `assigned_to`, `opened_by` | `assignee_*`, `creator_*` | |

Every incident becomes an issue of type `INCIDENT` on the board of its business service. The DORA plugin turns them into `incidents` for the change failure rate and failed deployment recovery time metrics.

## Migrating from incidents pushed through webhooks

If you used to push ServiceNow incidents to DevLake through [webhooks](./webhook.md), one webhook per service, switch to the plugin like this. ServiceNow keeps the history, so the plugin can collect all past incidents again.

1. List which projects use which webhook (the query assumes webhooks named `snow::<service>`, adjust the pattern to your naming):

   ```sql
   SELECT c.name AS webhook, pm.project_name
   FROM _tool_webhook_connections c
   JOIN project_mapping pm ON pm.`table` = 'boards' AND pm.row_id = CONCAT('webhook:', c.id)
   WHERE c.name LIKE 'snow::%'
   ORDER BY pm.project_name;
   ```

2. Create a ServiceNow connection and add the matching business services to each of those projects. Keep the webhooks for now. If the webhooks only received some of the incidents, for example only closed ones, set the same filter in the scope config (`state=7`).
3. Set the projects' data time range to cover the history you want, and collect the data.
4. Compare the two sources per project and month. They should match, except for incidents the webhooks missed:

   ```sql
   SELECT pm.project_name,
          CASE WHEN i.id LIKE 'webhook:%' THEN 'webhook' ELSE 'servicenow' END AS source,
          DATE_FORMAT(i.created_date, '%Y-%m') AS month,
          COUNT(*) AS incidents
   FROM incidents i
   JOIN project_mapping pm ON pm.`table` = 'boards' AND pm.row_id = i.scope_id
   WHERE i.id LIKE 'webhook:%' OR i.id LIKE 'servicenow:%'
   GROUP BY 1, 2, 3
   ORDER BY 1, 3, 2;
   ```

   If the webhooks sent the incident number as `issueKey`, this lists webhook incidents that the plugin did not collect:

   ```sql
   SELECT pm.project_name, w.incident_key, w.created_date
   FROM incidents w
   JOIN project_mapping pm ON pm.`table` = 'boards' AND pm.row_id = w.scope_id
   WHERE w.id LIKE 'webhook:%'
     AND NOT EXISTS (
       SELECT 1 FROM incidents s
       JOIN project_mapping spm ON spm.`table` = 'boards' AND spm.row_id = s.scope_id
       WHERE s.id LIKE 'servicenow:%' AND spm.project_name = pm.project_name AND s.incident_key = w.incident_key);
   ```

   On PostgreSQL, write `"table"` instead of `` `table` `` and `to_char(i.created_date, 'YYYY-MM')` instead of `DATE_FORMAT(...)`.

5. Remove the webhooks from the projects and stop the job that called them. Until then, every incident is counted twice in the DORA metrics. Delete the webhook connections once you no longer need their data.

## Troubleshooting

- **The test fails with 401**: check the credentials. With OAuth, ServiceNow answers 401 for a wrong client ID or secret as well.
- **The test fails with 403**: the user lacks read access to `incident` or `cmdb_ci_service`.
- **Incidents are missing**: check that their **Business service** field is set to one of the selected services, and that they match the extra incident filter.

If you run into any other problem, please check the [Troubleshooting](/Troubleshooting/Configuration.md) or [create an issue](https://github.com/apache/devlake/issues).
