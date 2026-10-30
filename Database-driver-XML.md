<!-- frontmatter client=Desktop description="Run SQL to XML queries in DBeaver with the XML driver. Execute complex queries with WHERE, JOIN, and GROUP BY on XML data sources." te_description="Run SQL to XML queries in DBeaver Team Edition with the XML driver. Execute complex queries with WHERE, JOIN, and GROUP BY on XML data sources." keywords="sql to xml query, xml jdbc" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [XML Files driver connection settings](#xml-files-driver-connection-settings)
- [Features and capabilities](#features-and-capabilities)
  - [Advanced SQL query capabilities](#advanced-sql-query-capabilities)
  - [Structuring XML files with a schema](#structuring-xml-files-with-a-schema)
    - [How to create a DDL file](#how-to-create-a-ddl-file)
  - [Folder structure](#folder-structure)
  - [Internal database](#internal-database)
  - [Additional features](#additional-features)
<!-- END doctoc -->

This guide provides instructions on how to set up and use XML files with DBeaver. The **XML** driver supports
standard XML files, including both attribute-based and nested element-based structures. You can retrieve data and apply
filters, sorting, and other operations, even combining data from multiple files.

> **Important**: When using the **XML** driver, all connected **XML** files are read-only. To make changes,
> you need to update the original files outside DBeaver.

To work with XML files, enter **XML** in the search field on the initial **Connect to a database** page, then select the
**XML** data source. For information on creating a connection, see
[Database Connection](Create-Connection).

![](images/database/xml/xml-drivers.png)

<!-- PRO versions: [LE, EE, UE] -->
> **Tip**: DBeaver can create a connection directly from [AI Chat](AI-chat#import-files).  
> 
> Upload one or more **XML** files in AI Chat and click **Open as table**.

<!-- PRO versions: [UE, TE] -->
> You can open and work with XML files stored in your [Cloud Storage](Cloud-Storage) directly in DBeaver. Double-click a file to
> create a temporary connection. Files opened during a session appear in the **File databases** folder in [Connections](Database-Navigator). These temporary connections are removed when you close DBeaver.

## XML Files driver connection settings

This section describes how to set up a connection using the **XML** driver. The connection settings page
requires the following fields:

![](images/database/xml/xml-connection-page.png)

| **Field**                 | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Path/URL)** | Choose whether to connect using a local host path or a URL.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **File paths**            | Specify the location of the XML file(s). The list displays file names, file type icons, and sizes. Select a column header to sort the list. Choose an action: <br><br> - **Edit**: Modify an existing file or folder selection. <br> - **Add**: Add a new file or folder. <br> - **Remove**: Delete a selected file or folder. <br><br> When **Editing** or **Adding**, choose from:<br><br> - **File**: Select a single file.<br> - **Folder**: Choose a directory containing multiple XML files. For more details, see [Folder structure](#folder-structure) section. <br> - **Remote**: Access a remote folder via [Cloud Storage](Cloud-Storage). This feature is available only in Ultimate Edition. |
| **Driver name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Driver settings**       | If there are any specific driver settings, configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

For details on driver properties, see [File-based driver properties](File-based-driver-properties).

> **Tip**: When using the **Folder** option, DBeaver scans the directory up to two levels deep for XML files. For
> more information, see [folder structure](#folder-structure). If you select a folder, DBeaver organizes files in
> schemas based on their directory structure.

## Features and capabilities

### Advanced SQL query capabilities

The **XML** driver supports the full range of SQL queries:

- **Simple queries** (e.g., `SELECT * FROM table`): Data is read directly from the XML file.
- **Complex queries** (e.g., using `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`): When a complex query is executed for the
  first time, the driver imports the entire XML file into an [internal database](#internal-database) to enable advanced SQL
  functions. Subsequent queries run faster because the data is already imported into an internal database.

### Structuring XML files with a schema

To enhance how DBeaver interprets XML files, you can define a schema using a DDL (Data Definition Language) file.

> For information on creating a virtual database structure from SQL files, see [DDL driver](Database-driver-DDL).

#### How to create a DDL file

1. Create a `.ddl` file with the same name as your XML file, placing it in the same directory (e.g., `employees.xml` and
   `employees.xml.ddl`).
2. Write a schema using the `CREATE TABLE` statement:

```ddl
CREATE TABLE employees
(
    id         INTEGER,
    name       TEXT NOT NULL,
    age        INTEGER,
    department TEXT
);
```

You can also use the `WITH` clause to set a data range - add `firstRow` and `rowCount` to your `CREATE TABLE` statement:

```ddl
WITH (firstRow = 2, rowCount = 100)
```

- `firstRow` - row number to start reading from (default: 1)
- `rowCount` - maximum number of rows to read

> **Tip**: You can also set `firstRow` and `rowCount` in the [connection properties](File-based-driver-properties).
> DDL file settings take priority.

> **Important**: If the DDL file contains errors, DBeaver will ignore it.

### Folder structure

When working with a folder containing multiple XML files, DBeaver organizes them as follows:

| Folder structure        | Schema in DBeaver       |
|-------------------------|----------------------------------|
| Root files              | `Default` schema                 |
| Subfolder files         | Schema named after the subfolder |
| Files in deeper folders | Ignored                          |

If your folder looks like this:

```
Data/
├── employees.xml
├── sales.xml
└── Reports/
    └── monthly.xml
    └── yearly.xml
```

DBeaver will create:

- `Default` schema: `employees`, `sales`
- `Reports` schema: `monthly`, `yearly`

> **Tip**: To focus on specific files, consider selecting individual files or folders when configuring the connection.

### Internal database

When you execute a complex query (such as `WHERE`, `JOIN`, `GROUP BY`, or `ORDER BY`.), on an **XML** file for the first
time, the **XML** driver processes the data by importing it into a temporary internal SQLite database.

By default, this internal database stores data temporarily on the disk during your session and is cleared when DBeaver
restarts. To speed up queries on the same file in future sessions, you can specify the `internalDbFilePath` option in
the [**Driver properties** tab](File-based-driver-properties) (e.g., `C:\User\database.db`) to reuse the processed data.

![](images/database/xml/internal-database-settings.png)

### Additional features

DBeaver provides additional features compatible with **XML** driver, but not exclusive to it:

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data Transfer      | [Data Export](Data-export)                   |
| Data Visualization | [Visual Query Builder](Visual-Query-Builder) |
|                    | [Charts](Managing-Charts)                    |