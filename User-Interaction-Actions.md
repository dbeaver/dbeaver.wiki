<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Available actions](#available-actions)
- [Answer the question](#answer-the-question)
<!-- END doctoc -->

<!-- version 26.2 -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.

AI user interaction actions let the assistant ask you a question instead of guessing. When your request can be read in
more than one way, AI shows the options right in the chat and waits for your answer.

To use the actions:

1. Open [AI chat](AI-chat) on the connection you want to work with
2. Write a prompt that leaves room for more than one answer, such as a table name that matches several tables

    > **Note**: To use an action, open the [Tools & MCP settings](AI-Tools-and-MCP#enable-ai-tools-and-mcp), select
    > **DBeaver Internal** in the tools list, and make sure the **User interaction** category is checked.

3. AI Chat shows a card with the question and the options to pick from.

## Available actions

| Action                              | What it does                                                | Example                              |
|-------------------------------------|-------------------------------------------------------------|--------------------------------------|
| **Ask user to choose an option**    | Asks you to clarify a request by choosing from a list       | `"show me the last 10 orders"`       |

## Answer the question

| Card type       | How to answer                                                                |
|-----------------|------------------------------------------------------------------------------|
| Single choice   | Click an option, and AI continues with your answer                           |
| Multiple choice | Click every option you need, then click **Submit**                           |
| Custom answer   | Type your own answer in the input field, then click **Submit custom answer** |

To skip the question, click **Cancel**. AI won't repeat it - it either waits for your next message or continues
without that detail.