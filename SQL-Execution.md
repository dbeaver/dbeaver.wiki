<!-- frontmatter client=Desktop description="Learn how to execute a query, explore result tabs, export results, and evaluate SQL expressions." keywords="query execution, sql execution, run sql queries" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Result tabs](#result-tabs)
  - [Naming](#naming)
  - [Pinning](#pinning)
  - [Detaching](#detaching)
- [SQL Expression Evaluation](#sql-expression-evaluation)
- [Row Count](#row-count)
- [Query Export](#query-export)
- [Parameters and variables](#parameters-and-variables)
  - [Parameters](#parameters)
    - [Common](#common)
    - [Scripts](#scripts)
    - [Delimiters](#delimiters)
  - [Reload metadata after DDL execution](#reload-metadata-after-ddl-execution)
  - [Variables](#variables)
  - [Dynamic parameters binding](#dynamic-parameters-binding)
- [Miscellaneous](#miscellaneous)
<!-- END doctoc -->


You can execute one query, a highlighted portion of a script, or a whole script. You can execute them using the following:

- shortcut key combinations (see details further in this article)
- tools in the main toolbar:

   ![](images/ug/Execute-buttons.png)

> **Note**: Toolbar is customizable. See [Toolbar Customization](Toolbar-Customization#sql-editor-toolbar-customization)

- context menu (right-click the query):

  ![](images/ug/execute-context-menu.png)

- DBeaver main menu:

  ![](images/ug/Execute-main-menu.png)

To execute a query under the cursor or selected text, press <kbd>Ctrl+Enter</kbd> or right-click the query and click
**Execute** -> **Execute SQL Statement** on the context menu. You can do the same using the main toolbar or main menu: **SQL
Editor** -> **Execute SQL Statement**. This executes the SQL query under the cursor or selected text and fills the results
pane with the query results.

To execute a query under the cursor in a separate tab, press <kbd>CTRL+\ </kbd> or right-click the query and click
**Execute** -> **Execute SQL in new tab** on the context menu. The same can be done using the main toolbar or the main menu:
**SQL Editor** -> **Execute SQL in new tab**. This executes the SQL query under the cursor or selected text and creates a
new results tab.

To execute the whole script, press <kbd>Alt+X</kbd> or click **Execute** -> **Execute SQL Script** on the context menu or
**SQL Editor** -> **Execute SQL Script** on the main menu or in the main toolbar. This executes all queries in the current
editor (or selected queries) as a script. DBeaver parses queries one by one using a statement delimiter (“;” by default)
and executes them consecutively. For these settings, see the [Delimiter preferences](#delimiters) section.

To execute the script natively, press <kbd>Alt+N</kbd> or click **Execute** -> **Execute SQL Script natively** on the
context menu or **SQL Editor** -> **Execute SQL Script natively** on the main menu or in the main toolbar.
Upon activation, a setup wizard is launched, which allows you to configure the parameters for script execution before the script is launched in the native client like PLSQL, MySQL, or SQLPlus. The results are displayed in a text field in the format of console output. It is handy when functions are not supported by DBeaver drivers and require more specialized clients or when the function is weighty, and a faster client is needed.

> **Note**: This function is available for MySQL/Maria, Oracle, and PostgreSQL and may require additional software
> installation for each database.

To execute a script opening, each query results in a separate tab, press <kbd>Ctrl+Alt+Shift+X</kbd> or click
**Execute** -> **Execute Statements In Separate Tabs** on the context menu or **SQL Editor** -> **Execute Statements In Separate
Tabs** on the main menu or in the main toolbar. It executes all queries in the script but opens multiple result tabs.
Each script query is executed in a separate thread (that is, all queries are executed simultaneously).

> **Important**: Before running a recognized dangerous `DROP` statement, such as `DROP TABLE` or `DROP SCHEMA`,
> DBeaver opens the **Execute drop queries** confirmation and warns: "You are about to execute a DROP
> statement. Possible data loss. Are you sure?" For scripts with several dangerous DROP statements, select **OK** to
> run the current statement and review the next one, or **Yes to All** to run the remaining statements without further
> prompts. Canceling stops execution. To skip future prompts, select **Do not ask me again**, or clear **Request DROP
> queries confirmation** under **Preferences -> Editors -> SQL Editor**. The setting is enabled by default.

> **Important**: Executing a massive script with numerous queries can result in unforeseen problems.

## Result tabs

A single query may generate several result sets represented by tabs. These tabs are linked to the query they are executed from.

- to close an individual tab, press <kbd>CTRL+Shift+&bsol;</kbd> or middle-click on a tab header
- to close all tabs expect current, click **Close all result tabs except this** on the context menu of this tab
- to close all tabs of the desired query, click **Close all result tabs of same query** on the context menu of this tab

### Naming

A tab is often named after the primary table of your query. For example, after executing the following query you will see a single tab called `Album` (assuming that your database has a table called `Album`):

```sql
SELECT * FROM Album;
```

If a query has joins or, in other words, has multiple source tables, a `(+)` is shown right to the table name. The following query will result in a tab called `Album(+)`:

```sql
SELECT * FROM Album al, Artist ar WHERE al.AlbumId = ar.ArtistId;
```

Additionally, you can change the name of a given tab via its context menu or by using a special comment:

```sql
-- title: DBeaver is cool
SELECT * FROM Album;
```

In other cases, tabs are named in the form of <kbd>Results &lt;**A**&gt; (&lt;**B**&gt;)</kbd>, where:

- **A** is _an index of query_
- **B** is _an index of the result set of this query_

### Pinning

Tabs can be moved around by dragging them with a mouse and pinned using the **Pin tab** on the context menu of the desired tab. Pinned tabs are stacked on the left. They can be moved among other pinned tabs but can't be mixed with unpinned tabs. Pinned tabs cannot be closed without being unpinned first and cannot be overwritten by executing a query (by making this tab active).

### Detaching

Tabs can be detached from the SQL editor into a separate view using the **Detach Tab** action found in the context menu of the desired tab. After the tab is detached, you can rearrange and move it anywhere you want (for example, you can put two tabs side-by-side for comparison).

Additionally, you can detach it from the application window using **Detach** found in the context menu of an already detached tab.

After the tab is detached, it's still synchronized with the SQL editor, meaning you can edit and refresh data as long as the SQL editor that produced that tab is open. Once you close it, tabs become read-only.

## SQL Expression Evaluation

To evaluate an SQL expression, right-click the expression and click **Execute -> Evaluate SQL expression** on the context menu. This command performs a query of **SELECT [expression] FROM DUAL** type:

![](images/ug/Evaluate-SQL-expression.png)

## Row Count

If you want to know how many rows an SQL query will produce, you need to apply the Row Count feature – highlight and right-click the SQL text and then click **Execute** -> **Select row count** on the context menu:

![](images/ug/Row-Count.png)

## Query Export

It might be useful to export a query if you have a long-running query, and you do not need to see its results in the results panel. You can directly export the current query results to a file/table by right-clicking the query and then clicking **Execute** -> **Export From Query** on the context menu:

![](images/ug/Export-from-Query.png)

The Data transfer wizard opens. Go through its steps to complete the export of the query.

![](images/ug/Data-transfer-window.png)

## Parameters and variables

In DBeaver, parameters are used within SQL queries as placeholders, prompting for user input at query execution.

> Variables, defined with the `@set` command or through the [Variables panel](Variables-panel), substitute placeholders
> with predefined values, enabling scripts to run without manual input each time.

To customize parameter and variable behavior in DBeaver, access the settings
through **Window -> Preferences -> Editors -> SQL Editor -> SQL Processing**.

![](images/ug/sql-processing-preferences.png)

### Parameters

| Setting                                          | Description                                                                                                                                                              |
|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Enable SQL parameters**                        | Allows the use of named parameters within SQL queries.                                                                                                                   |
| **Anonymous SQL parameters**                     | Permits the usage of unnamed parameters, enabling the SQL editor to recognize placeholders denoted by the character specified in the **Anonymous parameter mark** field. |
| **Anonymous parameter mark**                     | Sets the symbol for anonymous parameters (default `?`).                                                                                                                  |
| **Named parameter prefix**                       | Defines the prefix for named parameters (default `:`).                                                                                                                   |
| **Control command prefix**                       | Specifies the prefix for control commands like `@set` (default `@`).                                                                                                     |
| **Enable parameters in DDL and `$$..$$` blocks** | Permits the use of parameters within DDL statements and `$$..$$` code blocks.                                                                                            |
| **Enable variables**                             | Activates variable substitution within SQL scripts.                                                                                                                      |

#### Common

| Setting                                       | Description                                                                                                                                                                                                                                                       |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Invalidate connection before execute**      | Reconnect the session before each execution to clear a stale or dropped connection.                                                                                                                                                                               |
| **Beep after query finish**                   | Play a short system sound when the current execution finishes.                                                                                                                                                                                                    |
| **Refresh active schema after SQL execution** | Read active schema contents after each execution. If a query or procedure changes the active schema, the schema objects are updated in the UI. This option doesn’t work if additional metadata read is disabled.                                                  |
| **Reload metadata on DDL execution**          | Choose when to reload metadata after successful DDL execution: **Ask** shows an action to reload the affected metadata, **Always** reloads it automatically without a notification or progress dialog, and **Never** disables the reload. The default is **Ask**. |
| **Clear output log before execution**         | Clear output log before each query/script execution. Suggested if queries produce a very large output log.                                                                                                                                                        |
| **SQL statement timeout (sec)**               | Maximum execution time for a single query in seconds. `0` means no limit. DBeaver passes this value to the JDBC driver as a query timeout.                                                                                                               |

#### Scripts

| Setting                                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                          |
|------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Commit type**                                      | Chooses when to commit during script execution: <br>- **At script end** - run everything in one transaction, commit at the end. <br>- **After each query (autocommit)** - commit after every statement. <br>- **After each N-th query** - commit every N statements; when this option is selected, an input field appears to set **N**. <br>- **No commit** - leave the transaction open, so you decide when to commit or roll back. |
| **Error handling**                                   | What to do on the first error: <br>- **Stop + rollback** - stop and roll back the current transaction. <br>- **Stop + commit** - stop and keep successful work. <br>- **Ignore** - continue running the rest of the script.                                                                                                                                                                                                          |
| **Fetch query results**                              | For `SELECT` queries fetch and show results in a separate tab.                                                                                                                                                                                                                                                                                                                                                                       |
| **Confirm disabling result fetch for large scripts** | Show a confirmation when you run scripts with more than 100 statements. Clearing it skips the confirmation, but **Fetch query results** still controls whether results are fetched.                                                                                                                                                                                                                                                  |
| **Maximize editor on script execute**                | Maximize the editor when you run the script.                                                                                                                                                                                                                                                                                                                                                                                         |
| **Show statistics**                                  | Defines whether to show a special tab with statistics about query execution: <br>- **Only when no data** <br>- **For multiple queries with results** - statistics will be shown even if `SELECT` statements returned data. If no data is returned, statistics are displayed anyway. <br>- **Always**                                                                                                                                 |
| **Set selection to Statistics tab**                  | Set selection to the tab containing statistics about query execution.                                                                                                                                                                                                                                                                                                                                                                |
| **Close included script tab after execution**        | Close the editor after a script included with `@include` command has executed.                                                                                                                                                                                                                                                                                                                                                       |

#### Delimiters

| Setting                               | Description                                                                                                                                                                                                                                                                                               |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Statements delimiter**              | Character that separates SQL statements. <br>Default: `;`.                                                                                                                                                                                                                                                |
| **Ignore native delimiter**           | Ignore native delimiter and use the default delimiter value from **Statements delimiter** above.                                                                                                                                                                                                          |
| **Blank line is statement delimiter** | Use blank line as delimiter when parsing statements. Options: <br>- **Always** - any blank line is treated as a delimiter. <br>- **Never** - blank lines are not treated as delimiters. <br>- **Smart** - the editor checks the following lines to decide whether a blank line should act as a delimiter. |
| **Remove trailing query delimiter**   | Remove trailing query delimiter when sending statements to the server.                                                                                                                                                                                                                                    |

> **Tip**: When database variable tracking is enabled, a batch delimiter, such as `GO`, affects variable visibility
> according to the database-specific rules. Some databases limit variables to one batch, while others keep them visible
> across later statements or throughout the session. For information on database variable tracking, see
> [SQL Code Editor](SQL-Code-Editor#track-database-variables).

### Reload metadata after DDL execution

After successful DDL execution, DBeaver reloads the narrowest affected scope that it can resolve: the database, catalog, or schema. This includes qualified targets and batches with multiple DDL statements. The SQL Editor semantic context is reset so you can validate and open newly created objects without refreshing the whole connection.

The reload runs only for successful DDL statements. Use **Reload metadata on DDL execution** in the SQL Processing preferences to choose whether DBeaver asks before reloading, reloads automatically, or skips the reload.

### Variables

Define the custom variables with the predefined command or add in the [Variables panel](Variables-panel).

You can create a variable by using the `@set` command followed by the variable name and its value. For instance:

```SQL
@set actor_name = Mark
```

Once defined, you can include variables in your SQL queries. Use the `${varname}` or `:varname` syntax to insert the 
value of a variable into the script. For example:

```SQL
SELECT * FROM public.actor WHERE first_name = '${actor_name}';
```

> For advanced SQL execution, DBeaver extends functionality with context variables that come from:
> 
> - **CLI**: Command-line interface variables, which offer a hands-off approach for setting up environments. See the [Command-line guide](Command-Line#dbeaver-control) for usage details.
> - **Auth properties**: Authentication-related variables that enhance security for credential handling, detailed in
>   the [Authentication properties documentation](Admin-Variables).

### Dynamic parameters binding

You can define parameters using the `:parameter` syntax, turning parts of the query into placeholders for values input
at execution. For instance:

```SQL
SELECT :first_parameter FROM public.actor WHERE first_name = :second_parameter;
```

Upon every execution of the parameterized query, DBeaver brings up the **Bind parameter(s)** window. 

![](images/ug/Bind-parameters-dialog.png)

| Field                             | Description                                                                                         |
|-----------------------------------|-----------------------------------------------------------------------------------------------------|
| **Value**                         | Fill in values for each parameter to ensure correct query execution.                                |
| **Hide parameters set in script** | If checked, parameters that you have already given values with the `@set` command will not show up. |

> **Tip**: To simplify the process, consider using [variables](#variables) for predefined values before running
> the script.

## Miscellaneous

To open the definition of the database object currently in focus (under cursor) in a viewer/editor, press <kbd>F4</kbd>.  