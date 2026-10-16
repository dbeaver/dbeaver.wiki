<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Generate SQL in the Data editor](#generate-sql-in-the-data-editor)
- [Generate SQL in the Connections](#generate-sql-in-the-connections)
- [Generate and save DDL](#generate-and-save-ddl)
- [Generate SQL in diagrams](#generate-sql-in-diagrams)
- [Additional settings](#additional-settings)
<!-- END doctoc -->


DBeaver can generate SQL scripts automatically from database objects in the [Data Editor](Data-Editor)
and the [Connections](Database-Navigator).

## Generate SQL in the Data editor

1. Right-click on the database object in the Data Editor.
2. Click **Generate SQL**.
3. Choose an SQL command from the context menu.
4. The generated statement opens in a new window where you can review and copy it.

![](images/ug/Generate-SQL-from-Data-Editor.png)

## Generate SQL in the Connections

1. Right-click on a database object in the Connections.
2. Navigate to **Generate SQL**.
3. Choose the type of SQL statement you want.
4. The generated statement opens in a new window.

![](images/ug/Generate-SQL-from-Database-Navigator.png)

## Generate and save DDL

1. In **Connections**, select one or more database objects.
2. Right-click the selected objects and choose **Generate SQL -> DDL**.
3. Review the generated script in the SQL preview.
4. Select **Save to file**, choose a file location, and save the script.

## Generate SQL in diagrams

You can generate SQL from tables selected in a [Diagram](ER-Diagrams).

1. Select one or more tables in the diagram.
2. Right-click the selected tables.
3. Click **Generate SQL**.
4. Choose the SQL command.
5. The generated statement opens in a new window.

> **Tip**: To generate a `JOIN`, select multiple tables before opening the context menu.

## Additional settings

The generated SQL window has options to customize the output.

| Option                                  | Description                                                               |
|-----------------------------------------|---------------------------------------------------------------------------|
| **Use the fully qualified names**       | Includes `[schema name].[table name]` in table references                 |
| **Compact SQL**                         | Condenses the SQL script into a single line                               |
| **Separate foreign keys**               | Isolates foreign key definitions in the script                            |
| **Exclude auto-generated columns**      | Omits automatically generated columns                                     |
| **Use custom data/time format**         | Customizes date and time formats in the script                            |
| **Show comments**                       | Adds comments to the script                                               |
| **Show permissions**                    | Includes permission settings in the script                                |
| **Show full DDL**                       | Adds a full **Data Definition Language** section                          |
| **Show partitions DDL**                 | Adds partitioning info to the DDL section                                 |
| **Use explicit type cast**              | Adds explicit type casting for SQL values                                 |
| **Add `CAST` to parameters definition** | Adds explicit type conversion to parameter definitions                    |
| **Format SQL**                          | Applies database-specific SQL formatting options                          |
| **Save to file**                        | Saves the generated SQL script to a file                                  |

> **Note**: Available options vary depending on the database.