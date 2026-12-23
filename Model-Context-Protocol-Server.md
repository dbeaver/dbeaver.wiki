<!-- frontmatter client=Desktop search.boost=2 title="Model Context Protocol server" description="Configure DBeaver as a local Model Context Protocol (MCP) server and connect an MCP client." keywords="DBeaver MCP, MCP server, Model Context Protocol, local MCP server, MCP client" -->
<!-- META products: [LE, EE, UE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- version 26.3 -->
<!-- START doctoc -->
#### Table of contents
- [Enable MCP server](#enable-mcp-server)
- [Enable MCP for a connection](#enable-mcp-for-a-connection)
- [Configure an MCP client](#configure-an-mcp-client)
- [Supported tools](#supported-tools)
- [Use MCP with DataDam](#use-mcp-with-datadam)
<!-- END doctoc -->

DBeaver can run as a local Model Context Protocol (MCP) server. This allows an MCP clients such as Claude
Code, Codex, VS Code, and others use database tools with a connection that you select.

You can find more information about Model Context Protocol (MCP) [here](https://modelcontextprotocol.io/docs/getting-started/intro).

## Enable MCP server

1. Open **Window -> Preferences -> AI -> MCP Server**.
2. Select **Enable MCP server**.
3. Keep the default port `8976`, or enter another available port.
4. Click **Apply and Close**.

> The server uses Streamable HTTP under `/mcp/` and accepts local connections only. Allowed hosts and origins are
> `localhost`, `127.0.0.1`, and `[::1]` on the configured port.

## Enable MCP for a connection

> **Important**: By default, a connection exposed through the local MCP server allows changes. MCP access follows the
> selected connection's settings. To prevent changes to data or database structure, enable read-only mode for the
> connection before enabling MCP access. For information, see [Managing security restrictions for a database connection](Managing-security-restrictions-for-database-connection).

Enable access separately for each connection that you want to expose:

1. Open **Window -> Preferences -> AI -> [Manage databases](Manage-Databases)**.
2. If the connection is not listed, click **Add connections** (![](images/icons/add-new-row-button.png)), select it in the picker, and confirm the selection.
3. Select **Local MCP** for the connection, then click **Apply** or **OK**.

> **Note**: The **Local MCP** column appears when the local server is [enabled](#enable-mcp-server) in a supported product.

In **Edit connection -> AI Settings**, use **Copy** next to **Endpoint** to copy the URL. To change the global server
settings, select **Open local MCP server settings...**.

The connection settings show an endpoint in this format:

```
http://localhost:8976/mcp/projects/{projectId}/datasources/{datasourceId}
```

**Current Schema** and **Current Database** do not narrow Local MCP. Local MCP uses the full connection as its base
scope and applies any saved **Custom** object restriction separately. Scope does not grant database privileges.

> For information on scope choices, see [Connection access scope](AI-Assistance-settings#connection-access-scope).

## Configure an MCP client

1. Open **Edit connection -> AI Settings**, find **Configuration**.
2. Select an agent. For example, select **Claude Desktop**.
3. Copy the generated configuration and add it to the client.

The page generates a URL-based configuration. When the selected client supports command configuration, it also shows
that option.

> **Note**: The endpoint works only for its selected project and connection. Requests for another project or connection are
> rejected, as are requests to a connection where MCP access isn't enabled.

## Supported tools

DBeaver exposes the following tools to external MCP clients for the selected connection. Each tool runs with the
current connection as its datasource.

| Tool                | What it does                                                                                                   |
|---------------------|----------------------------------------------------------------------------------------------------------------|
| `getDatasourceInfo` | Returns information about the current datasource, including its type and version.                              |
| `listCatalogNames`  | Lists catalogs or databases available in the current datasource.                                               |
| `executeDQL`        | Executes read-only `SELECT`-like SQL queries and returns the results in the specified format.                  |
| `executeDML`        | Executes data manipulation statements, including `INSERT`, `UPDATE`, `DELETE`, `MERGE`, and `CALL`.            |
| `executeDDL`        | Executes data definition statements, including `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, and `COMMENT`. |
| `executeDCL`        | Executes data control statements, including `GRANT` and `REVOKE`.                                              |

> **Note**: These tools are available to external MCP clients. For tools used by AI Assistant inside DBeaver, see
> [AI Tools and MCP](AI-Tools-and-MCP#supported-tools).

## Use MCP with DataDam

You can also use DataDam MCP to give authorized AI applications remote access to approved DBeaver connections through an
HTTPS endpoint, even when the AI application and DBeaver run on different computers. [Learn more](DataDam-MCP).