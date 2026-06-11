<!-- frontmatter client=Desktop search.boost=3 -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported providers](#supported-providers)
- [AI Assistant features](#ai-assistant-features)
  - [Chat](#chat)
  - [Use tools](#use-tools)
  - [Work with SQL](#work-with-sql)
  - [Work with objects](#work-with-objects)
  - [Work with files](#work-with-files)
  - [Assist data transfer](#assist-data-transfer)
  - [Customize prompts](#customize-prompts)
  - [Best practices for prompt formulation](#best-practices-for-prompt-formulation)
- [Disable AI Assistant](#disable-ai-assistant)
- [Data privacy](#data-privacy)
<!-- END doctoc -->


> **Note**: If you're using DBeaver Community, see
> the [setup guide in GitHub Wiki](https://github.com/dbeaver/dbeaver/wiki/AI-Smart-Assistance-in-DBeaver-Community). AI support
> in Community is limited compared to Lite, Enterprise and Ultimate editions.

DBeaver provides AI powered features for working with databases in natural language, using popular providers. It can 
[create and edit queries](AI-query-suggestion), [answer questions](AI-chat),
[troubleshoot errors](AI-error-explanation), or [explore database objects](AI-smart-metadata-description). 

## Supported providers

AI Assistant in DBeaver works with several AI providers.

- [OpenAI](AI-integration-with-OpenAI)
- [GitHub Copilot](AI-integration-with-GitHub-Copilot)
- [Azure OpenAI](AI-integration-with-Azure-OpenAI)
- [Google Gemini](AI-integration-with-Google-Gemini)
- [Ollama](AI-integration-with-Ollama)
- [Anthropic Claude](AI-integration-with-Anthropic-Claude)
- [Amazon Bedrock](AI-integration-with-Amazon-Bedrock)

DBeaver isn’t affiliated with these providers. Integration with AI
assistance is achieved through the public APIs. To use AI Assistant, sign up with a provider and [activate it](AI-Assistance-settings#ai-assistant-setup) in DBeaver.

> **Important**: Some paid AI provider plans don’t allow access for use in third-party applications. Make sure your
> subscription includes this capability before connecting.

## AI Assistant features

### Chat

- [AI Chat](AI-chat). Chat naturally with AI to ask questions and get queries.
- [Speech recognition](AI-speech-recognition). Convert spoken input into text and use it to generate SQL queries.

### Use tools

- [AI tools](AI-Tools-and-MCP). Let AI open tools, launch wizards, and perform guided actions inside DBeaver.

### Work with SQL

- [Query suggestion](AI-query-suggestion). See SQL suggestions as you type in the SQL Editor.
- [Explain query](AI-query-explanation). Run AI to explain what a query does in plain
  language.
- [Explain SQL execution plan](Query-Execution-Plan). Use AI to analyze query performance, identify bottlenecks, and get
  optimization hints.
- [Fix SQL errors](AI-error-explanation). See what went
  wrong and how to fix a failed query.
- [AI command](AI-command). Run AI command directly in the SQL Editor. Type command like  
  `@ai show films in which Grace Mostel starred`, and let AI generate the SQL for you.

### Work with objects

- [Describe object with AI](AI-smart-metadata-description). Let AI describe the purpose
  of a table, view, or other object.

### Work with files

- [Open file as a table with AI](AI-chat#import-files). Upload files in AI Chat to import data into an existing
  connection or open the file as a table.

### Assist data transfer

- [Map with AI](Data-migration#mapping-rules). Automatically map source tables and columns to
  target names and types. AI analyzes sample data and schema structure, then suggests mappings.

### Customize prompts

- [AI prompts](AI-Assistance-settings#prompts). Tune the instructions used for chat, SQL generation, and
  other AI features.

### Best practices for prompt formulation

Follow these guidelines to get the most accurate results from AI:

- **Use English**: While AI supports multiple languages, English works best.  
- **Know your database**: The more you understand your database structure, the more accurate the generated queries.  
- **Refine iteratively**: Start broad, then add details step by step to improve results.  
- **Be explicit**: Mention specific tables or columns if you know them - this helps AI generate precise queries.  

## Disable AI Assistant  

Learn more about [disabling AI Assistant](Disable-AI-assistance).

## Data privacy

DBeaver protect your data and privacy with strict safeguards. AI Assistant works with the minimum information
required, and all processing follows provider privacy policies.

> Learn more in [Data privacy](AI-Assistance-and-Data-Privacy).