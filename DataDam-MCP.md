<!-- frontmatter client=Desktop description="Connect AI applications to approved DBeaver database connections through DataDam MCP." keywords="DataDam MCP, remote MCP, DBeaver MCP, AI database access" -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Set up DataDam MCP](#set-up-datadam-mcp)
  - [Configure connections for MCP](#configure-connections-for-mcp)
  - [Connect an MCP client](#connect-an-mcp-client)
- [Review MCP requests](#review-mcp-requests)
- [Manage connected applications](#manage-connected-applications)
- [Use DataDam MCP](#use-datadam-mcp)
<!-- END doctoc -->


DataDam MCP lets authorized AI applications connect remotely to approved database connections in DBeaver through an HTTPS
endpoint.

![](images/datadam/mcp-overview.png)

DataDam MCP gives an AI client access to approved connections from one signed-in DBeaver desktop installation (Dam). You
can connect more Dams to the same account and access their approved connections with the same client.

## Set up DataDam MCP

1. [Sign in to DataDam from DBeaver](Connect-to-DataDam).
2. In [DataDam](https://account.datadam.com/mcp), set up MCP access:

    - [Enable MCP for your account](https://docs.datadam.com/DataDam-MCP/#enable-mcp-for-your-account).
    - [Allow MCP for your Dam](https://docs.datadam.com/DataDam-MCP/#configure-your-dam).

### Configure connections for MCP

In DBeaver, enable DataDam MCP for the database connections you want MCP clients to use.
Set a scope for each connection.

1. In DBeaver, open **Window -> Preferences -> AI -> Manage databases**.

    ![](images/datadam/datadam-mcp-connection-scope.png)

2. If the connection isn't listed, select **Add connections** (![](images/icons/add-new-row-button.png)).
   Choose the connection and confirm the selection. Adding a connection also enables AI access for it in DBeaver.
3. Select the **DataDam MCP** checkbox for the connection.
4. In the **Scope** column, select **Connection**, **Current Database**, **Current Schema**, or **Custom**.
   If you select **Custom**, choose the schemas or tables to include and confirm your selection.
5. Repeat for each connection you want to make available through MCP, then select **Apply and Close**.

Keep the projects that contain the approved connections open while using the MCP client. You can use local projects or
projects shared through DataDam.

> The saved scope determines which database objects DataDam MCP includes in its context. Database privileges still apply.
> For information on scope choices, see [Connection access scope](AI-Assistance-settings#connection-access-scope).

### Connect an MCP client

Copy your MCP server URL from [**MCP -> Connection**](https://account.datadam.com/mcp) in DataDam. Use it to add the server
in your AI app, then authorize the app to access your DataDam account.

![](images/datadam/enable-mcp.png)

> For setup instructions, see [Connect an MCP client](https://docs.datadam.com/DataDam-MCP/#connect-an-mcp-client).
> For app-specific steps, see [Connect from AI apps](https://docs.datadam.com/DataDam-MCP/#connect-from-ai-apps).

## Review MCP requests

In DataDam, open [**MCP -> Request history**](https://account.datadam.com/mcp?tab=history) to check which tools clients
called, review request statuses, and inspect errors.

> For information on filtering requests and opening their details, see
> [Review MCP requests](https://docs.datadam.com/DataDam-MCP/#review-mcp-requests).

## Manage connected applications

In DataDam, open [**MCP -> Clients**](https://account.datadam.com/mcp?tab=clients) to see which apps have access to your
account. Revoke access when an app no longer needs it.

![](images/datadam/mcp-connected-applications.png)

> For information on reviewing and revoking access, see
> [Manage connected applications](https://docs.datadam.com/DataDam-MCP/#manage-connected-applications).

## Use DataDam MCP

Use approved connections in your conversational AI client and explore the tools available from your Dam.

Once your AI application is connected to DataDam MCP, ask it what you want to do in ordinary language. The application
selects and calls the tools automatically. Available actions depend on the tools exposed by the connected DBeaver
installation and the approved database connection. It can help you:

- Find Dams, projects, and approved database connections.
- Check a connection's datasource and driver information.
- List catalogs, schemas, tables, and views where supported.
- Inspect table definitions.
- Query data or use separate SQL tools to change rows, database objects, or privileges.

> **Important**: To let the AI app read data without changing it, connect to the database in DBeaver as a user with
> permission to read data only. For DBeaver's connection-level settings, see
> [Connection security restrictions](Managing-security-restrictions-for-database-connection#security-restrictions-settings).

Access is limited to the connections you've approved for DataDam MCP in DBeaver.

> **Example**:
>
> - "Which database connections can I use?"
> - "Show the tables in this connection and the definition of the orders table."
> - "Run `SELECT CURRENT_DATE;` on my PostgreSQL connection."

> For tool details, see [Supported tools](https://docs.datadam.com/DataDam-MCP/#supported-tools).