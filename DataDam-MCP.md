<!-- frontmatter client=Desktop description="Connect AI applications to approved DBeaver database connections through DataDam MCP." keywords="DataDam MCP, remote MCP, DBeaver MCP, AI database access" -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Set up DataDam MCP](#set-up-datadam-mcp)
  - [Configure connections for MCP](#configure-connections-for-mcp)
<!-- END doctoc -->


DataDam MCP lets authorized AI applications connect remotely to approved database connections in DBeaver through an HTTPS
endpoint.

![](images/datadam/mcp-overview.png)

DataDam MCP gives an AI client access to approved connections from one signed-in DBeaver desktop installation (Dam). You
can connect more Dams to the same account and access their approved connections with the same client.

## Set up DataDam MCP

1. [Sign in to DataDam from DBeaver](Connect-to-DataDam).
2. In DataDam, set up MCP access:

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