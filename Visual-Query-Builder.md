<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Getting started](#getting-started)
- [Visual Query Builder interface](#visual-query-builder-interface)
- [Executing queries](#executing-queries)
- [Query configuration](#query-configuration)
  - [Tables](#tables)
  - [Columns](#columns)
    - [Selecting columns in the canvas](#selecting-columns-in-the-canvas)
    - [Using the Columns tab in the Query settings](#using-the-columns-tab-in-the-query-settings)
      - [Adding and removing columns](#adding-and-removing-columns)
      - [Edit an expression](#edit-an-expression)
      - [Adjusting column order](#adjusting-column-order)
      - [Aliases](#aliases)
      - [Grouping and aggregation](#grouping-and-aggregation)
  - [Where condition](#where-condition)
    - [Adding and removing conditions](#adding-and-removing-conditions)
  - [Joins](#joins)
    - [Modifying joins](#modifying-joins)
      - [Context menu](#context-menu)
      - [Joins tab](#joins-tab)
  - [Sorting](#sorting)
    - [Adding and removing sorting conditions](#adding-and-removing-sorting-conditions)
  - [Miscellaneous](#miscellaneous)
  - [Disable Visual Query Builder](#disable-visual-query-builder)
<!-- END doctoc -->

The **Visual Query Builder** in DBeaver is a visual tool that helps you build and understand SQL queries in complex
databases. It lets you work with your database in a visual way, making it easy to see how tables connect and how data
flows between them. This tool is useful when you want to create queries without writing SQL code yourself. The Visual
Query Builder in DBeaver automatically converts your visual selections into SQL scripts, making it easier to explore and
work with your data.

## Getting started

To start using **Visual Query Builder**, click the **Builder** button in the SQL Editor for the desired database.

![](images/visual_query_builder/vqb-getting-started.png)

> **Tip**: You can switch between the **SQL Editor** and the **Visual Query Builder** easily. If you write a valid SQL
> query in the [SQL Editor](SQL-Editor), it will show up in the Visual Query Builder. The same way, any query you build
> visually will appear in the SQL Editor.

## Visual Query Builder interface

The **Visual Query Builder** interface consists of the following sections:

- **Canvas**: This area displays all the tables, columns, and their relationships that you have added to
  your query.

- **Palette**: The **Palette** shows tools to interact with tables, and the section below
  displays the tables you have already selected and moved into the **Visual Query Builder** canvas.

- **Query settings** window: This section displays the **Query** settings, where you can configure columns,
  conditions, joins, sorting, and other settings related to your query.

![](images/visual_query_builder/visual-query-builder-interface.png)

## Executing queries

The **Visual Query Builder** works in a similar way to the **SQL Editor** when you run queries.

- Click the **Execute SQL statement** button ![](images/icons/run-button.png) to run your
  query. You will see the results in the same tab.
- You can also use the **Execute SQL statement in new tab**
  button ![](images/icons/run-query-button.png) to run the query and open the results in a new
  tab.

You will find both buttons on the vertical toolbar of the **Visual Query Builder**, giving you easy ways to run your
queries and view the results.

> **Note** The toolbar is customizable. For more information, see [Toolbar Customization](Toolbar-Customization).

## Query configuration

The **Visual Query Builder** allows you to easily add tables, set query conditions, and customize how your query results
are displayed using the **Query settings** available at the bottom of the canvas. These settings provide options for
filtering, sorting, selecting columns, and setting join conditions, giving you full control over your query results.

To open/close the **Query settings** window, click the **QUERY**
button ![](images/icons/query-button.png).

> **Tip**: You can toggle the visibility of the generated SQL query text by using the **Show/hide generated SQL query
text** button ![](images/icons/run-button.png) on the right side of the window or by
> pressing <kbd>Ctrl+B</kbd> (<kbd>⌃B</kbd> for macOS).

Below are the sections explaining how to work with the **Visual Query Builder** capabilities in more detail:

### Tables

You can add tables to the **Visual Query Builder** canvas using one of the following methods:

1. **Drag-and-Drop**: Drag the tables from the [Connections](Database-Navigator) into the **Visual Query
   Builder** canvas.

2. **Using the Palette**:
    - In the **Pallete** menu, select **Add Table** from the **Tools** section.
    - Click on the **Visual Query Builder** canvas and choose the necessary table.

### Columns

By default, all columns (`*`) from the tables you add are selected. To customize use the following methods:

#### Selecting columns in the canvas

- Click the checkboxes next to the column names in the table within the **Visual Query Builder** canvas to include or
  exclude columns from your query.
- The SQL script will update automatically in the SQL script area, reflecting your selections.

![](images/visual_query_builder/selecting-columns-in-the-workspace.png)

> **Tip**: Click **Hide unused columns** button (![](images/icons/hide-unused-columns.png)) in the
> toolbar to collapse columns you’re not using. Keys stay visible even when this option is on.

#### Using the Columns tab in the Query settings

- Select the **Columns** tab in the **Query settings**. In this tab, you can specify details related to the columns:

    | Option          | Description                                                                                              |
    |-----------------|----------------------------------------------------------------------------------------------------------|
    | **Column** 	    | Select the desired column for your `SELECT` statement from the dropdown list.                            |
    | **Alias**       | Provide a custom name for the column.                                                                    |
    | **Grouping**    | Define grouping for aggregated data.                                                                     |
    | **Aggregation** | Select an aggregation function (e.g., `COUNT`, `AVG`, `MAX`, `MIN`, `SUM`) to process the selected data. |

##### Adding and removing columns

- **Adding a Column**: Press the **Add** button ![](images/icons/add-list-button.png). A new column
  will be added to the query. Click on the first cell in the **Column or Expression** column and select a column from
  the dropdown list that appears.

    ![](images/visual_query_builder/using-the-columns-tab-in-the-query-settings.png)

- **Removing a Column**: To remove a column, click on the row containing its name and press the **Remove**
  button ![](images/icons/remove-condition-button.png).

##### Edit an expression

1. In **Query -> Columns**, click a **Column or Expression** cell, then click **…**. You can also right-click
   the row and select **Edit Expression**.
2. Enter an expression such as `ROUND(i.UnitPrice * i.Quantity, 2)`. Use the table aliases from your query.
   The resizable editor highlights SQL syntax and supports [SQL Assist](SQL-Assist-and-Auto-Complete).
3. Click **OK** to update the query or **Cancel** to discard your changes. Set the result name in the **Alias** column.

##### Adjusting column order

Use the **Move Up/Down** buttons ![](images/icons/move-item-button.png) to change the display
order of columns in the result table. This will adjust the sequence in which the columns appear in your query.

##### Aliases

You can set a user-friendly name for your columns by clicking on a cell in the **Alias** column and entering the
desired name. This alias will be reflected in the SQL script area and the final query result.

##### Grouping and aggregation

- If you want to apply a grouping condition, click the checkbox in the **Grouping** column row. This action will update
  your expression automatically. Other columns will become aggregated, and if there are no other columns, a `COUNT(*)`
  expression will be added.

- You can select different aggregation functions from the dropdown list or manually enter your preferred function in the
  cell.

> **Tip** When you remove columns, they are also removed from the grouping expression. Any newly added columns will be
> automatically included in the grouping expression.

### Where condition

You can add conditional expressions using the **Where** tab, which allows you to manage query conditions by 
filtering your query results.

Select the **Where** tab in the **Query settings**. In this tab, you can specify details related to the columns:

| Setting           | Description                                                                                          |
|-------------------|------------------------------------------------------------------------------------------------------|
| **Left Operand**  | Defines the left operand of the conditional expression. This can be a column or a numeric value.     |
| **Operation**     | Specifies the comparison rule (e.g., `=`, `>`, `LIKE`) to apply between the left and right operands. |
| **Right Operand** | Defines the right operand of the expression, which can be a column, numeric value, or string.        |

![](images/visual_query_builder/vqb-conditions.png)

#### Adding and removing conditions

- **Adding a conditional expression**: Click the **Add**
  button ![](images/icons/add-list-button.png) on the right side of the tab. This action will
  create a new condition row, and a default `WHERE` clause will be automatically added to the SQL script area.

- **Removing a conditional expression**: To remove an existing condition, select the row containing the condition you
  wish to delete and click the **Remove** button ![](images/icons/remove-condition-button.png) on the
  right side of the tab.

### Joins

When you add a table to the **Visual Query Builder** canvas, the joins are created automatically based on existing
relationships:

- **Automatic Joins**: If the table you add has an existing relationship with one or more tables already in the
  canvas, the join will be displayed automatically.

- **Inner join** behavior: If the table does not have any existing relationship with the tables already in the
  canvas, the system will create a `SIMPLE JOIN` with the first table you added to the canvas.

> **Tip**: You can disable automatic joins based on foreign keys in the Miscellaneous tab by unchecking the
**Auto-create joins according to foreign keys** option. For more information, see [Miscellaneous](#miscellaneous)
> section.

#### Modifying joins

To modify joins in the **Visual Query Builder**, use either the **context menu** or the **Joins tab**.

##### Context menu

Right-click on the connection line between tables in the canvas to open a context menu. You’ll see join options
labeled with their types (`Left Join`, `Right Join`, `Inner Join`, or `Full outer Join`). For more join options, use
the [Joins tab](#joins-tab).

![](images/visual_query_builder/vqb-joins-in-context-menu.png)

##### Joins tab

Open the **Joins** tab in the **Query settings** to manage and adjust join settings for all tables in the
canvas. In this tab, you can work with the following options:

| Options                   | Icon                                                           | Description                                                                                                                                                 |
|---------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Table/Conditions**      |                                                                | Displays the tables involved in the join along with the join conditions.                                                                                    |
| **Type**                  |                                                                | Allows you to modify the join type (e.g., `Simple`, `Inner`, `Left`, `Right`, `Full`, `Cross`, `Natural`).                                                  |
| **Alias**                 |                                                                | Lets you define a custom name for the join.                                                                                                                 |
| **Add Column/Expression** | ![](images/icons/add-list-button.png)    | Adds a new join condition. Select a row in **Table/Conditions** to enable this button in the right-side menu. Also available in the context menu.           |
| **Remove**                | ![](images/icons/remove-condition-button.png) | Removes the selected join condition. Select a row in **Table/Conditions** to enable this button in the right-side menu. Also available in the context menu. |

To change a join condition:

- select the cell under **Table/Conditions** and edit the expression directly.
- select the cell and click the three dots button to open the **Edit value** dialog.

![](images/visual_query_builder/vqb-joins.png)

### Sorting

You can set the order of rows in the result table.

Select the **Sorting** tab in the **Query settings**. In this tab, you can specify details related to the columns:

| Setting                         | Description                                                                                                                                              |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Conditions or Expressions**   | Click on the first cell in this column to display a drop-down list of all available columns. Select the column you want to sort by clicking on its name. |
| **Order**                       | Defines whether the selected column should be sorted in ascending or descending order.                                                                   |

![](images/visual_query_builder/vqb-sorting.png)

#### Adding and removing sorting conditions

- **Adding a sorting condition**: Click the **Add** button ![](images/icons/add-list-button.png) on the
  right side of the tab. This action will create a new sorting row, and a default `ORDER BY` expression will be
  automatically added to the SQL script area.

- **Removing a sorting condition**: To remove an existing sorting condition, select the row containing the condition you wish to
  delete and click the **Remove** button ![](images/icons/remove-condition-button.png) on the right
  side of the tab.

### Miscellaneous

You can configure additional settings in the **Miscellaneous** tab.

| Setting                                         | Description                                                                                                          |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Add table aliases**                           | Enable or disable the automatic generation of aliases for tables by selecting this check-box.                        |
| **Use fully qualified table names**             | Use full table names (including schema) by selecting this check-box, which disables auto-completion for table names. |
| **Auto-create joins according to foreign keys** | Enable or disable the automatic creation of joins based on foreign key relationships.                                |
| **Autosave on SQL-editor switch**               | Enable autosave when switching between SQL editors by selecting this check-box.                                      |

![](images/visual_query_builder/vqb-miscellaneous.png)

### Disable Visual Query Builder

You can disable the **Visual Query Builder**. When disabled, the **Builder** tab in the SQL Editor is hidden.

1. Go to **Window -> Preferences -> SQL Editor**
2. In the **SQL Presentations** section, check the box **Disable Visual Query Builder**
3. Click **Apply and Close**

> **Tip**: You can also disable the Visual Query Builder
> in [admin preferences](Admin-Manage-Preferences#sql-editor-settings).