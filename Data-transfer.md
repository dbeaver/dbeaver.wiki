<!-- frontmatter client=Desktop description="Learn how to import and export data in many formats including csv, copy data from one database to another, and move data between tables." keywords="dbeaver data transfer, dbeaver import csv, dbeaver copy data from one database to another" headline="DBeaver Documentation | Data Transfer" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported formats](#supported-formats)
- [Export data](#export-data)
- [Import data](#import-data)
- [Transfer data between database tables](#transfer-data-between-database-tables)
<!-- END doctoc -->


Data transfer is a crucial feature that enables you to export and import data in various formats as well as moving data
between tables in the same or to different databases.

The data transfer operation runs in the background, allowing you to continue working with your database
during the export or import process. However, try to avoid changing data in the tables that have been selected for
export or import until the process is complete.

## Supported formats

| **Export**                           | **Import**               |
|--------------------------------------|--------------------------|
| `Database` (table-to-table transfer) | `CSV`                    |
| `CSV`                                | `XLSX` ![](images/commercial.png 'Available only in PRO') |
| `DbUnit`                             | `XML` ![](images/commercial.png 'Available only in PRO')  |
| `HTML`                               | `Table`                  |
| `JSON`                               |                          |
| `Markdown`                           |                          |
| `SQL`                                |                          |
| `Source code`                        |                          |
| `TXT`                                |                          |
| `XML`                                |                          |
| `Parquet` ![](images/commercial.png 'Available only in PRO')          |                          |
| `XLSX` ![](images/commercial.png 'Available only in PRO')             |                          |

## Export data

DBeaver allows you to export data from your database to various formats for use in other systems or applications. 

> For more details, see [Data Export](Data-export).

![](images/dt/dt-export-format.png)

Depending on the selected format, exporting allows you to:

- export query results, fetched rows, or entire tables.
- adjust data extraction, formatting, and encoding options.
- set options for delimiters, character encoding, or `NULL` values.
- use advanced features like multi-threading for large exports or adding data to existing files (e.g., Excel).
- save export configurations as tasks for repeated use.

## Import data

DBeaver enables you to import data from external sources into your database, making it easy to fill tables with new or updated information. 

> For more details, see [Data Import](Data-import).

![](images/dt/import/data-transfer-csv-import-source.png)

Depending on the selected format, importing allows you to:

- import data into tables from external files or sources.
- map columns from source files to database tables.
- adjust file-specific settings like headers, date formats, and `NULL` handling.
- use advanced options like multi-sheet imports or specifying a timezone.
- save import configurations as tasks for repeated use.

<!-- PRO versions: [CE, EE, UE] start -->
## Transfer data between database tables

DBeaver provides data migration capabilities, allowing you to both export and import data between database
tables. You can transfer data from one table to another within the same database or between different databases. For
more detailed instructions, see [Data Migration](Data-migration).

![](images/dt/dt_migration/data-transfer-export-target.png)
<!-- PRO versions: [CE, EE, UE] end -->