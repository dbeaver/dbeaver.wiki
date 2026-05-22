<!-- frontmatter client=Desktop description="View and edit database tables in DBeaver's Data Editor. Fetch all rows, delete rows, copy with row numbers, and manage data easily." search.boost=4 -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Top toolbar](#top-toolbar)
- [Left sidebar](#left-sidebar)
- [Right sidebar](#right-sidebar)
- [Bottom toolbar](#bottom-toolbar)
- [Table status indicators](#table-status-indicators)
- [Column context menu](#column-context-menu)
- [Cell context menu](#cell-context-menu)
- [Additional features](#additional-features)
  - [Disable metadata queries](#disable-metadata-queries)
<!-- END doctoc -->


The Data editor appears:

* as the **Data** tab of the [Database Object Editor](Database-Object-Editor), which is only available for tables and views;
* as the **Results** tab when you run a custom SQL query in [SQL Editor](SQL-Editor).

The Data editor allows to view and edit data of a database table or view.
The central part of the Data editor is the data grid. The editor also provides [top toolbar](#top-toolbar), [bottom toolbar](#bottom-toolbar), [left sidebar](#left-sidebar), [right sidebar](#right-sidebar) and a filter field:

> To configure how data is displayed and edited, see [Data Editor preferences](Data-Editor-preferences).

![](images/ug/Data-Editor-with-markup.png)

> **Tip**: To learn about ways to navigate data in the table data, see [Navigation](Navigation) article.

## Top toolbar

The top toolbar contains the following buttons:

| Button                                                                       | Name                                               | Description                                                                                                                                                                |
|------------------------------------------------------------------------------|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/filters/data_filters/Remove-all-filters-orderings.png)            | **Remove all filters/orderings**                   | Removes all filters and orderings applied to the data in the filter field.                                                                                                 |
| ![](images/ug/Filter-button.png)                                             | **Custom Filters**                                 | Opens the Result Set Order/Filter Settings window. See [Data Filters](Data-Filters) article for more information.                                                       |
| ![](images/filters/data_filters/Save-filter-settings-for-current-object.png) | **Save filter settings**                           | See [Save filter settings](Data-Filters#save-filter-settings) for more details.                                                                                         |
| ![](images/ug/History-navigation.png)                                        | Forward and backward -  history navigation buttons | Navigate forward and backward in the Data Editor history, see the [history section](Navigation#history) of our article for more information.                            |

## Left sidebar

The left sidebar contains the following tabs:

| Button                            | Name                       | Description                                                                                                                                                                                                                                                                           |
|-----------------------------------|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/ug/Grid-button.png)    | **Grid**                   | Switches to the grid view of data.                                                                                                                                                                                                                                                    |
| ![](images/ug/Text-button.png)    | **Text**                   | Switches to the plain text view of data.                                                                                                                                                                                                                                              |
| ![](images/ug/spatial-button.png) | **Spatial**                | Switches to the spatial view. For more details, see the [GIS data](Working-with-Spatial-GIS-data) article.                                                                                                                                                                         |
| ![](images/ug/Chart_button.png)   | **Chart**                  | Switches to the chart view. For more details, see [Charts](Managing-Charts).                                                                                                                                                                                                       |
| ![](images/ug/Record-button.png)  | **Record**                 | - Same as pressing <kbd>Tab</kbd><br/>- Switches the positions of rows and columns so that the columns appear as rows, and the rows hide in one **Value** column. See details in the [Table vs. Record Views section](Data-View-and-Format#table-and-record-views) of our article. |
| ![](images/ug/JSON-button.png)    | **JSON** ![](images/commercial.png 'Available only in PRO') | Switches to the JSON editor view. Supports structured editing and navigation.                                                                                                                                                                                                         |
| ![](images/ug/XML-button.png)     | **XML** ![](images/commercial.png 'Available only in PRO')  | Switches to the XML editor view. Available for supported databases and drivers.                                                                                                                                                                                                       |

## Right sidebar

The right sidebar contains the following tabs (see the [Panels](Panels) for more information):

| Button                                   | Name                               | Description                                                              |
|------------------------------------------|------------------------------------|--------------------------------------------------------------------------|
| ![](images/ug/panels-button.png)         | **Panels**                         | Opens panels on the right side of the Data Editor.                       |
| ![](images/ug/Calc-button.png)           | **Calc**                           | Opens the result cells calculation panel (`SUM`, `MAX`, `AVG`, etc.).    |
| ![](images/ug/Grouping-button.png)       | **Grouping**                       | Opens grouping panel window tools.                                       |
| ![](images/ug/Metadata-button.png)       | **Metadata**                       | Opens Metadata panel.                                                    |
| ![](images/ug/References-button.png)     | **References**                     | Opens References panel.                                                  |
| ![](images/ug/Value-button.png)          | **Value**                          | Opens Value Viewer.                                                      |
| ![](images/ug/Result-details-button.png) | **Result Details**/**Query Trace** | Opens the Result Details or Query Trace panel depending on the database. |

> **Note**: The **Result Details** panel is compatible with specific databases such
> as [BigQuery](Database-driver-BigQuery), while the **Query Trace** panel is available for [Cassandra](Cassandra)
> and Yugabyte CQL. For guidance on enabling **Query Trace**, see [Query Trace Panel article](Query-Trace-Panel).

## Bottom toolbar

The bottom toolbar provides the following buttons:

| Button                                                | Name                                          | Description                                                                                                                                                                                          |
|-------------------------------------------------------|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/ug/Refresh-button.png)                     | **Refresh**                                   | Refreshes the whole results set, including all items that are not visible on the screen, while its dropdown option allows to customize the refresh frequency over a specific period.                 |
| ![](images/ug/Save-button-Data-Editor.png)            | **Save**                                      | Saves all unsaved changes to the data such as adding, duplicating, deleting rows, inline editing of values. See [the Data Viewing and Editing](Data-Viewing-and-Editing) article for information. |
| ![](images/ug/Cancel-button-Data-Editor.png)          | **Cancel**                                    | Discards all unsaved changes to the data.                                                                                                                                                            |
| ![](images/ug/Edit-cell-value-button.png)             | **Edit cell value in separate dialog/editor** | Opens the cell in focus for editing in a separate editor or dialog box. See details in the [Cell Editor section](Data-Viewing-and-Editing#cell-editor) of our article.                            |
| ![](images/ug/Add-new-row-button.png)                 | **Add new row**                               | Adds a new empty row below the current row, see details in the [Adding, Copying and Deleting Rows section](Data-Viewing-and-Editing#rows-manipulation) of our article.                            |
| ![](images/ug/Duplicate-current-row-button.png)       | **Duplicate current row**                     | Copies the current rows and pastes the copy below the current row, see details in [Adding, Copying and Deleting Rows section](Data-Viewing-and-Editing#rows-manipulation) of our article.         |
| ![](images/ug/Delete-current-row-button.png)          | **Delete current row**                        | Colors the rows in focus in red to mark them for deletion, see details in the [Adding, Copying and Deleting Rows section](Data-Viewing-and-Editing#rows-manipulation) of our article.             |
| ![](images/ug/Move-to-first-row-button.png)           | **Move to first row**                         | Moves the focus (highlighting) from the current to the first row of the table.                                                                                                                       |
| ![](images/ug/Move-to-previous-row-button.png)        | **Move to previous row**                      | Moves the focus (highlighting) from the current to the previous row of the table.                                                                                                                    |
| ![](images/ug/Move-to-next-row-button.png)            | **Move to next row**                          | Moves the focus (highlighting) from the current to the next row of the table.                                                                                                                        |
| ![](images/ug/Move-to-last-row-button.png)            | **Move to last row**                          | Moves the focus (highlighting) from the current to the last row of the table.                                                                                                                        |
| ![](images/ug/Fetch-all-rows-button.png)              | **Fetch all data**                            | Fetches the whole result set making it ready for display. See the [Scrolling Results Page section](Navigation#scrolling-results-page) of our article.                                             |
| ![](images/ug/Configure-columns-visibility-icon.png)  | **Configure**                                 | Opens a menu with settings.                                                                                                                                                                          |
| ![](images/ug/fetch-size-window.png)                  | **Result-set fetch size**                     | Displays the initial fetch number of rows in the result set on loading or refreshing.                                                                                                                |
| ![](images/ug/Calculate-total-rows-button.png)        | **Calculate total row count**                 | Calculates the total number of rows in the table.                                                                                                                                                    |

To learn how many rows the table data contains, click the **Calculate total row count** button.
The number of rows appears in a status field next to the button: ![](images/ug/Calculate-rows-button.png)

> **Note**: Some of these buttons may be disabled and may not work if you are using a read-only connection, connecting to
> a read-only database or if you see the result of a complex query, such as joining two or more tables.

## Table status indicators

When working in the Data Editor grid, you might notice icons in the top left corner of each table. These icons are tools
to help you quickly understand why you may encounter limitations while attempting to edit data in specific tables. Here
is a guide to understanding what each icon means and how it can help you:

| Icon                                        | Indicator                                                   | Description                                                                                                               |
|---------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| ![](images/ug/no-unique-key-found.png)      | No unique key was found. Data modification is not possible. | The table lacks a unique key, restricting editing.                                                                        |
| ![](images/ug/unique-key-found.png)         | PRIMARY KEY `column_name`                                   | A unique key enables editing of the table.                                                                                |
| ![](images/ug/virtual-unique-key-found.png) | VIRTUAL PRIMARY KEY `column_name`.                          | A virtual key enables editing of the table. For more information about virtual keys, see [Virtual keys](Virtual-Keys). |
| ![](images/ug/table-metadata-not-found.png) | Table metadata not found. Data edit is not possible.        | Unavailable metadata prevents editing of the table.                                                                       |
| ![](images/ug/read-only-connection.png)     | Read-only connection.                                       | A read-only connection prevents any edits.                                                                                |

> **Tip**: In addition to table status indicators, you can highlight column headers. See [Hints](Data-View-and-Format#hints) for details.

## Column context menu

Each column has a context menu, accessed by clicking the downward arrow button ![](images/ug/downward-arrow.png), providing different filter options.

![](images/ug/column-submenu.png)

## Cell context menu
Every cell in the table data also has a context menu – right-click the cell to open the menu. The context menu provides the
following items:

| Menu Item               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Copy**                | Copies the content of the current cell or column to the clipboard.                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Advanced Copy**       | Opens advanced copy submenu that allows copying data with preset formatting parameters.                                                                                                                                                                                                                                                                                                                                                                                 |
| **Paste**               | Pastes the copied content to the cells in focus.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Advanced Paste**      | Pastes several values delimited with a tabulation or line break starting from the selected cell.                                                                                                                                                                                                                                                                                                                                                                        |
| **Delete**              | Deletes the row that has the cell in focus.<br/> **NOTE**: In fact, when users click **Delete**, the system only highlights the red row while the actual deletion happens when users click **Save**.                                                                                                                                                                                                                                                                    |
| **Edit**                | Opens a submenu enabling inline editing. See the [Data Viewing and Editing](Data-Viewing-and-Editing) article.                                                                                                                                                                                                                                                                                                                                                       |
| **Order**               | Displays a submenu that allows to specify ordering criteria for the data. The submenu contains the most common ordering options that can be applied to the column in focus. See details in [Data Filters](Data-Filters) article. By default, DBeaver orders data by sending a request to the server (the Server-side results ordering checkbox selected). To order data on the client side using DBeaver's internal algorithm, clear the checkbox. |
| **Filter**              | Displays a submenu that allows to specify filter criteria for the data. The submenu contains the most common filters that can be applied to the cell in focus. See details in [Data Filters](Data-Filters) article. By default, DBeaver filters data by sending a request to the server (the Server-side results ordering checkbox selected). To filter data on the client side using DBeaver's internal algorithm, clear the checkbox.            |
| **View/Format**         | Opens a submenu that provides options for formatting and modifying the view of data. See the [Data View and Format](Data-View-and-Format) article.                                                                                                                                                                                                                                                                                                                   |
| **Navigate**            | Opens a submenu that helps users to navigate through the table data. See the [Navigation](Navigation) article.                                                                                                                                                                                                                                                                                                                                                       |
| **Layout**              | Changes the layout of data, see the [Data View and Format](Data-View-and-Format#table-and-record-views) article.                                                                                                                                                                                                                                                                                                                                                     |
| **Export data**         | Opens the Data Transfer wizard that guides you through the steps to export data to a selected format. See the [Data Transfer](Data-transfer) article.<br/>**Note**: The system exports the whole result set including records that are not visible on the screen and preserves all applied data filters and ordering.                                                                                                                                                |
| **Generate SQL**        | Opens a submenu where you can select the type of SQL query to generate. See the [SQL Generation](SQL-Generation) article.                                                                                                                                                                                                                                                                                                                                            |
| **Generate Mock Data**  | Opens Mock Data Generator. See the [Mock Data Generation in DBeaver](Mock-Data-Generation) article.                                                                                                                                                                                                                                                                                                                                              |
| **Logical structure**   | Opens a submenu allowing you to write virtual column expressions, including use of functions, namespaces, and special variables like `row` and `table`. See the article about [Virtual column expressions](Virtual-column-expressions).                                                                                                                                                                                                                              |
| **Open with**           | Opens the data in external applications like Excel or a web browser.                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Toggle result panel** | Opens Value panel on the right side of the Data Editor.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Refresh**             | Refreshes the whole results set including all items that are not visible on the screen.                                                                                                                                                                                                                                                                                                                                                                                 |

## Additional features

### Disable metadata queries

If you want to improve performance and save money in databases where you pay for each query, you can stop reading the
metadata queries in the Data Editor. This means the editor would not automatically ask for information about tables and 
columns.

To enable, navigate to **Window -> Preferences -> Connections -> Metadata** and check the option **Do not read tables
information in SQL and data editors**.

- **Benefits**:
    - Makes the Editor work faster because it runs fewer queries.
    - Saves money in databases where each query costs you, by only running queries that you start yourself.

- **Disadvantages**:
    - You won't have auto-completion or other tools that need metadata.
    - Results from queries are read-only. To check if modifications are possible, look for an indicator in the top left
      corner of the table grid. For more information on indicators,
      see [Table status indicators](#table-status-indicators).

> **Tip**: This setting is particularly valuable for managing databases, such as:
>
> - [Amazon Athena](Database-driver-Amazon-Athena)  
> - [Amazon Redshift Serverless](Database-driver-Amazon-Redshift)  
> - [Amazon Timestream](Database-driver-Amazon-Timestream)  
> - [AWS DynamoDB](AWS-DynamoDB)  
> - [AWS Keyspaces](AWS-Keyspaces)  
> - [Databricks](Database-driver-Databricks)  
> - [Google BigQuery](Database-driver-BigQuery)  
> - [Google Cloud Spanner](Database-driver-Google-Cloud-Spanner)  
> - [Snowflake](Snowflake)  
>
> In general, any cloud database may charge for metadata queries, even when you're just browsing schema or table lists.