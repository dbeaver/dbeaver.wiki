<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Privacy policy](#privacy-policy)
<!-- END doctoc -->


We prioritize data safety and user privacy. In this section, we outline how data is managed and the measures taken to
protect user privacy when using the AI Assistant.

To enable the AI Assistant capabilities, table and column names from the current database schema are transmitted
to AI provider. This step is crucial for accurately translating user requests into SQL queries. Key considerations regarding
data privacy are as follows:

- **Data sharing options**: Database metadata is sent according to the selected access scope and structure settings. Disable
  **Read table sample rows** under **Preferences -> AI -> Tools & MCP -> DBeaver Internal** to prevent the AI chat tool
  from sending sample rows. Smart Mapping and **Analyze Data Compare results** are separate features that send sample
  rows and row changes, respectively, when used.
- **User Consent**: On the first use of AI completion for a specific connection, DBeaver will prompt for your
  confirmation to send metadata. This confirmation is mandatory to use the feature.

    ![](images/ai/ai_smart_assistance_9.png)

- **Log Transparency**: The entire request can be logged for your review. To enable this, navigate to **Preferences**
  and check the **Write GPT queries to debug log** option.
- **Access scope**: Select the permitted schemas and tables in **Access scope** to control which objects
  contribute database context. Generated foreign keys and incoming references are filtered by scope. Features that request
  full DDL, such as object description, send an allowed object's native definition, including database-specific clauses.
  That definition may contain names of dependencies outside the scope, storage settings, and external locations.
  Access scope and sample-row settings do not filter SQL, query results, or other content you enter, attach, or previously
  sent in the same conversation. Start a new conversation after changing the access scope.

## Privacy policy

In addition to these general principles, each AI provider applies its own privacy policy:

| Provider                               | Privacy policy                                                                                                                                                              |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **OpenAI**                             | Requests are processed under the [OpenAI privacy policy](https://openai.com/policies/privacy-policy).                                                                       |
| **GitHub Copilot**                     | Copilot follows the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).                                           |
| **Azure OpenAI** ![](images/commercial.png 'Available only in PRO')     | Operates under its own [privacy policy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy). It's recommended to review their terms.            |
| **Google Gemini** ![](images/commercial.png 'Available only in PRO')    | Data is handled according to [Gemini privacy measures](https://ai.google.dev/terms).                                                                                        |
| **Ollama**                             | Ollama follows a local-first design: all AI processing happens on your machine or a self-hosted/company server, and prompts, code, or documents never leave your computer.  |
| **Anthropic Claude** ![](images/commercial.png 'Available only in PRO') | Requests are processed according to [Anthropic’s privacy policy](https://www.anthropic.com/legal/privacy). Review their terms to understand how your data is handled.       |
| **Amazon Bedrock** ![](images/commercial.png 'Available only in PRO')   | Requests are processed under the [AWS privacy notice](https://aws.amazon.com/privacy/).                                                                                     |
| **Grok** ![](images/commercial.png 'Available only in PRO')             | Requests are processed under the [xAI privacy policy](https://x.ai/legal/privacy-policy).                                                                                   |
| **DeepSeek** ![](images/commercial.png 'Available only in PRO')         | See the [DeepSeek privacy policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html)                                                                     |