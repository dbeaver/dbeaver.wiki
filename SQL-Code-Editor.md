<!-- frontmatter client=Desktop description="Configure SQL editor settings with syntax highlighting, semantic analysis, auto-closing brackets, and real-time problem markers." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Configuring SQL Code Editor settings](#configuring-sql-code-editor-settings)
  - [Miscellaneous settings](#miscellaneous-settings)
  - [Query analysis settings](#query-analysis-settings)
  - [Auto close settings](#auto-close-settings)
  - [Auto format settings](#auto-format-settings)
<!-- END doctoc -->


The SQL Code Editor within DBeaver's SQL Editor provides you with advanced functionalities for SQL script management.
This includes displaying problem markers, automatic closing of quotes and brackets, semantic analysis, and more. This
article explores the settings of the SQL Code Editor, focusing on how they enhance
the [Script panel's](SQL-Editor#script-panel) behavior and ensure efficient management of your SQL code.

## Configuring SQL Code Editor settings

To configure the SQL Script panel behavior, navigate to **Window -> Preferences -> Editors -> SQL Editor -> Code
Editor**.

![](images/ug/Code-editor-preferences.png)

Further sections provide descriptions of the SQL Script panel settings.

### Miscellaneous settings

| Setting                                        | Description                                                                                                                                                                      |
|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Folding enabled**                            | Use folding in SQL scripts.                                                                                                                                                      |
| **Smart caret positioning in SQL identifiers** | Respects underscore and other identifier parts to navigate with cursor.                                                                                                          |
| **Mark occurrences of word under cursor**      | Mark occurrences of current word in the current SQL file.                                                                                                                        |
| **Mark occurrences of the selected word**      | Mark occurrences of the selected word in the current SQL file.                                                                                                                   |
| **Show problem markers**                       | Shows individual problem markers near the failed queries and highlights the problematic segment of it in the editor. If disabled, selects the problematic segment in the editor. |

### Query analysis settings

| Setting                                                | Description                                                                                                                                                                                           |
|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Enable semantic analysis**                           |  Highlight anything treated as table or column name and resolve all the aliases and table names according to `FROM` clauses.                                                                          |
| **Read database table/columns for semantic analysis**  | May be an expensive operation. Validate all the table and column names with respect to real database objects.<br/><br/> This option is only available when **Enable semantic analysis** is activated. |

* The **Enable semantic analysis** feature highlights column names, their aliases, table names, and
  schema names.

   ![](images/ug/Query-analysis-example.png)

  In instances where a selection list item is absent from the `FROM` clause, it is indicated with a red highlight. <br><br>

  For example, the column `b.id` in the following SQL script will be highlighted, indicating it is missing from
  the `FROM` clause, thereby pinpointing a potential issue within the script.
   
  ![](images/ug/Query-analysis-missing-alias-error-example.png)
  
* The **Read database table/columns for semantic analysis** feature extends to verifying the existence of database
  objects. If an object referenced in the script does not exist or is not recognized in the database metadata, it is
  marked with a highlight. <br><br>

  For example, if a script attempts to query a nonexistent column `Biography` as shown below, it will be highlighted
  to indicate that the column does not exist in the current database context:
   
  ![](images/ug/Query-analysis-non-existing-column-error-example.png)

### Auto close settings

| Setting           | Description                                                                                        |
|-------------------|----------------------------------------------------------------------------------------------------|
| **Single quotes** | Automatically closes a single quote mark with another single quote when the first one is typed.    |
| **Double quotes** | Automatically closes a double quote mark with another double quote when the first one is typed.    |
| **Brackets**      | Automatically closes a bracket with the corresponding closing bracket when the first one is typed. |

### Auto format settings

| Setting                          | Tooltip Description                                                                        |
|----------------------------------|--------------------------------------------------------------------------------------------|
| **Convert keyword case**         | Auto-convert keywords to upper/lower case on enter.                                        |
| **Extract SQL from source code** | On source code paste will remove all source language elements like quotes, `+`, `\n`, etc. |