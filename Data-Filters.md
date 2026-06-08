<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Filtering and sorting data](#filtering-and-sorting-data)
  - [Filter using SQL expressions](#filter-using-sql-expressions)
  - [Filter by cell value](#filter-by-cell-value)
  - [Apply preset SQL filters or templates](#apply-preset-sql-filters-or-templates)
- [Reuse filters from history](#reuse-filters-from-history)
  - [Clear filters](#clear-filters)
- [Result set settings](#result-set-settings)
  - [Managing display of columns in data table](#managing-display-of-columns-in-data-table)
  - [Ordering data in columns](#ordering-data-in-columns)
  - [Sorting columns in data table](#sorting-columns-in-data-table)
  - [Custom filters](#custom-filters)
<!-- END doctoc -->


DBeaver lets you filter data in the [Data editor](Data-Editor) to quickly find what you need. You can filter using SQL expressions, preset filters, specific cell values, or advanced filter settings.

## Filtering and sorting data

### Filter using SQL expressions

Filter data directly using custom SQL criteria:

1. Enter an SQL expression in the [filter field](Data-Editor#top-toolbar) above the table.
2. Click **Apply filter criteria** (![](images/filters/data_filters/Apply-filter-criteria-button.png)) or press <kbd>Enter</kbd>.

![](images/filters/data_filters/Filter_field.png)

To revert or switch between previously used filters:

- Delete the SQL expression and press <kbd>Enter</kbd> to clear the current filter.
- Use the arrow buttons (![](images/filters/data_filters/filter-history-arrows.png)) to navigate back and forward
  through your filter history. For more details, see [Navigation](Navigation#history).

### Filter by cell value

Quickly filter data based on specific values in your columns:

1. Do one of these:
   - Click the filter icon in the column header.
   - Right-click a cell.
2. Select **Filter by value**, then choose a specific value and **Apply filter criteria**.

    ![](images/filters/data_filters/Filter-via-column-header.png)

### Apply preset SQL filters or templates

Use built-in filter expressions or templates to quickly apply common criteria:

1. Do one of these:
    - Press <kbd>Ctrl+F11</kbd> (<kbd>⌃F11</kbd> on macOS), or right-click a cell and select **Order** or **Filter**.
    - Click the arrow in the column header.
2. Select a filter expression or template from the menu.

    | Menu section        | Option                               | Description                                             |
    |---------------------|--------------------------------------|---------------------------------------------------------|
    | **Order**           | Order by [column name] `ASC`         | Sort rows by ascending values.                          |
    |                     | Order by [column name] `DESC`        | Sort rows by descending values.                         |
    | **Filter by value** | [column name] = `value`              | Show rows equal to the selected value.                  |
    |                     | [column name] <> `value`             | Show rows not equal to the selected value.              |
    |                     | [column name] > `value`              | Show rows greater than the selected value.              |
    |                     | [column name] < `value`              | Show rows less than the selected value.                 |
    | **Custom**          | [column name] = ..                   | Specify a custom equality filter.                       |
    |                     | [column name] <> ..                  | Specify a custom inequality filter.                     |
    |                     | [column name] > ..                   | Specify a custom "greater than" filter.                 |
    |                     | [column name] < ..                   | Specify a custom "less than" filter.                    |
    | **Clipboard**       | [column name] = `clipboard content`  | Filter rows equal to clipboard content.                 |
    |                     | [column name] <> `clipboard content` | Filter rows not equal to clipboard content.             |
    |                     | [column name] > `clipboard content`  | Filter rows greater than clipboard content.             |
    |                     | [column name] < `clipboard content`  | Filter rows less than clipboard content.                |
    |                     | [column name] IS `NULL`              | Show rows with null values.                             |
    |                     | [column name] IS `NOT NULL`          | Show rows with non-null values.                         |
    | **Other options**   | Save filter settings                 | Save current filter configuration for reuse             |
    |                     | Remove all filters/orderings         | Clear all active filters and sorting                    |
    |                     | Customize filters                    | Define advanced filter criteria or manage saved filters |

    ![](images/filters/data_filters/Filters-menu.png)

## Reuse filters from history

DBeaver saves filters you've applied, so you can reuse them without re-entering conditions manually.

To open your filter history, click the dropdown arrow next to the **Apply filter criteria**
button (![](images/filters/data_filters/Apply-filter-criteria-button.png)) and select **Manage Filters**. A wizard opens
with a list of previously used filters - select any filter to apply it to the current result set.

![](images/filters/data_filters/data-editor-filters-dropdown.png)

> **Tip**:
>
> - You can remove a filter from the list by selecting it in the Manage Filters wizard and clicking the Remove selected
    filter button (![](images/ug/Delete-current-row-button.png)).
> - Rename a filter in the wizard for your convenience.

### Clear filters

To remove all active filters and sorting at once, click **Remove All Filters/Orderings** (![](images/filters/data_filters/Remove-all-filters-orderings.png)).

## Result set settings

The main way to customize your data table’s appearance is with the **Result Set Order/filter Settings** window.

![](images/filters/data_filters/Result-Set-Settings-window.png)

To open this window:

- Click the **Custom Filters** button (![](images/ug/Filter-button.png)) in the editor's top toolbar.
- Click the **Show attribute filters** button (![](images/ug/Filter-button.png)) in the column header, then select
  **Customize filters** from the dropdown menu.
- Right-click on the table and select **Filters -> Customize filters** from the context menu.

The **Result Set Order/filter Settings** window provides the following options:

| Feature               | Description                                                                                                                                                    |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Visible**           | Set column visibility. <br> For details, see [Managing display of columns in data table](#managing-display-of-columns-in-data-table).                          |
| **Pinned**            | Pin columns in position.                                                                                                                                       |
| **Order**             | Sort data within columns. <br> For details, see [Ordering data in columns](#ordering-data-in-columns).                                                         |
| **Criteria**          | Filter using SQL expressions. You can also enter criteria directly in the filter field. For details, see [Filter field syntax](#filter-using-sql-expressions). |

> **Tip**:  You can also adjust the table directly from column headers. For details,
> see [Ordering data in columns](#ordering-data-in-columns).

### Managing display of columns in data table

1. Open the **Result Set Order/filter Settings** window

2. To show or hide specific columns:  
   - Select checkboxes for columns you want to show  
   - Clear checkboxes for columns you want to hide

3. Click **OK** to apply the changes.

    ![](images/filters/data_filters/Unhide-columns.png)

You can also quickly manage columns using these toolbar buttons:

| Button                                                 | Action              |
|--------------------------------------------------------|---------------------|
| ![](images/filters/data_filters/Show-all-button.png)   | Show all columns.   |
| ![](images/filters/data_filters/Show-None-button.png)  | Hide all columns.   |
| ![](images/filters/data_filters/Reset-button.png)      | Reset to default.   |

### Ordering data in columns

You can order data in columns three ways:

1. **From column headers**:

   1. Click the arrow next to **Customize filters** (![](images/filters/data_filters/filter-criteria-button.png)).
   2. Choose ordering options from the dropdown menu.

    | Menu section   | Option                        | Description                         |
    |----------------|-------------------------------|-------------------------------------|
    | **Order**      | Order by [column name] `ASC`  | Sort rows by ascending values.      |
    |                | Order by [column name] `DESC` | Sort rows by descending values.     |
   
    > **Note**: After selecting an ordering option, an arrow appears in the column header.  
      If ascending (`ASC`), clicking the arrow switches it to descending (`DESC`).

    To remove ordering, click the order icon in the column header.

    > **Tip**: To sort by multiple columns, set sorting column-by-column, starting with the primary column.
   
2. **From context menu**:

    Right-click on the column, choose **Order** and select **Order by [column name] `ASC`** or **Order
    by [column name] `DESC`**.

3. Sorting columns in data **Result Set Order/filter Settings** window:
    
     1. Open the [**Result Set Order/filter Settings** window](#result-set-settings).  
    
        ![](images/filters/data_filters/Sorting-ordering-columns.png)
    
        The **Order** column shows sorting priority. To set or change sorting:
    
    2. Click the cell in the **Order** column next to the column name:
        - **One click**: ascending order (↑).
        - **Two clicks**: descending order (↓).
        - **Three clicks**: removes sorting.

    3. Click **OK** to apply the changes.

        You can also quickly manage sorting order using these toolbar buttons:
    
        | Button                                                          | Action                  |
        |-----------------------------------------------------------------|-------------------------|
        | ![](images/filters/data_filters/Move-up-down-buttons.png)       | Move columns up or down |
        | ![](images/filters/data_filters/Reset-button.png)               | Reset to default        |

### Sorting columns in data table

You can rearrange columns two ways:

- Drag the column type icon in the header to a new position.
- Open the **Result Set Order/filter Settings** window, then:
    - Click **Sort** (![](images/filters/data_filters/Sort-button.png)) to sort columns alphabetically.
    - Click the column name, then use buttons (![](images/filters/data_filters/Move-up-down-buttons.png)) to move the
      column up or down and click **OK**.

### Custom filters

Use **Custom filters** to manually set `WHERE` and `ORDER BY` conditions.

To use custom filters:

1. Open the **Result Set Order/filter Settings** window.
2. Go to the **Custom** tab.
3. In the **Where** box, enter a custom SQL condition.
    - Example: `InvoiceId = 1`
4. In the **Order by** box, define how to sort the rows.
    - Example: `UnitPrice DESC`
5. Click **OK** to apply the changes.

> **Tip**: You don’t need to write the full SQL statement - just the conditions. `WHERE` and `ORDER BY` keywords are
> already implied.