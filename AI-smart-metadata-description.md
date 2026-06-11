<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.
<!-- START doctoc -->
#### Table of contents
- [Describe an object](#describe-an-object)
<!-- END doctoc -->

The **Describe Database Object** command helps you quickly understand the purpose of a table, view, or another object.
It uses AI to generate a short, human-readable description based on object metadata.

## Describe an object

To use the Metadata description:

1. Open the [Database Navigator](Database-Navigator) or [Properties Editor](Properties-Editor).
2. Right-click a supported object:

      - Schemas
      - Tables
      - Views
      - Indexes
      - Triggers
      - Procedures

3. Select **Describe database object** from the context menu.

    ![](images/ai/tutorial/quickstart-describe-object.png)

4. In the [AI chat](AI-chat) window that opens you will see a short description. You can continue
   the conversation, ask follow-up questions, and iterate on the query with help from the LLM.

    ![](images/ai/ai-describe-db-object.png)