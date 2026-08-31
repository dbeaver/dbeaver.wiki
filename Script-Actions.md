<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- version 26.1 -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Available actions](#available-actions)
<!-- END doctoc -->

AI script actions let you access and retrieve scripts from your workspace through natural language. When you ask
DBeaver about a script, the assistant reads it and returns the result directly in chat.

To use the actions:

1. Open [AI chat](AI-chat) on the connection you want to work with
2. Write a prompt that describes the script you want to retrieve or inspect

    > **Note**: To use an action, open the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools-and-mcp), select
    > **DBeaver Internal** in the tools list, and make sure the **Script actions** category is checked.

3. AI reads your request and returns the matching script content

## Available actions

Use these actions to retrieve scripts by name or get the contents of the script you're currently editing.

| Action                                 | What it does                                                                                      | Example                                                |
|----------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| **Get the current script source code** | Returns the source code of the script or DDL currently open in the [SQL Editor](SQL-Editor).   | `"What does thе current script do?"`                   |
| **List script names**                  | Returns the identifiers of available scripts, optionally filtered by folder or active connection. | `"what scripts do I have for the current connection?"` |
| **Get a script by name**               | Returns the full contents of a script by its identifier.                                          | `"show me the contents of cleanup_orders script"`      |