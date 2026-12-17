<!-- frontmatter client=Desktop search.boost=3 -->
<!-- META products: [CE, LE, EE, UE, TE] -->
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
  - [Work with SQL](#work-with-sql)
  - [Customize prompts](#customize-prompts)
  - [Best practices for prompt formulation](#best-practices-for-prompt-formulation)
- [Disable AI Assistant](#disable-ai-assistant)
- [Data privacy](#data-privacy)
<!-- END doctoc -->


DBeaver provides AI powered features for working with databases in natural language, using popular providers. It can 
[create and edit queries](AI-query-suggestion) ![](images/commercial.png 'Available only in PRO'), [answer questions](AI-chat),
[troubleshoot errors](AI-error-explanation) ![](images/commercial.png 'Available only in PRO'), or [explore database objects](AI-smart-metadata-description) ![](images/commercial.png 'Available only in PRO'). 

## Supported providers

AI Assistant in DBeaver works with several AI providers.

- [OpenAI](AI-integration-with-OpenAI)
- [GitHub Copilot](AI-integration-with-GitHub-Copilot)
- [Ollama](AI-integration-with-Ollama)
- [Azure OpenAI](AI-integration-with-Azure-OpenAI) ![](images/commercial.png 'Available only in PRO')
- [Google Gemini](AI-integration-with-Google-Gemini) ![](images/commercial.png 'Available only in PRO')
- [Anthropic Claude](AI-integration-with-Anthropic-Claude) ![](images/commercial.png 'Available only in PRO')
- [Amazon Bedrock](AI-integration-with-Amazon-Bedrock) ![](images/commercial.png 'Available only in PRO')
- [Grok](AI-integration-with-Grok) ![](images/commercial.png 'Available only in PRO')
- [DeepSeek](AI-integration-with-DeepSeek) ![](images/commercial.png 'Available only in PRO')

DBeaver isn’t affiliated with these providers. Integration with AI
assistance is achieved through the public APIs. To use AI Assistant, sign up with a provider and [activate it](AI-Assistance-settings#ai-assistant-setup) in DBeaver.

> **Important**: Some paid AI provider plans don’t allow access for use in third-party applications. Make sure your
> subscription includes this capability before connecting.

## AI Assistant features

### Chat

- [AI Chat](AI-chat). Chat naturally with AI to ask questions and get queries.

### Use tools

- [AI tools](AI-Tools-and-MCP) ![](images/commercial.png 'Available only in PRO'). Let AI open tools, launch wizards, and perform guided actions inside DBeaver.

### Work with SQL

- [AI Auto Complete](AI-query-suggestion) ![](images/commercial.png 'Available only in PRO'). See SQL suggestions as you type in the SQL Editor.
- [Explain query](AI-query-explanation) ![](images/commercial.png 'Available only in PRO'). Run AI to explain what a query does in plain
  language.
- [Explain SQL execution plan](Query-Execution-Plan) ![](images/commercial.png 'Available only in PRO'). Use AI to analyze query performance, identify bottlenecks, and get
  optimization hints.
- [Fix SQL errors](AI-error-explanation) ![](images/commercial.png 'Available only in PRO'). See what went
  wrong and how to fix a failed query.
- [AI command](AI-command). Run AI command directly in the SQL Editor. Type command like  
  `@ai show films in which Grace Mostel starred`, and let AI generate the SQL for you.

### Work with objects

- [Describe object with AI](AI-smart-metadata-description) ![](images/commercial.png 'Available only in PRO'). Let AI describe the purpose
  of a table, view, or other object.

### Work with files

- [Open file as a table with AI](AI-chat#import-files) ![](images/commercial.png 'Available only in PRO'). Upload files in AI Chat to import data into an existing
  connection or open the file as a table.

### Assist data transfer

- [Map with AI](Data-migration#mapping-rules) ![](images/commercial.png 'Available only in PRO'). Automatically map source tables and columns to
  target names and types. AI analyzes sample data and schema structure, then suggests mappings.

<!-- PRO versions: [CE] start -->
### Work with SQL

- [AI command](AI-command). Run AI command directly in the SQL Editor. Type command like  
  `@ai show films in which Grace Mostel starred`, and let AI generate the SQL for you.

<!-- PRO versions: [CE] end -->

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

You can turn off AI Assistant entirely or disable specific features.

> Learn more in [Disable AI Assistant](Disable-AI-assistance).

## Data privacy

DBeaver protect your data and privacy with strict safeguards. AI Assistant works with the minimum information
required, and all processing follows provider privacy policies.

> Learn more in [Data privacy](AI-Assistance-and-Data-Privacy).