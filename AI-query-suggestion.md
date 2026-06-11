<!-- frontmatter client=Desktop description="Learn how to use AI query suggestion in DBeaver. This feature helps you finish entire SQL statements based on what you’ve started typing." -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.
<!-- START doctoc -->
#### Table of contents
- [Using AI query suggestion](#using-ai-query-suggestion)
<!-- END doctoc -->

AI query suggestion helps you finish entire SQL statements based on what you’ve started typing. It works inside
the [SQL Editor](SQL-Editor) and shows suggestions as ghost text.

## Using AI query suggestion

1. Enable AI query suggestion in the [SQL Competition](AI-Assistance-settings#sql-completion) preferences.
2. Start writing a query in the SQL Editor.
3. Add a comment above the query to guide the AI.

    > **Example**:
    > 
    > ```sql
    > -- find flight with flight_id equal or less then 1230
    > SELECT  
    > ```
    
    > **Note**: You need to place your cursor where you want the query to appear.

4. Right-click anywhere in the **Script panel** to open the context menu, then select **AI commands -> Show AI Suggestion Text**.
   Or use the shortcut:

    - <kbd>⌥+⌘+→</kbd> (macOS).
    - <kbd>Alt+Ctrl+→</kbd> (Windows).

      ![](images/ai/ai-query-suggestion.png)

5. Do one of the following:

    - Press <kbd>→</kbd>, <kbd>Tab</kbd>, or <kbd>Enter</kbd> to insert the suggestion.
    - Press <kbd>Esc</kbd> to dismiss it.

> **Tip**: To change the background and foreground colors of the suggestion hint, navigate to **Window -> Preferences -> 
> User Interface -> Appearance -> Colors and Fonts**.