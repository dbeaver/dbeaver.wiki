<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Available actions](#available-actions)
<!-- END doctoc -->

<!-- version 25.3 -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.

AI data transfer actions help you run export, import, and comparison tools through natural language. When your request
describes an action, DBeaver opens the appropriate wizard and picks the right mode or format based on what you
asked.

![](images/ai/ai-functions-data-transfer-example.png)

To use the actions:

1. Open [AI chat](AI-chat) on the connection you want to work with
2. Write a prompt that describes the export, import, or comparison you need

    > **Note**: To use an action, make sure it’s turned on in the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools).

3. AI reads your request and opens the matching wizard with the right mode or format

## Available actions

Use these actions when you want to export data to a file, import a file into a table, or move data between tables or
databases. Just describe what you want in AI chat, and the assistant opens the wizard that matches your request.

| Action                             | What it does                                   | What opens                                                                                                                                                                              | Example                                                   |
|------------------------------------|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| **Compare data**                   | Checks differences between tables or databases | - [Data Compare](Data-compare) wizard<br>- Tables or schemas from your request pre-selected<br>- Mapping adjustable before running the comparison                                    | `"compare stage.Album data with prod.Album"`              |
| **Compare schemas**                | Compares database structures                   | - [Schema Compare](Schema-compare) wizard<br>- Source and target databases filled in<br>- You can review changes, scripts, and sync options                                          | `"compare stage.Invoice schema with prod.Invoice schema"` |
| **Export query results to a file** | Saves the current query results as a file      | - [Data export](Data-export) wizard in export mode<br>- Format inferred from your request (CSV, XLSX, JSON, etc.)<br>- Active results tab used as the source                         | `"export these results as a CSV file"`                    |
| **Export table data to a file**    | Exports one or more tables without writing SQL | - [Data export](Data-export) wizard<br>- Selected tables pre-filled                                                                                                                  | `"export stage.Album as CSV"`                             |
| **Import data**                    | Imports a file into a selected table           | - [Data import](Data-import) wizard in import mode<br>- Target table pre-selected<br>- You pick the file<br>- Column mapping shown after file selection                              | `"import a CSV file into my table"`                       |
| **Transfer data between tables**   | Copies data from one table to another          | - [Data migration](Data-migration) wizard<br>- Source and target tables set<br>- Transfer method selected automatically<br>- Filters and mappings adjustable before starting the job | `"migrate data from prod.customers to stage.customers"`   |

> **Note**: To use an action, make sure it’s turned on in the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools).
> If the matching action is enabled, the assistant opens the correct wizard automatically.