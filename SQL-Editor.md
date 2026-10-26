<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Getting started](#getting-started)
- [SQL Editor overview](#sql-editor-overview)
  - [Script panel](#script-panel)
    - [Spelling](#spelling)
    - [Hyperlinks](#hyperlinks)
    - [Highlighting](#highlighting)
  - [Toolbar](#toolbar)
  - [Results Panel](#results-panel)
    - [Multiple results in one tab](#multiple-results-in-one-tab)
- [Additional features](#additional-features)
  - [Active Database](#active-database)
  - [Layout Adjustment](#layout-adjustment)
  - [Outline](#outline)
  - [Error indication](#error-indication)
    - [Explain errors with AI](#explain-errors-with-ai)
- [Features summary](#features-summary)
<!-- END doctoc -->


With the SQL Editor in DBeaver, you can write and execute multiple SQL scripts within a single database connection, save
them as files, and reuse them later.

## Getting started

To start working with the SQL Editor, you have several options:

1. **Via Connections**:
    - Navigate to your desired database connection in the [Connections](Database-Navigator) view.
    - Press <kbd>F4</kbd> or go to **SQL Editor** -> **Open SQL script** from the main menu, or right-click on the
      connection and choose **Open SQL script** from the context menu.
    - A **Choose SQL Script** window appears. Click any script to open it in a new tab.

2. **Open Recent SQL script**:
    - Right-click on your database connection and select **SQL Editor** -> **Recent SQL script** from the context menu or go to **SQL
      Editor** -> **Recent SQL script** from the main menu. Alternatively use the <kbd>Ctrl+Enter</kbd> shortcut in the **Connections** view.
    - A **Choose SQL Script** window appears. Click any script to open it in a new tab.

3. **Create a New SQL Script**:
    - Navigate to **SQL Editor -> New SQL Editor** on the main menu.
    - Press <kbd>F3</kbd> and click **New Script** in the **Choose SQL Script** window.

> **Note**: SQL Editor for a connection is different from SQL console for a table or view. Unlike the console, it can save
> scripts and changes made to them.

You can see all your saved SQL scripts in the [Project Explorer](Project-Explorer) view in the **Scripts** folder.

## SQL Editor overview

The SQL Editor contains the Script panel, the Toolbar, and the Result panel.

![](images/ug/SQL-Editor.png)

> **Tip**: You can open the SQL editor preferences by pressing <kbd>Alt+Enter</kbd> or right-click and navigate to
**Preferences**.

For information on configurable prompts for SQL Editor actions, see [Configurable confirmations](Configure-Confirmations).

### Script panel

The Script Panel is the primary area where you can write, edit, and manage your SQL scripts. It provides basic text
editing features with the added benefits of specialized functionalities tailored for SQL development:

#### Spelling

The panel includes a spelling checker to identify and highlight misspelled words, assisting you in
maintaining the quality of your scripts. For more information check out our [article](Spelling).

#### Hyperlinks

You can press and hold <kbd>Ctrl</kbd> and at the same time move the mouse over the SQL text. If DBeaver recognizes some
identifier as a table/view name, it presents it as a hyperlink. You can click the hyperlink to open this object`s
editor:

![](images/ug/SQL-Editor-hyperlink.png)

#### Highlighting

DBeaver uses SQL syntax highlighting which depends on the database associated with the script. Different databases have
different sets of reserved keywords and system functions. For more information, see the relevant section on highlighting
settings in our article on [SQL Code Editor](SQL-Code-Editor).

### Toolbar

The toolbar is customizable and contains buttons for commonly used commands. For more information on customization,
see [our article on toolbar customization](Toolbar-Customization#sql-editor-toolbar-customization).

### Results Panel

The results panel displays tabs with results in various formats. The tabs resulting from script execution represent
instances of the [Data Editor](Data-Editor). You can create, edit and execute SQL scripts in the script panel and
then see the results in the result tabs.

> **Tip**: You can also visualize query results as charts to explore data patterns. For details, see [Charts](Managing-Charts).

#### Multiple results in one tab

You can view and manage multiple query results within a single tab.

![](images/ug/sql-editor-multiple-tabs.png)

To use the Multiple results feature in the SQL Editor, follow these steps:

1. **Add Toolbar Item**: Add the **Show multiple results in a single tab** ![](images/icons/toggle-execution-result-orientation-button.png) to the SQL Editor toolbar. [Read more](Toolbar-Customization) on Toolbar customization.

    **Alternatively**:

    - Right-click in the SQL Editor window and navigate to **Execute -> Layout -> Show multiple results in a single tab**.
    - Navigate to **SQL Editor** -> **Show multiple results in a single tab**.

2. **Toggle**: Click the toolbar item to activate multiple query results view.

3. **View results**:

    - To view multiple results in a single tab, execute queries using the **Execute SQL Script** button ![](images/icons/execute-button.png).
    - You can collapse some result sets according to your preference by clicking the arrow button ![](images/icons/toggle-button.png).

> **Important**: When using two or more queries in parallel, exercise caution as this may lead to client UI freeze, high
> database server load, or transaction deadlock.

## Additional features

### Active Database

You can change the connection associated with the current SQL editor or change the active database/schema, at the same
time retaining the SQL text.  
To change the connection, press <kbd>Ctrl+9</kbd> or click the **Active datasource** box on DBeaver`s main toolbar:

![](images/ug/Active-Connection-change.png)

The Select Data Source dialog box opens. In the tree of connections, click the required connection and then click
**Select**. To disassociate the SQL Editor with any connection, click **None**:

![](images/ug/Connection-change-dialog.png)

To change the active schema, press <kbd>Ctrl+0</kbd> or click the **Active Catalog/Schema** box in DBeaver`s main
toolbar:

![](images/ug/Active-Schema-Change.png)

The Choose catalog/schema dialog box opens. In the list of schemas, double-click the required schema:

![](images/ug/Schema-change-dialog.png)

If there are many schemas, and they do not fit in the dialog box use the search field ![](images/ug/Search-field.png) to find the schema.

To configure the set of columns to be visible for each schema in the dialog box, click the **Configure columns**
button ![](images/icons/configure-columns-visibility-icon.png).

> **Tip**: You can easily associate the SQL Editor with the connection that is currently in focus in the Connections (the
> focus can be on any object of the connection - a table, a folder, etc.) - click the **Link with editor** ![](images/icons/link-with-editor-icon.png)
> or use the shortcut <kbd>Ctrl+Shift+,</kbd>.

### Layout Adjustment

You can modify the layout of the SQL Editor by showing/hiding the results panel and changing the horizontal/vertical
position of the panes.

* To toggle (hide/show) the results panel, press <kbd>CTRL+6</kbd> or right-click anywhere in the script pane and, on
  the context menu, click **Layout** -> **Toggle results panel**.
* To maximize the results panel, press <kbd>CTRL+Shift+T</kbd>, or double-click the results tab name, or right-click
  anywhere in the script panel and, on the context menu, click **Layout** -> **Maximize results panel**.
* To switch between the script panel and the results pane, press <kbd>Ctrl+Alt+T</kbd> or right-click anywhere in the script
  panel and, on the context menu, click **Layout** -> **Switch active panel**.

To position both panels horizontally, right-click anywhere in the script panel and, on the context menu, click
**Layout** -> **Horizontal**.  
To position both panels vertically, right-click anywhere in the script panel and, on the context menu, click **Layout** ->
**Vertical**.

### Outline

You can use the Outline feature in the SQL Editor to get a structured view of your SQL query. 

![](images/ug/outline-feature-overview.png)

Here's how you can access the Outline:

* Use the shortcut: <kbd>Alt+Shift+Q, O</kbd> (on macOS use <kbd>⌥⌘Q O</kbd>).
* Click on the **Toggle Outline** button ![](images/icons/toggle-outline-button.png) in the SQL Editor bottom toolbar.
* Select **Panels -> Toggle outline** from the [Script panel](SQL-Editor#script-panel).
* Select **SQL Editor -> Panels -> Toggle outline** from [Menu bar](Application-Window-Overview#menu-bar).

When you open the Outline, it shows a tree structure of your SQL query. This representation reflects the components of
your SQL query and is beneficial for analyzing and moving through large queries. The relationship between the Outline
and SQL Editor is interactive:

* The tree selection in the Outline automatically follows the cursor movement in the SQL Editor. This synchronization
  helps you identify the specific section of the query you are editing within its overall structure.
* Alternatively, clicking an item in the Outline tree will highlight the corresponding fragment in the SQL Editor,
  facilitating swift navigation to different parts of your SQL query.

### Error indication

The SQL Editor indicates errors during the execution of an incorrect query by displaying an error
icon ![](images/icons/query-error-icon.png) to the left of the query text. Hovering over this icon reveals a tooltip.

- **Tooltip**: A tooltip will show a detailed list of errors.
- **Error list**: Moving the mouse over an error in the list will highlight it directly in the query.
- **Error types**: The SQL Editor detects and displays server issues, semantic errors, and spelling mistakes.

> **Note**: Semantic errors are displayed only when the **Enable semantic analysis** setting is activated and the
> database in use is relational. For more information,
> see [Query analysis settings](SQL-Code-Editor#query-analysis-settings).

![](images/ug/sql-editor-error-highlighting.png)

#### Explain errors with AI
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.

You can use AI to explain and fix errors after query execution.

> For details, see [AI error explanation](AI-error-explanation).

## Features summary

The SQL Editor offers a variety of advanced features to enhance your scripting experience. 

- **[SQL templates](SQL-Templates)**: Insert pre-defined SQL code snippets for quick access.

- **[SQL assist and auto-complete](SQL-Assist-and-Auto-Complete)**: Complete SQL queries with suggested options as
  you type.

- **[AI SQL assistance](AI-Smart-Assistance)**: Get AI-powered suggestions for optimizations and best practices.

- **[SQL formatting](SQL-Formatting)**: Automatically format SQL queries to enhance readability.

- **[SQL execution](SQL-Execution)**: Choose from various options to execute SQL queries.

- **[SQL terminal](SQL-Terminal)**: Use a terminal interface for executing SQL commands directly.

- **[Variables](Variables-panel)**: Manage variables within SQL queries.  
  *For information on this feature, see also [Pre-configured Variables](Pre-configured-Variables).*


- **[Query execution plan](Query-Execution-Plan)**: Visualize the execution plan of SQL queries for better insight.


- **[Visual query builder](Visual-Query-Builder)**: Use a graphical interface to build SQL queries.

- **[Script management](Script-Management)**: Manage multiple SQL scripts within a single editor interface.

- **[Client-side commands](Client-Side-Scripting)**: Execute client-side commands directly within the editor.