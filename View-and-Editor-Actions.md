<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- version 25.3 -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Available actions](#available-actions)
<!-- END doctoc -->

AI view and editor actions help you navigate the DBeaver interface through natural language. When your request
describes an action, DBeaver opens the editor or view that matches what you asked.

To use the actions:

1. Open [AI chat](AI-chat) on the connection you want to work with
2. Write a prompt that describes the view, editor, or panel you want to open or close

    > **Note**: To use an action, open the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools-and-mcp), select
    > **DBeaver Internal** in the tools list, and make sure the **View and editor actions** category is checked.

3. AI reads your request and opens the matching editor or view in the workspace

## Available actions

Use these actions to open editors, switch views, manage workspace panels, or create new connections. Just describe what
you want in AI chat, and the assistant performs the action for you.

| Action                      | What it does                                                                     | Example                                                                  |
|-----------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Create new connection       | Opens the [New Connection](Create-Connection) wizard with pre-filled settings | `"connect to a PostgreSQL database at host 1213, database name stage"`   |
| Open database object editor | Opens a [Database object editor](Database-Object-Editor) for a table/view     | `"open orders data editor"`                                              |
| Open SQL Editor             | Opens a new [SQL Editor](SQL-Editor) tab                                      | `"open sql editor for sales"`                                            |
| Open view                   | Opens a view (e.g. [Query manager](Query-Manager))                            | `"show query manager"`                                                   |
| Close editor                | Closes the selected editor                                                       | `"close artist table editor"`                                            |
| Close view                  | Closes a selected view panel                                                     | `"close bookmarks"`                                                      |