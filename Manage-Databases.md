<!-- frontmatter client=Desktop description="Manage AI access to database connections, set their scope, and choose which connections to expose through MCP." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Open Manage databases](#open-manage-databases)
- [Add connections for AI](#add-connections-for-ai)
- [Set the connection scope](#set-the-connection-scope)
- [Allow MCP access](#allow-mcp-access)
- [Remove AI access](#remove-ai-access)
<!-- END doctoc -->


Use **Manage databases** to control which connections AI can use. You can add or remove multiple connections without
opening each connection's settings.

## Open Manage databases

Open **Window -> Preferences -> AI -> Manage databases**. The **AI-enabled connections** list shows the connections
you've approved for AI. Use the filter to find a connection or select **Group by project** to organize the list.

![](images/datadam/datadam-mcp-connection-scope.png#generic-only)

## Add connections for AI

1. Select **Add connections** (![](images/icons/add-new-row-button.png)).
2. Select one or more connections and confirm your selection.
3. Select **Apply and Close**.

Adding a connection enables AI access to it. You can [set its scope](#set-the-connection-scope) before applying changes.

## Set the connection scope

In the **Scope** column, choose which database objects AI can access for each connection. If you select **Custom**,
choose the schemas or tables to include and confirm your selection. Then select **Apply and Close**.

> For information on scope options, see [Connection access scope](AI-Assistance-settings#connection-access-scope).


## Allow MCP access

MCP access is configured separately for each server. Select the checkbox for the MCP server you want the connection to
use, then select **Apply and Close**.

- **DataDam MCP** appears when you [enable MCP for your DataDam account and Dam](DataDam-MCP#set-up-datadam-mcp).
- **Local MCP** appears when you [enable the local MCP server](Model-Context-Protocol-Server#enable-mcp-server) in a supported edition.


## Remove AI access

Select one or more connections, select **Remove AI access** (![](images/icons/delete-current-row-button.png)), and select
**Apply and Close**. This removes the connections from the list without deleting them from their projects.