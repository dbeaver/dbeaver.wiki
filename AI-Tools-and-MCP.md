<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Enable AI Tools and MCP](#enable-ai-tools-and-mcp)
  - [Configure an individual connection](#configure-an-individual-connection)
  - [Configure multiple connections](#configure-multiple-connections)
- [Supported providers](#supported-providers)
- [Supported tools](#supported-tools)
- [External MCP servers](#external-mcp-servers)
  - [Encrypt MCP configuration](#encrypt-mcp-configuration)
- [Execute tools without confirmation](#execute-tools-without-confirmation)
<!-- END doctoc -->

DBeaver comes with a set of built-in AI tools and can connect to external MCP servers, allowing the
[AI Assistant](AI-Smart-Assistance) to act on your databases instead of only answering with text. Describe what you
need in [AI Chat](AI-chat) or an [ai command](AI-command), and the assistant exports the data, opens the editor,
or reads the metadata for you.

[Built-in tools](#supported-tools) ship with DBeaver as **DBeaver Internal**. To add more, connect an
[MCP server](#external-mcp-servers) - its tools appear in the same **Installed Tools and MCP** list.

You can find more information about Model Context Protocol (MCP) [here](https://modelcontextprotocol.io/docs/getting-started/intro).

![](images/ai/ai-functions-settings.png)

> DBeaver can also act as an MCP server. For setup instructions, see [MCP server](Model-Context-Protocol-Server).

> You can use DataDam to provide remote MCP access. For setup instructions, see [DataDam MCP](DataDam-MCP).

## Enable AI Tools and MCP

1. Open **Window -> Preferences -> AI -> Tools & MCP**
2. Select **Enable Tools and MCP**.

Tools work in [AI chat](AI-chat) and through the [ai command](AI-command).

> **Note**: If tools are disabled, the assistant falls back to standard text responses.

Choose which database connections the built-in tools can use. Set access for one connection or manage several together.

### Configure an individual connection

Open the connection's **AI Settings** page to allow AI access and set its **Access scope**.

> For information on scope options, see [Connection access scope](AI-Assistance-settings#connection-access-scope).

### Configure multiple connections

Open [Manage databases](Manage-Databases) to set AI access and scope for multiple connections in one place.

## Supported providers

AI tools are available only with providers that support tool calling:

- [OpenAI](AI-integration-with-OpenAI)
- [GitHub Copilot](AI-integration-with-GitHub-Copilot)
- [Google Gemini](AI-integration-with-Google-Gemini)
- [Ollama](AI-integration-with-Ollama)
- [Anthropic Claude](AI-integration-with-Anthropic-Claude)
- [Amazon Bedrock](AI-integration-with-Amazon-Bedrock)
- [DeepSeek](AI-integration-with-DeepSeek)

> If your provider doesn’t support tool calling, AI Assistant will continue to respond with text or SQL
> suggestions as usual. Make sure the model you select supports tool calling.

## Supported tools
<!-- version 25.3 -->

| Category                                               | Description                                                                            |
|--------------------------------------------------------|----------------------------------------------------------------------------------------|
| [Data transfer actions](Data-Transfer-Actions)      | Import, export, and compare data or schemas using DBeaver's transfer wizards. |
| [Data read actions](Advanced-Metadata-Read-Actions) | Read sample data or metadata for improved context and more accurate suggestions.       |
| [View and editor actions](View-and-Editor-Actions)  | Open, close, or manage editors, views, and connections in the workspace.               |
| [Script actions](Script-Actions)                    | Retrieve script contents or list available scripts in your workspace.                  |
| [User interaction](User-Interaction-Actions)        | Ask you to clarify an ambiguous request by choosing from a list of options.            |

## External MCP servers
<!-- version 26.1 -->

To add an MCP server:

1. Open **Window -> Preferences -> AI -> Tools & MCP**
2. Click **Add New MCP** (![](images/icons/add-button.png))
3. Fill in the connection settings and click **Apply**

![](images/ai/add-an-mcp-server.png)

| Setting          | Description                                                                                |
|------------------|--------------------------------------------------------------------------------------------|
| **Mode**         | **Fields** - fill in settings using form fields. **JSON** - paste a raw JSON configuration |
| **Connect by**   | **HTTP** - connect to a remote server via URL. **STDIO** - run a local process             |
| **Name**         | A display name for the server                                                              |
| **Server URL**   | The server endpoint (HTTP mode only)                                                       |
| **HTTP Headers** | Optional key-value headers to include in requests (HTTP mode only)                         |

All connected servers appear in the **Installed Tools and MCP** list. Each server shows its connection status, enabled
state, and the number of available tools.

Select a server and use the edit (![](images/icons/edit-button.png)) or
delete (![](images/icons/delete-button.png)) icons to update or remove it.

### Encrypt MCP configuration

By default, MCP server settings are stored in a plain `mcp.json` file on disk. When you enable **Encrypt MCP
configuration**, the settings move to secure storage instead. This protects sensitive data like API keys or server URLs
from being readable as plain text.

## Execute tools without confirmation

Each tool has an **Allow mode** that controls whether the assistant can run it without asking:

| Mode             | What it does                                                 |
|------------------|--------------------------------------------------------------|
| **Ask**          | Asks for confirmation each time before running the tool.     |
| **Always allow** | Runs the tool automatically without asking for confirmation. |