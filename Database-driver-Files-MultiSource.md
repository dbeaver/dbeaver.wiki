<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Multi Format driver connection settings](#multi-format-driver-connection-settings)
- [Features and capabilities](#features-and-capabilities)
  - [Advanced SQL query capabilities](#advanced-sql-query-capabilities)
  - [Folder structure](#folder-structure)
  - [Internal database](#internal-database)
  - [Additional features](#additional-features)
<!-- END doctoc -->

This guide explains how to set up and use the **Multi Format** driver in DBeaver. This driver allows
you to work with multiple files of different formats within a single connection, including:

- [CSV](Database-driver-CSV)
- [JSON](Database-driver-JSON)
- [Parquet](Database-driver-Parquet)
- [XML](Database-driver-XML)
- [XLSX](Database-driver-XLSX)

You can query data from different sources simultaneously, apply filters and sorting, and even join data across files.

> **Important**: When using the **Multi Format** driver, all connected files are read-only. To make changes,
> update the original files outside DBeaver.

To work with multiple files of different formats, enter **Multi Format** in the search field on the initial
**Connect to a database** page, then select the **Multi Format** data source. For information on creating a connection, see
[Database Connection](Create-Connection).

![](images/database/multi-format/multi-format-drivers.png)
<!-- PRO versions: [UE, TE] -->
> You can open and work with files stored in your [Cloud Storage](Cloud-Storage) directly in DBeaver. Double-click a file to
> create a temporary connection. Files opened during a session appear in the **File databases** folder in [Connections](Database-Navigator). These temporary connections are removed when you close DBeaver.

## Multi Format driver connection settings

This section describes how to set up a connection using the **Multi Format** driver. The connection settings page
requires the following fields:

![](images/database/multi-format/multi-source-connection-page.png)

| **Field**                 | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Path/URL)** | Choose whether to connect using a local host path or a URL.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **File paths**            | Specify the location of the Multi Source file(s). The list displays file names, file type icons, and sizes. Select a column header to sort the list. Choose an action: <br><br> - **Edit**: Modify an existing file or folder selection. <br> - **Add**: Add a new file or folder. <br> - **Remove**: Delete a selected file or folder. <br><br> When **Editing** or **Adding**, choose from:<br><br> - **File**: Select a single file.<br> - **Folder**: Choose a directory containing multiple files. For more details, see [Folder structure](#folder-structure) section. <br> - **Remote**: Access a remote folder via [Cloud Storage](Cloud-Storage). This feature is available only in Ultimate Edition. |
| **Driver name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Driver settings**       | If there are any specific driver settings, configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

> **Tip**: When using the **Folder** option, DBeaver scans the directory up to two levels deep for supported
> files. If the folder contains multiple files, DBeaver organizes them into schemas based on their directory
> structure. For more information, see [folder structure](#folder-structure).

## Features and capabilities

### Advanced SQL query capabilities

The **Multi Format** driver supports the full range of SQL queries:  

- **Simple queries** (e.g., `SELECT * FROM table`): Data is read directly from the files.
- **Complex queries** (e.g., using `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`): When a complex query is executed for the
  first time, the driver imports the data from all selected files into an [internal database](#internal-database) to
  enable advanced SQL functions. Subsequent queries run faster because the data is already imported into an internal
  database.

> **Note**: If you join data from different files, they must be opened in the same connection.

### Folder structure

When working with multiple files and folders, DBeaver organizes them as follows:  

| Location                | Schema in DBeaver       |  
|-------------------------|----------------------------------|  
| Root files              | `Default` schema                 |  
| Subfolder files         | Schema named after the subfolder |  
| Files in deeper folders | Ignored                          |  

If your folder structure looks like this:  

```
Data/
├── employees.csv
├── sales.json
└── Reports/
    ├── monthly.xml
    ├── yearly.parquet
    └── summary.xlsx
```  

DBeaver will create:  

- `Default` schema: `employees`, `sales`  
- `Reports` schema: `monthly`, `yearly`, `summary`  

> **Tip**: To focus on specific files, consider selecting individual files or folders when configuring the connection.  

### Internal database

When you execute a complex query (such as `WHERE`, `JOIN`, `GROUP BY`, or `ORDER BY`.) on multiple files for the first
time, the **Multi Format** driver processes the data by importing it into a temporary internal SQLite database.

By default, this internal database stores data temporarily on the disk during your session and is cleared
when DBeaver restarts. To speed up queries on the same files in future sessions, you can specify the
`internalDbFilePath` option in the **Driver properties** tab (e.g., `C:\User\database.db`) to reuse the processed data.

![](images/database/multi-format/internal-database-settings.png)

> For more details on driver properties, see [File-based driver properties](File-based-driver-properties).

### Additional features

DBeaver provides additional features compatible with the **Multi Format** driver, but not exclusive to it:

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data Transfer      | [Data Export](Data-export)                   |
| Data Visualization | [Visual Query Builder](Visual-Query-Builder) |
|                    | [Charts](Managing-Charts)                    |