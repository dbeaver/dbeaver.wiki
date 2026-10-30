<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Legacy CSV driver](#legacy-csv-driver)
- [CSV Files driver connection settings](#csv-files-driver-connection-settings)
- [Features and capabilities](#features-and-capabilities)
  - [Advanced SQL query capabilities](#advanced-sql-query-capabilities)
  - [Structuring CSV files with a schema](#structuring-csv-files-with-a-schema)
    - [Why use a DDL file](#why-use-a-ddl-file)
    - [How to create a DDL file](#how-to-create-a-ddl-file)
  - [Folder structure](#folder-structure)
  - [Internal database](#internal-database)
  - [Additional features](#additional-features)
<!-- END doctoc -->


This guide provides instructions on how to set up and use CSV files with DBeaver. The **CSV Pro** driver allows you 
to work with CSV data as if it were in a database. You can retrieve data and apply filters, sorting, and other
operations, even combining data from multiple files.

> **Important**: When using the **CSV Pro** driver, all connected CSV files are read-only. To make changes, you need
> to update the original files outside DBeaver.

To work with CSV files, enter **CSV** in the search field on the initial **Connect to a database** page, then select the
**CSV** data source. On the next page, select **CSV Pro** as the primary driver. Community
Edition also provides **CSV Basic**, which supports only simple operations. For information on creating a connection,
see [Database Connection](Create-Connection).

![](images/database/csv/csv-drivers.png)

<!-- PRO versions: [LE, EE, UE] -->
> **Tip**: DBeaver can create a connection directly from [AI Chat](AI-chat#import-files).  
> 
> Upload one or more **CSV** files in AI Chat and click **Open as table**.

<!-- PRO versions: [UE, TE] -->
> You can open and work with CSV files stored in your [Cloud Storage](Cloud-Storage) directly in DBeaver. Double-click a file to
> create a temporary connection. Files opened during a session appear in the **File databases** folder in [Connections](Database-Navigator). These temporary connections are removed when you close DBeaver.

## Legacy CSV driver

In the **Community Edition**, a legacy **CSV Basic** driver is available. It supports only simple operations.

## CSV Files driver connection settings

This section describes how to set up a connection using the **CSV Pro** driver. The connection
settings page requires the following fields:

![](images/database/csv/csv-connection-page.png)

| **Field**                 | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Path/URL)** | Choose whether to connect using a local host path or a URL.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **File paths**            | Specify the location of the CSV file(s). The list displays file names, file type icons, and sizes. Select a column header to sort the list. Choose an action: <br><br> - **Edit**: Modify an existing file or folder selection. <br> - **Add**: Add a new file or folder. <br> - **Remove**: Delete a selected file or folder. <br><br> When **Editing** or **Adding**, choose from:<br><br> - **File**: Select a single file.<br> - **Folder**: Choose a directory containing multiple CSV files. For more details, see [Folder structure](#folder-structure) section. <br> - **Remote**: Access a remote folder via [Cloud Storage](Cloud-Storage). This feature is available only in Ultimate Edition. |
| **Driver name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Driver settings**       | If there are any specific driver settings, configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

For details on driver properties, see [File-based driver properties](File-based-driver-properties).

> **Tip**: When using the **Folder** option, DBeaver scans the directory up to two levels deep for CSV files. For more
> information, see [folder structure](#folder-structure). If you select a folder, DBeaver organizes files in schemas
> based on their directory structure.

## Features and capabilities

### Advanced SQL query capabilities

The **CSV Pro** driver supports the full range of SQL queries:

- **Simple queries** (e.g., `SELECT * FROM table`): Data is read directly from the CSV file.
- **Complex queries** (e.g., using `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`): When a complex query is executed for the
  first time, the driver imports the entire CSV file into an [internal database](#internal-database) to enable advanced SQL functions.
  Subsequent queries run faster because the data is already imported into internal database.

### Structuring CSV files with a schema

CSV files don’t include metadata about their structure, such as column names or data types. To enhance how DBeaver
interprets these files, you can define a schema using a DDL (Data Definition Language) file.

> For information on creating a virtual database structure from SQL files, see [DDL driver](Database-driver-DDL).

#### Why use a DDL file

A DDL file helps DBeaver interpret your data more accurately by defining:

- Column names
- Data types
- Optional indexes for better performance

#### How to create a DDL file

1. Create a `.ddl` file with the same name as your CSV file, placing it in the same directory (e.g., `employees.csv` and
   `employees.csv.ddl`).
2. Write a schema using the `CREATE TABLE` statement:

```ddl
CREATE TABLE employees (
  id INTEGER,
  name TEXT NOT NULL,
  age INTEGER,
  department TEXT
  );
  CREATE INDEX idx_employees_id ON employees (id);
```

You can also use the `WITH` clause to set a data range - add `firstRow` and `rowCount` to your `CREATE TABLE` statement:

```ddl
WITH (firstRow = 2, rowCount = 100)
```

- `firstRow` - row number to start reading from (default: 1)
- `rowCount` - maximum number of rows to read

> **Tip**: You can also set `firstRow` and `rowCount` in the [connection properties](File-based-driver-properties).
> DDL file settings take priority.

> **Important**: If the DDL file contains errors, DBeaver will ignore it. You can still query the file, but column
> types will be inferred from the data.

### Folder structure

When working with a folder containing multiple CSV files, DBeaver organizes them as follows:

| Folder structure        | Schema in DBeaver       |
|-------------------------|----------------------------------|
| Root files              | `Default` schema                 |
| Subfolder files         | Schema named after the subfolder |
| Files in deeper folders | Ignored                          |

If your folder looks like this:

```
Data/
├── employees.csv
├── sales.csv
└── Reports/
    └── monthly.csv
    └── yearly.csv
```

DBeaver will create:

- `Default` schema: `employees`, `sales`
- `Reports` schema: `monthly`, `yearly`

> **Tip**: To focus on specific files, consider selecting individual files or folders when configuring the connection.

### Internal database

When you execute a complex query (such as `WHERE`, `JOIN`, `GROUP BY`, or `ORDER BY`.), on an **CSV** file for the first
time, the **CSV Pro** driver processes the data by importing it into a temporary internal SQLite database.

By default, this internal database stores data temporarily on the disk during your session and is cleared when DBeaver
restarts. To speed up queries on the same file in future sessions, you can specify the `internalDbFilePath` option in the 
[**Driver properties** tab](File-based-driver-properties) (e.g., `C:\User\database.db`) to reuse the processed data.

![](images/database/csv/internal-database-settings.png)

### Additional features

DBeaver provides additional features compatible with **CSV Pro** driver, but not exclusive to it:

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data Transfer      | [Data Export](Data-export)                   |
| Data Visualization | [Visual Query Builder](Visual-Query-Builder) |
|                    | [Charts](Managing-Charts)                    |