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

Enable access separately for each connection that you want to expose:

1. Open **Edit connection -> AI Settings**.
2. Select **Enable MCP access to this connection**.
3. Use **Copy** next to **Endpoint** to copy the URL. To change the global server settings, select **Open local MCP server
   settings...**.

    ![](images/ai/mcp-connection-settings.png)
    
    The connection settings show an endpoint in this format:
    
    ```
    http://localhost:8976/mcp/projects/{projectId}/datasources/{datasourceId}
    ```

## Configure an MCP client

1. Open **Edit connection -> AI Settings**, find **Configuration**.
2. Select an agent. For example, select **Claude Desktop**.
3. Copy the generated configuration and add it to the client.

The page generates a URL-based configuration. When the selected client supports command configuration, it also shows
that option.

> **Note**: The endpoint works only for its selected project and connection. Requests for another project or connection are
> rejected, as are requests to a connection where MCP access isn't enabled.

## Supported tools

DBeaver exposes MCP-enabled AI tools for the selected connection. Each tool runs with the current connection as
its datasource. 

> For information on tool actions and permissions, see [AI Tools and MCP](AI-Tools-and-MCP#supported-tools).