<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [SQL Terminal](#sql-terminal)
  - [Context menu](#context-menu)
- [Preferences](#preferences)
<!-- END doctoc -->


SQL Terminal allows you to display the results of executed SQL queries in a text-based format within
the [SQL Editor](SQL-Editor).

## SQL Terminal

To open the **SQL Terminal**, press the corresponding button ![](images/icons/sql-terminal-icon.png) on the 
**SQL Editor** toolbar.

> **Note**: The toolbar is customizable.
> See [Toolbar customization](Toolbar-Customization#sql-editor-toolbar-customization) article.

In the **SQL Terminal**, you can view the result set, including data, errors, and statistical information along with the
text of the executed query.

![](images/sql_terminal/execution.png)

### Context menu

A context menu is available by right-clicking within the **SQL Terminal** area. This menu provides quick access to
various commands.

![](images/sql_terminal/context-menu.png)

| Command              | Description                                  |
|----------------------|----------------------------------------------|
| **Copy**             | Copies the selected text to the clipboard.   |
| **Select All**       | Selects all text in the **SQL Terminal**.    |
| **Toggle Word Wrap** | Toggles wrapping of long lines of text.      |
| **Find/Replace...**  | Opens the find/replace dialog.               |
| **Clear**            | Clears the contents of the **SQL Terminal**. |

## Preferences

To configure SQL Terminal settings, go to **Window -> Preferences -> Editors -> SQL Editor -> SQL Terminal**.

![](images/sql_terminal/SQL-Terminal-preferences.png)

| Setting                         | Description                                                |
|---------------------------------|------------------------------------------------------------|
| **Use SQL Terminal by default** | **SQL Terminal** will open for every new script.           |
| **Show query text**             | Displays the text of the executed query in the terminal.   |
| **Show server output**          | Shows output messages from the server in the terminal.     |