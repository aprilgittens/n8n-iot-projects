# Data table: `focus-state`

The Focus Mode workflow stores one row per focus session in this n8n data table. Create it before importing the workflow.

## Create the table

1. In n8n, open your project and go to the **Data tables** tab.
2. Select **Create data table** and name it `focus-state`.
3. Add the columns below. Type each **column name** exactly as shown, because the workflow matches columns by name.

## Columns

| Column name | Type | What it stores | Example |
|---|---|---|---|
| `session_id` | String | Unique ID for the session (the workflow's execution ID) | `1042` |
| `enabled` | Boolean | `true` while the session is active; set to `false` when it ends | `true` |
| `started_at` | Date | When the session began | `2026-12-10T09:00:00.000-05:00` |
| `expires_at` | Date | When the session is scheduled to end. The workflow waits until this time | `2026-12-10T09:25:00.000-05:00` |
| `ended_at` | Date | When the session actually ended. Empty while the session is active | `2026-12-10T09:25:03.000-05:00` |
| `duration_minutes` | Number | Length of the session in minutes, taken from the request | `25` |

You don't need to add `id`, `createdAt` or `updatedAt`. n8n adds those columns to every data table automatically.

## How the workflow uses the table

- **Create Focus Session** inserts a new row with every column filled in except `ended_at`.
- **Update row(s)** finds the row by `session_id` and sets `enabled` to `false` and `ended_at` to the current time.

## After you import the workflow

Open the **Create Focus Session** and **Update row(s)** nodes and select your `focus-state` table in the **Data table** field. The workflow file points at the original author's table ID, which won't exist in your n8n instance.
