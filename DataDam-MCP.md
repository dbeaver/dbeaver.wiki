<!-- frontmatter client=Desktop description="Connect AI applications to approved DBeaver database connections through DataDam MCP." keywords="DataDam MCP, remote MCP, DBeaver MCP, AI database access" -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Set up DataDam MCP](#set-up-datadam-mcp)
<!-- END doctoc -->


DataDam MCP lets authorized AI applications connect remotely to approved database connections in DBeaver through an HTTPS
endpoint.

![](images/datadam/mcp-overview.png)

DataDam MCP gives an AI client access to approved connections from one signed-in DBeaver desktop installation (Dam). You
can connect more Dams to the same account and access their approved connections with the same client.

## Set up DataDam MCP

1. [Sign in to DataDam from DBeaver](Connect-to-DataDam).
2. Enable MCP for your DataDam account, as described in [Configure your Dam](https://docs.datadam.com/DataDam-MCP/#configure-your-dam).
3. Open **Window -> Preferences -> DataDam** and select **Enable MCP server**.
4. Open **Window -> Preferences -> AI -> Connections configuration**.
5. If the connection isn't listed, select **Add connections** (![](images/icons/add-new-row-button.png)), choose it in the
   picker, and confirm the selection.
6. Select the **DataDam MCP** checkbox for the connection, then click **Apply and Close**.
7. Open the project containing the connection and keep it open while using the MCP client.

Repeat steps 4-7 for each additional connection that you want to make available. DataDam MCP uses connections from open
projects, including local projects and projects shared through DataDam.

The **DataDam MCP** column appears when DataDam integration is enabled, you're signed in, and MCP is enabled for the
current DBeaver.

> DataDam MCP uses the saved scope for the connection. The scope doesn't grant database privileges. For information on
> scope choices, see [Connection access scope](AI-Assistance-settings#connection-access-scope).