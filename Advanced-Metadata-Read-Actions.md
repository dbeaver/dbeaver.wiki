<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- version 25.3 -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Available actions](#available-actions)
<!-- END doctoc -->

Data read actions let you quickly inspect parts of your database. They do not modify your database, but the returned
rows are sent to your AI provider when you use the action.

![](images/ai/ai-functions-metadata-read.png)

To use the actions:

1. Open [AI chat](AI-chat) on the connection you want to explore
2. Write a prompt that describes what you want to inspect

    > **Note**: To use an action, open the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools-and-mcp), select
    > **DBeaver Internal** in the tools list, and make sure the **Data read** category is checked.

3. DBeaver reads a small sample of rows only when AI invokes the enabled **Read table sample rows** tool. The
   returned rows are sent to the AI provider as tool context. Disable this tool to prevent sample rows from being sent.

> **Tip**: Set an [access scope](AI-chat#defining-the-scope) if you want AI to focus on a specific object.

## Available actions

Use it when you want the assistant to understand a table’s structure (for example, columns, typical values, and
relationships) so it can generate more accurate SQL, filters, or mappings.

| Action                     | What it does                                                                                                        | What happens                                                                                                                                                    | Example                                                                  |
|----------------------------|---------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| **Read table sample rows** | Reads a few rows from a table so AI can better understand its structure and generate more accurate SQL or mappings. | - DBeaver reads only a few rows<br>- AI uses this as internal context to improve query generation and mapping<br>- No SQL and no editors are required  | `"help me build a join for Album and Artist, use sample rows if needed"` |