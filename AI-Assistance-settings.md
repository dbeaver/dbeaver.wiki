<!-- frontmatter client=Desktop search.boost=2 -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [AI Assistant setup](#ai-assistant-setup)
  - [Profiles](#profiles)
  - [Use environment variables](#use-environment-variables)
- [Connection access scope](#connection-access-scope)
  - [MCP access](#mcp-access)
- [Chat Settings](#chat-settings)
- [AI Configuration](#ai-configuration)
  - [General](#general)
  - [AI-generated SQL confirmation](#ai-generated-sql-confirmation)
  - [Send database structure](#send-database-structure)
    - [Automatic prompt reduction](#automatic-prompt-reduction)
- [Prompts](#prompts)
- [Troubleshooting](#troubleshooting)
  - [AI chat shows N/A on Windows Server](#ai-chat-shows-n/a-on-windows-server)
<!-- END doctoc -->


Use this page to configure the general behavior of AI in DBeaver.

> **Note**: AI Assistant is turned on by default. If it was disabled earlier, you can re-enable it in **Window ->
Preferences -> AI** by selecting **Enable AI integration**.

## AI Assistant setup

To get started, open **Window -> Preferences -> AI-> Model configurations**, choose
a [provider](AI-Smart-Assistance#supported-providers), and paste your API token.

![](images/ai/ai-token-settings.png)

### Profiles

The Model configurations page manages AI configurations as **profiles**. Each profile pairs a name with one provider and its own
settings, so you can keep several configurations side by side - for example, two OpenAI profiles with different
models or keys.

- Click Add icon (![](images/icons/add-button.png)) to create a profile: pick a provider, then set its **ID** (
  fixed after creation) and **Name** (you can rename it anytime).
- Click the trash icon (![](images/icons/delete-button.png)) to delete the selected profile.

> The profile selected when you apply changes becomes the **default** and appears in bold in the list. AI features
  use the default profile unless you pick another one explicitly.

### Use environment variables

<!-- version 26.3 -->

You can configure AI providers in the DBeaver desktop application with environment variables. Supported variables
differ by provider and are listed in each [provider article](AI-Smart-Assistance#supported-providers). Environment
variables override the corresponding profile settings. If a variable is not set, DBeaver uses the saved setting.

1. Set the environment variables before starting DBeaver.
2. Open **AI -> Settings -> Providers** and select the profile to configure.
3. Expand **Advanced settings** and select **Use environment variables**. This option is off by default.
   
    > **Tip**: Hover over the checkbox to see the variables supported by the selected provider.

4. Apply the changes.

## Connection access scope

Open **Edit connection -> AI Settings** to control AI access for one database connection.

![Connection AI settings with access scope, data reading, and MCP controls.](images/ai/ai-settings-for-connection.png#generic-only)
<!--![Team Edition connection AI settings with access scope and data reading controls.](images/ai/ai-settings-for-connection-te.png#team-edition-only)-->

| Setting                           | Description                                                                                                                                                                                                                                                                                                               |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Enable AI for this connection** | Allows AI to use the connection, including access to metadata and any MCP access you allow separately                                                                                                                                                                                                                     |
| **Access scope**                  | Controls which database objects AI can access by default:<br><br>**Connection** (default) - all objects in the connection<br>**Current Database** - objects in the connection's default database<br>**Current Schema** - objects in the connection's default schema<br>**Custom** - only the schemas or tables you select |
| **Allow data reading with AI**    | Select **Enabled** or **Disabled** to override the [global setting](#table-data-read), or **Default (global setting)** to inherit it                                                                                                                                                                                      |

For **Custom** scope, use the configuration icon beside **Access scope** to choose the schemas and tables to include.

> For information on changing access scope during conversation in the Chat, see [AI Chat](AI-chat#defining-the-scope).


### MCP access

- **DataDam MCP** allows apps connected through DataDam to use this connection. Select **Configuration...** to open
  DataDam settings.
  
    > For setup instructions, see [DataDam MCP](DataDam-MCP).

- **Local MCP** allows clients connected to the local MCP server to use this connection. Use **Copy** beside **Endpoint**
  to copy the connection URL or **MCP configuration snippets** to get setup instructions for a client. Select
  **Open local MCP server settings...** to configure the server. 

    > For setup instructions, see [MCP server](Model-Context-Protocol-Server).


## Chat Settings

For configuring AI Chat settings, navigate to **Window -> Preferences -> AI ->Configuration -> Chat Settings**.

| Setting                                  | Description                                                                                                                                                                                         | Default |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| **Use stream mode**                      | Displays the AI's reply as it's generated instead of waiting for the full response. Gives a faster perceived response and lower memory use. Available only if the selected AI provider supports it. | On      |
| **Execute in a new SQL console**         | Opens a new SQL console when you run a query from the AI chat and keeps the executed query there. When you turn this off, DBeaver reuses the currently active console instead.             | On      |
| **Include source in query comment**      | Shows your original request above the AI-generated query in the SQL Editor.                                                                                                                         | Off     |
| **Format SQL query** ![](images/commercial.png 'Available only in PRO')   | Formats the generated SQL query using your database's default keyword case.                                                                                                                         | Off     |
| **Table join rule** ![](images/commercial.png 'Available only in PRO')    | Controls how the AI joins tables in generated queries: the AI's default judgment, explicit `JOIN` clauses, or sub-queries.                                                                          | Default |
| **Days to keep chats** ![](images/commercial.png 'Available only in PRO') | Sets how many days chat history is stored locally. Older chats will be deleted automatically.                                                                                                       | `7`     |

> **Important**: If you add [filters](Configure-Filters) in the [Connections](Database-Navigator), only
> the filtered tables are sent to the AI. The same applies in the Data Editor — if you filter tables, they won’t appear
> in completion or be validated correctly in queries, because if they’re not in Connections, there’s no metadata
> about them.

## AI Configuration

Open **Window -> Preferences -> AI -> Settings** to configure these options.

### General

| Setting      | Description                                                                                                       | Default |
|--------------|-------------------------------------------------------------------------------------------------------------------|---------|
| **Language** | Choose the language for AI responses. This affects the language used in answers, explanations, and code comments. | English |

> Besides the listed options, you can also type in a language that's not included in the dropdown menu.

<!-- PRO versions: [LE, EE, UE] start -->
<!--


### SQL Completion

| Setting                       | Description                                                                                | Default |
|-------------------------------|--------------------------------------------------------------------------------------------|---------|
| **Enable AI Auto Complete**   | Suggests SQL completions triggered by a shortcut, based on the current query and comments. | On      |


-->
<!-- PRO versions: [LE, EE, UE] end -->

### AI-generated SQL confirmation

These settings control how AI-generated SQL queries are executed. You can choose to run them immediately, show a
confirmation prompt, or disable autocommit so changes must be committed manually.

| Setting    | Description                                                                                            | Options                                                                                                                                                                                                                            | Default             |
|------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| **Select** | Controls execution of `SELECT` queries.                                                                | - **Execute immediately** - run `SELECT` queries without confirmation.<br>- **Show confirmation** - ask for confirmation before executing.                                                                                         | Execute immediately |
| **Modify** | Controls execution of data modification queries (`INSERT`, `DELETE`, `UPDATE`).                        | - **Execute immediately** - run modification queries without confirmation.<br>- **Show confirmation** - ask for confirmation before executing.<br>- **Disable autocommit** - turn off autocommit so changes require manual commit. | Show confirmation   |
| **Schema** | Controls execution of schema modification queries (`CREATE`, `DROP`, `ALTER`, etc.).                   | - **Execute immediately** - run schema modification queries without confirmation.<br>- **Show confirmation** - ask for confirmation before executing.                                                                              | Show confirmation   |
| **Other**  | Controls execution of queries DBeaver cannot classify as valid SQL (including NoSQL queries). | - **Execute immediately** - run unknown or unclassified queries without confirmation.<br>- **Show confirmation** - ask before executing queries not recognized as SQL.                                                             | Show confirmation   |

> **Tip**: For the [AI command](AI-command), using **Show confirmation** is strongly recommended.  
> It lets you preview the generated SQL in a dialog before execution, so you can review or cancel risky changes.

### Send database structure

| Setting                                                        | Description                                                                                                                      | Default |
|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|---------|
| **Send column data type information**                          | Sends column data types (like `INT`, `VARCHAR`, etc.) to the AI provider. Improves completion quality, but consumes more tokens. | On      |
| **Send object description**                                    | Sends object description to the AI provider. Improves completion, but may consume significant amount of tokens.                  | Off     |
| **Send foreign keys information** ![](images/commercial.png 'Available only in PRO')            | Sends foreign key information to the AI provider. Improves completion quality, but consumes more tokens.                         | Off     |
| **Send unique and primary keys information** ![](images/commercial.png 'Available only in PRO') | Sends unique and primary key information to the AI provider. Improves completion quality, but consumes more tokens.              | Off     |

#### Automatic prompt reduction

When sending database metadata and sample data to the AI provider, the amount of information is limited by the selected
context size. If the content exceeds this limit, DBeaver automatically shortens the prompt in two steps:

1. Removes extra details (data types, keys, constraints, sample data) if all are enabled and the size is too large.
2. If it’s still too large, trims the snapshot until it fits the context limit.

<!-- PRO versions: [LE, EE, UE] start -->
<!--


#### Table data read

| Setting                                 | Description                                                                                   | Default |
|-----------------------------------------|-----------------------------------------------------------------------------------------------|---------|
| **Allow data reading with AI**          | Controls whether SQL tools can return table rows without changing access to database metadata | On      |
| **Default row count** ![](images/commercial.png 'Available only in PRO') | Number of rows the **Read table data** tool returns when a row count isn't given              | `10`    |
| **Maximum row count** ![](images/commercial.png 'Available only in PRO') | Maximum number of rows the **Read table data** tool can return                                | `200`   |

> **Default row count** and **Maximum row count** apply only to the **Read table data** tool. For information on enabling tools, see
> [AI Tools and MCP](AI-Tools-and-MCP).

## Tools and MCP

DBeaver supports two types of AI tools: built-in internal tools and external tools from connected MCP servers.

![](images/ai/ai-functions-settings.png)

> For information on using tools, see [AI Tools & MCP](AI-Tools-and-MCP).


-->
<!-- PRO versions: [LE, EE, UE] end -->

## Prompts

<!-- version 26.0 -->

Use this page to customize the built-in instructions that DBeaver sends to the AI provider for specific
features. These instructions are applied automatically when you use the related AI feature.

Open it in **Window -> Preferences -> AI -> Prompts**.

> **Note**: User-defined instructions are added on top of default instructions. Default instructions can’t be changed.

| Prompt                                                 | What it affects                                                                                            |
|--------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| **Analyze Data Compare results** ![](images/commercial.png 'Available only in PRO')     | Explains differences found in Data Compare results.                                                        |
| **Describe database objects** ![](images/commercial.png 'Available only in PRO')        | Returns detailed database object description and its role in the database schema.                          |
| **Explain SQL queries** ![](images/commercial.png 'Available only in PRO')              | Explains the structure and business value of the SQL query, including involved entities and relationships. |
| **Explain SQL query execution plan** ![](images/commercial.png 'Available only in PRO') | Explains the SQL query execution plan and helps understand how the database runs the query.                |
| **Fix SQL query errors** ![](images/commercial.png 'Available only in PRO')             | Fixes SQL query errors using the query text, the error message, and environment information.               |
| **AI Auto Complete** ![](images/commercial.png 'Available only in PRO')                 | Performs AI Auto Complete based on the query, comments, and surrounding queries.                           |
| **SQL query generation**                               | Generates SQL queries from a natural language description.                                                 |
| **Smart mapping** ![](images/commercial.png 'Available only in PRO')                    | Finds the closest matching data types when converting columns between source and target databases.         |

## Troubleshooting

### AI chat shows N/A on Windows Server

If AI chat displays **N/A** and the error log contains unhandled event loop exceptions, the cause is likely a missing
WebView2 component. For information on how to fix it, see [Troubleshooting WebView2 issues](Troubleshooting-Missing-WebView2).