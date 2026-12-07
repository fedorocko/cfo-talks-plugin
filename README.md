# cfo-talks – Claude plugin

This plugin connects Claude to [CFO Talks](https://cfotalks.eu). It contains one MCP connector and one skill.

## What the connector gives

Claude gets the CFO Talks orgs that you are a member of, can run read-only SQL on the data of each org, can publish a file that it made to the data lake of an org, and can list the published files. Claude does not see other orgs.

<!-- One row for each tool of the MCP server. When a tool is added, renamed or removed, change this table. -->

| Tool | What it gives |
|---|---|
| `list_orgs` | Your orgs: ID, slug and name. The other tools take the org ID. |
| `query_data` | Runs 1 read-only SQL statement (DuckDB) on the data of the org and returns the rows as CSV text. A result has at most 1,000 rows and 50,000 characters. |
| `publish_file` | Publishes a file that Claude made to the data lake of the org: an Excel workbook (`.xlsx`) or an HTML report (`.html`), 10 MB at most. Claude gets an upload form and sends the file from its sandbox. A file with the same path is replaced. |
| `list_files` | The files in the output folders of the org, newest first: key, size and time. At most 200 files. |

You do not call the tools yourself. Ask Claude a question, for example "Which tables does my org have?", and Claude calls the tools that it needs.

## The skill

The skill `cfo` tells Claude how to use the connector:

- Claude answers only from the data of the tools. It does not search the internet and does not make up numbers.
- If you do not name the org, Claude asks for it and offers your orgs.
- To read the data of an org, Claude lists the tables of its gold database first and then writes SQL.
- Before Claude publishes a file, it checks the path with `list_files`. When the path has a file, Claude asks you before it replaces the file.

## Publish a file

`publish_file` needs network access from the sandbox of Claude to the storage of CFO Talks. When Claude cannot send the file, it names the host. Add that host in **Settings → Capabilities → Allowed websites**, and keep **Standard download sites only**.

## Installation

### claude.ai and the Claude desktop app

1. Open **Customize → Plugins → Add → Add marketplace**.
2. Enter `fedorocko/cfo-talks-plugin` and add the plugin **cfo-talks**.
3. Connect the connector (see [Connection](#connection)).

### Claude Code

```
/plugin marketplace add fedorocko/cfo-talks-plugin
/plugin install cfo-talks@cfo-talks-plugin
```

Then connect the connector (see [Connection](#connection)).

## Connection

The connector signs you in to CFO Talks with OAuth. The OAuth server is Clerk, the sign-in service of CFO Talks. You need a CFO Talks account. Sign-up is by invitation only.

1. Start the sign-in:
   - **claude.ai and the desktop app:** in the plugin, open the **Connectors** tab and click **Connect**.
   - **Claude Code:** run `/mcp`, select the **cfo-talks** server, then select **Authenticate**.
2. The CFO Talks sign-in page opens in your browser. Enter your email address, then the code that you get by email.
3. Allow Claude access to your CFO Talks account.

The connector is ready when its status is **Connected**.
