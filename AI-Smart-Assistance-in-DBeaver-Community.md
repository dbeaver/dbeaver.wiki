<!-- frontmatter client=Desktop -->
<!-- META products: [CE] -->
> AI support in DBeaver Community edition is limited. Lite, Enterprise, and Ultimate editions provide additional features. See the [full list](https://dbeaver.com/docs/dbeaver/AI-Smart-Assistance/#ai-assistant-features).
<!-- START doctoc -->
#### Table of contents
- [AI features in DBeaver Community](#ai-features-in-dbeaver-community)
  - [AI SQL Generation](#ai-sql-generation)
    - [Define the scope](#define-the-scope)
    - [History](#history)
  - [AI command](#ai-command)
- [AI Assistant setup](#ai-assistant-setup)
  - [Providers support](#providers-support)
    - [OpenAI](#openai)
    - [GitHub Copilot](#github-copilot)
  - [AI integration configuration](#ai-integration-configuration)
  - [AI configuration](#ai-configuration)
    - [General](#general)
    - [SQL Completion](#sql-completion)
    - [AI query execution](#ai-query-execution)
    - [Send database structure](#send-database-structure)
- [Disable AI Assistant](#disable-ai-assistant)
- [Data privacy](#data-privacy)
<!-- END doctoc -->
DBeaver Community Edition provides **AI SQL Generation** and **AI command** to help you write SQL queries in natural language.  
Type a request in plain text, and the AI will generate the corresponding SQL.  

Supported providers:

- **OpenAI** ([GPT language model](https://platform.openai.com/docs/models/))  
- **GitHub Copilot** ([Copilot](https://github.com/features/copilot))  

## AI features in DBeaver Community

### AI SQL Generation

To use the **AI SQL Generation**:

1. Launch the **SQL Editor**.
2. Click on the **AI Assistant** icon ![](images/ai/ai-smart-completion-button.png) located in the left toolbar
   of the **SQL Editor**.

    > **Note**: The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

3. Input your natural language request in the **AI SQL Generation** window.
4. Click **Translate** to get the SQL query.

    ![](images/ai/ai_smart_assistance_2.png)

> **Tip**: You can also use the `@ai` [command](AI-command) directly in the SQL Editor.

#### Define the scope

To enhance the precision of AI-assisted SQL queries, especially in extensive database schemas, setting the scope is key.
This action narrows down the AI's focus, ensuring it generates more relevant queries.

1. In the **AI SQL Generation** interface, navigate to the **Scope** field.

    ![](images/ai/ai_smart_assistance_3.png)

2. You can choose from:
    - **Current Schema**: Focuses the AI on the schema you are currently using.
    - **Current Database**: Limits the AI to the database currently selected.
    - **Connection**: Sets the AI to consider all schemas within the current database connection.
    - **Custom**: Allows you to define a more specific scope, such as a particular table or schema.

#### History

The **History** field allows you to review previous requests.

### AI command

To use the **AI command**:

1. Open the [**SQL Editor**](SQL-Editor).
2. Type your request using the `@ai` command.

    > **Example**: `@ai show all customers with invoices in the last month`  

3. Execute the AI command. The results will appear in the [**Result**](SQL-Editor#results-panel) panel.

> **Warning**: Depending on your [AI query execution settings](#ai-query-execution), the query
> may run without being shown first. In this case, changes to the database (including deletes) can execute before you see
> the command. The query appears in the Server output only after execution.

## AI Assistant setup

To activate the AI Assistant in DBeaver, configure the API token:

1. Navigate to **Window -> Preferences -> General -> AI**.

2. Ensure the **Enable AI integration** option is activated.

3. In the **API token** field, input your AI secret key.

4. Save the changes. And proceed to add your service keys and configure settings specific to the AI service you’re
using:

### Providers support

#### OpenAI

1. Sign up on the [OpenAI platform](https://openai.com/api/).
2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key.
3. In DBeaver, go to [Engine Settings](#ai-integration-configuration) and insert this key into **API token** field.
4. Choose the model.
5. Apply the changes.

> **Note**: OpenAI services are available in specific countries. Consult the [supported countries](https://platform.openai.com/docs/supported-countries) list to verify availability in your location.

#### GitHub Copilot

1. Sign in to your [GitHub account](https://github.com/).
2. Go to the [GitHub Copilot page](https://github.com/features/copilot) and activate a free trial or subscription.
3. In DBeaver, go to [Engine Settings](#ai-integration-configuration) and select **GitHub Copilot**.
4. Click **Authorize** to get your OAuth code.
5. Click **Copy and Open** - this opens the GitHub authorization page.
6. Paste the code, confirm access, and authorize the GitHub Copilot plugin.
7. After completing the OAuth flow, the access token will be filled in automatically in DBeaver.

    > **Important**: The token is visible only once. After you save the changes, it’ll be masked for security.

8. Choose the model.
9. Apply the changes.

### AI integration configuration

For configuring engine configuration, navigate to **Window -> Preferences -> General -> AI**.

![](images/ai/ce-ai-token-settings.png)

| Setting                           | Description                                                                                                                                            |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Enable AI integration**         | Displays the AI Assistant in the SQL Editor.                                                                                                          |
| **API token**                     | Input your secret key from the provider platform.                                                                                                      |
| **Model**                         | Choose the AI model.                                                                                                                                   |

| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.     |
| **Context window size**           | A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. |
| **Write AI queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                    |

> **Note**: The availability of Engine settings may vary depending on the AI provider you are using.

### AI configuration

For configuring specific settings, navigate to **Window -> Preferences -> General -> AI -> AI configuration**.

#### General

| Setting      | Description                                                                                                        |
|--------------|--------------------------------------------------------------------------------------------------------------------|
| **Language** | Choose the language for AI responses. This affects the language used in answers, explanations, and code comments.  |

> Besides the listed options, you can also type in a language that's not included in the dropdown menu.

#### SQL Completion

| Setting                                             | Description                                                                                                                                           |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Include source in query comment**                 | Shows your original request above the AI-generated query in the SQL Editor.                                                                           |
| **Execute SQL immediately**                         | Runs the translated SQL query immediately after generation.                                                                                           |

#### AI query execution

These settings control how AI-generated SQL queries are executed. You can choose to run them immediately, show a
confirmation prompt, or disable autocommit so changes must be committed manually.

| Setting    | Description                                                                          | Options                                                                                                                                                                                                                            |
|------------|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Select** | Controls execution of `SELECT` queries.                                              | - **Execute immediately** - run `SELECT` queries without confirmation.<br>- **Show confirmation** - ask for confirmation before executing.                                                                                         |
| **Modify** | Controls execution of data modification queries (`INSERT`, `DELETE`, `UPDATE`).      | - **Execute immediately** - run modification queries without confirmation.<br>- **Show confirmation** - ask for confirmation before executing.<br>- **Disable autocommit** - turn off autocommit so changes require manual commit. |
| **Schema** | Controls execution of schema modification queries (`CREATE`, `DROP`, `ALTER`, etc.). | - **Execute immediately** - run schema modification queries without confirmation.<br>- **Show confirmation** - ask for confirmation before executing.                                                                              |

> **Tip**: You will see the generated query before it’s executed if you use **Show confirmation**.

#### Send database structure

| Setting                                                        | Description                                                                                                                                                     |
|----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Send column data type information**                          | Sends column data types (like `INT`, `VARCHAR`, etc.) to the AI provider. Improves completion quality, but consumes more tokens.                                |
| **Send object description**                                    | Sends object description to the AI provider. Improves completion, but may consume significant amount of tokens.                                                 |

## Disable AI Assistant  

To turn off AI Assistant temporary:

1. Navigate to **Window -> Preferences -> General -> AI**.
2. Deselect **Enable AI integration**.

## Data privacy

We protect your data and privacy with strict safeguards. AI Assistant works with the minimum information required, and
all processing follows provider privacy policies.

> Learn more in [Data privacy](AI-assistance-and-data-privacy).