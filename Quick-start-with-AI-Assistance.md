<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Use AI chat](#use-ai-chat)
<!-- END doctoc -->


To get started, open **Window -> Preferences -> AI-> Model configurations**, choose
a [provider](AI-Smart-Assistance#supported-providers), and paste your API token. Then
adjust [preferences](AI-Assistance-settings) to match your workflow.

![](images/ai/ai-token-settings.png)

> **Tip**: Different vendors have different limits, models, and regions. Pick what fits your data policy and budget.

## Use AI chat

1. Open the [SQL editor](SQL-Editor).
2. Click **AI** on the main toolbar, or from the editor toolbar.

    ![](images/ai/tutorial/quickstart-chat.png)

3. Pick a **connection**.

    ![](images/ai/tutorial/pick-connection.png)

    > Optionally set an [access scope](AI-chat#defining-the-scope) to limit which database objects AI can access.

4. Type what you need in AI chat. 
5. Execute or refine.

> For details, see [AI chat](AI-chat).

<!-- PRO versions: [LE, EE, UE] start -->
<!--


### Generate SQL directly in the editor with @ai

Want to stay focused in the SQL editor? Use `@ai` when you don’t need the full chat flow.

1. In the SQL editor, enter `@ai your request...`
2. Execute and review

![](images/ai/tutorial/quickstart-ai-command.png)

> **Warning**: Depending on your [execution settings](AI-Assistance-settings#ai-generated-sql-confirmation), AI commands may run
> without preview. Enable confirmations if you prefer to review first.

When the SQL looks right, validate it or quickly understand its intent before you run it on real data. For more,
see [AI command](AI-command).

#### Understand what the query is doing

Need a clear explanation, risks, or edge cases?

1. Select the SQL
2. Right-click, **AI commands -> Explain query using AI**
   ![](images/ai/explain-query-using-ai.png)
3. Read the explanation in AI chat, and ask follow-ups

> For details, see [Explain query using AI](AI-query-explanation).

### Get inline AI Auto Complete

Prefer autocomplete-style help? Let AI suggest a full statement as ghost text based on a short intent comment.

1. Write your query in the SQL editor
2. Add a brief intent comment

    > **Example**:
    >
    > ```sql
    > -- find flight with flight_id equal or less then 1230
    > SELECT  
    > ```

3. Right-click, **AI commands -> AI Auto Complete**
4. Press <kbd>Enter</kbd> to insert

> See [AI Auto Complete](AI-query-suggestion) for more details.

## Use Tools

Run actions through plain language. AI can open tools, compare data, read a few sample rows, or export tables without
you clicking through menus.

> **Example**:
>
> - compare stage.Album schema with prod.Album schema
> - export these results as CSV
> - import a CSV into stage.Album

> For details, see [AI Tools](AI-Tools-and-MCP).

## Fix an error when the query fails

If the SQL fails, use AI to explain and repair it in one pass.

1. Click **Explain and Fix**

    ![](images/ai/ai-explain-and-fix.png)

2. Apply the fix

    ![](images/ai/ai-chat-explain-error.png)

> For the flow, see [AI error explanation](AI-error-explanation).

## Describe a database object when you need context

Ask AI to describe a table, view, or other object in plain language. The result opens in AI chat.

1. Open [Connections](Database-Navigator) or [Properties editor](Properties-Editor)
2. Right-click the object, **Describe database object**

    ![](images/ai/tutorial/quickstart-describe-object.png)

3. Review the description in AI chat, and ask follow-ups

    ![](images/ai/ai-describe-db-object.png)

> For supported objects and flow, see [Describe database object](AI-smart-metadata-description).


-->
<!-- PRO versions: [LE, EE, UE] end -->