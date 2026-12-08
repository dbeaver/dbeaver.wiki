<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Work with AI Chat](#work-with-ai-chat)
- [AI Chat configuration](#ai-chat-configuration)
  - [Connection field](#connection-field)
  - [Multiple conversations](#multiple-conversations)
  - [Resetting query context](#resetting-query-context)
  - [Defining the scope](#defining-the-scope)
  - [Active configuration](#active-configuration)
  - [Import files](#import-files)
    - [Attach images](#attach-images)
    - [Drag content into AI Chat](#drag-content-into-ai-chat)
- [Clarifying questions](#clarifying-questions)
- [Voice input](#voice-input)
- [AI Chat settings](#ai-chat-settings)
  - [Customize the AI Chat display](#customize-the-ai-chat-display)
  - [Message statistics and token usage](#message-statistics-and-token-usage)
<!-- END doctoc -->


DBeaver provides AI Chat for working with databases in natural language. You can enter requests in plain
text to generate SQL queries, get explanations, or ask questions about your databases.

## Work with AI Chat

1. Click on the **AI Chat** icon located in the DBeaver [toolbar](Application-Window-Overview#toolbar).

    ![](images/ai/ai-in-toolbar.png)

    - Alternatively, open the [SQL Editor](SQL-Editor) and click on the **AI Assistant** icon ![](images/icons/ai-button.png) located in the left toolbar.

    > **Note**: The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

2. In the chat window that opens, select a [connection](#connection-field) and, optionally, an [access scope](#defining-the-scope).
3. Enter your request in natural language.
4. Press the **Send** button to get the SQL translation. You can then choose from the following options:

    - **Execute** to run the generated SQL query
    - **Editor** to open the query in the SQL Editor and continue working with it directly

        > **Tip**: If the cursor is on a query, clicking **Editor** will replace it. Move to a new line to keep the old query.

    - **Copy** to copy the query to your clipboard

    ![](images/ai/ai-chat-demo.png)

> **Tip**: To stop response generation, select the **Stop** button next to the input field.

> For information on AI Chat keyboard shortcuts, see [Shortcuts](Shortcuts#ai-chat).

## AI Chat configuration

### Connection field

To use a specific connection in **AI Chat**, select the connection from the toolbar at the top of the chat panel.
The selected connection defines which database the AI will use when generating SQL queries.

![](images/ai/ai-connection-field.png)

<!-- version 26.2.5 -->

AI Chat selects the connection from the active editor automatically. If no editor is active and the current project has
only one connection, AI Chat selects that connection.

To select another configured connection, including a disconnected connection, open the connection list and select
**Choose ...**. Select a connection in the standard connection selector, then confirm your choice.

### Multiple conversations

You can create multiple chats for different connections.

![](images/ai/ai-multiple-conversations.png)

The first chat is created automatically when you open **AI Chat**. Each chat is named based on your first prompt.
Messages related to the same query or object in the same connection are kept together in one conversation.

| Action         | Button/icon                               | How to do it                                                    |
|----------------|-------------------------------------------|-----------------------------------------------------------------|
| Switch chats   | *(Dropdown menu)*                         | Use the dropdown menu to switch between existing chats          |
| Add a new chat | ![](images/icons/add-button.png)          | Click the button to start a new conversation                    |
| Delete a chat  | ![](images/icons/delete-conversation.png) | Select the chat from the dropdown, then click the delete button |

> **Important**: Deleted conversations can’t be restored.

<!-- PRO versions: [CE] start -->
> **Note**: Community Edition keeps AI Chat conversations only for the current DBeaver session. Restart DBeaver to clear
> all conversations.
<!-- PRO versions: [CE] end -->
### Resetting query context

AI Chat keeps the history of your questions so you can build on them. Sometimes you may want to start fresh. To reset
the context or clear history up to a certain message, click the reset button (![](images/icons/clear-columns-button.png))
next to that message.

> **Example**: You asked about the “orders” table and then want to switch to “customers”. Reset before your new question
> so AI doesn’t mix both topics.

### Defining the scope

The access scope defines which database objects AI can access and use as context.

1. In the **AI Chat** toolbar, click the **Change scope** button ![](images/icons/change-scope-button.png) to open the context menu.
2. Under **Applies to**, choose whether the access scope below is remembered for the connection or just for this chat:

    | Option                 | Description                                                                    |
    |------------------------|--------------------------------------------------------------------------------|
    | **This connection**    | The scope is saved with the connection and reused across conversations         |
    | **This conversation**  | The scope only applies to the current chat and resets when you start a new one |

3. Under **Access scope**, choose which database objects AI can access:

    | Access scope option  | Description                                                                         |
    |----------------------|-------------------------------------------------------------------------------------|
    | **Current schema**   | AI focuses only on the schema you’re currently using                                |
    | **Current database** | AI is limited to the currently selected database                                    |
    | **All objects**      | AI can access all schemas and objects in the current connection                     |
    | **Custom**           | Lets you define a more specific scope, such as a particular table or set of objects |

### Active configuration

<!-- version 26.2.5 -->

Each conversation starts with the [default AI profile](AI-Assistance-settings#profiles). When you select a profile in
AI Chat, DBeaver saves it as the default for new conversations. To change the active profile or model, use the selector
row below **AI Chat**:

1. Select **Profile**, then choose a profile. This selection applies to the current conversation and becomes the default
   profile for new conversations.
2. Select **Model**, then choose a model. The first time you open **Model** for a profile, the available models load
    automatically. Later openings reuse the loaded list.

    ![](images/ai/active-configuration.png)

> **Note**: In Team Edition, users without configuration manager permissions can change the profile for their own
> conversations. Their selection doesn't change the default profile for other users.

### Import files

You can upload files directly in **AI Chat** and use AI to import data or open files as tables.

![](images/ai/import-files-in-AI-chat.png)

To add files, do one of the following:

- drag and drop file(s) into the AI Chat input area
- click the **Attach a file** button (![](images/icons/attach-a-file-button.png)) in the chat input and select file(s) manually

> **Tip**: You can attach regular files from the local workspace and files from **Connections** that DBeaver can read
> directly.

File handling in AI Chat is limited to the formats listed below:

| Workflow              | Supported formats / drivers                                                                                                                                                                                                                |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Open as table         | - [CSV](Database-driver-CSV)</br> - [JSON](Database-driver-JSON)</br> - [Parquet](Database-driver-Parquet)</br> - [XML](Database-driver-XML)</br> - [XLSX](Database-driver-XLSX)</br> - [SQLite](Database-driver-SQLite) |
| Import data from file | Supports all file [formats](Data-transfer#supported-formats) available for data import.                                                                                                                                                 |

> When importing data, you can upload multiple files of the same format and import them together.

#### Attach images

You can attach `PNG`, `JPEG`, `GIF`, and `WebP` images in any of these ways:

- Click **Attach a file**, then select the images in the **Attach files** dialog.
- Drag the images into the prompt or chat history area.
- Paste the images from the clipboard into the prompt.

You can attach up to 10 images with a combined size of `20 MiB` per message. Attached images appear as compact previews.
Select a preview to open the image in DBeaver. You can also remove a preview.

> **Important**: Image attachments are available only when the selected AI model supports image input.

<!-- PRO versions: [LE, EE, UE] -->
> **Note**: For signed-in users, Query Manager stores image attachments with AI Chat history and reloads them when you
> reopen the history.

#### Drag content into AI Chat

The result depends on where you drop the content:

- Drop text into the prompt to insert it at the cursor. Supported files and images are attached. Dragging a database object
  from **Connections** inserts its name at the cursor.
- Drop files or images into the chat history area to attach them. Dropping a supported database object from
  **Connections** runs **Describe database object** and starts a request to describe it.

## Clarifying questions

> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- version 26.2 -->

When your request can be read in more than one way, AI asks you to clarify it right in the chat instead of guessing.
The question appears as a card with the options to pick from.

> For more details, see [User interaction](User-Interaction-Actions).

## Voice input

You can dictate your AI Chat requests using your operating system's voice input tools.

| OS          | Tool                                       |
|-------------|--------------------------------------------|
| **Windows** | Voice Typing (**Win + H**) or Voice Access |
| **macOS**   | Dictation                                  |

To use voice input in AI Chat:

1. Click in the AI chat input field.
2. Start your OS's voice input tool and speak your request.
3. Review and edit the transcribed text, then press **Send**.

## AI Chat settings

Adjust chat options to make **AI Chat** work the way you prefer.

Go to **Window -> Preferences -> AI -> Chat Settings**.

> For the full list of AI Chat options, see [Chat Settings](AI-Assistance-settings#chat-settings).

### Customize the AI Chat display

1. In the **AI Chat** toolbar, click the **Change scope** button ![](images/icons/change-scope-button.png) to open the
   dropdown menu.
2. Select what to show:

    - **Show profile and model** shows or hides both selectors together. You can't hide only **Model**.
    - **Show total tokens spent** shows or hides total token-usage statistics.

### Message statistics and token usage

<!-- version 26.0 -->

You can show per-message statistics in **AI Chat**, including message time, time spent, and token usage.

1. In the **AI Chat** toolbar, click the **Change scope** button ![](images/icons/change-scope-button.png) to open the
   dropdown menu.
2. Enable the stats you want to see:

    - **Show message time**
    - **Show time spent**
    - **Show tokens spent**