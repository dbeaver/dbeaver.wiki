<!-- frontmatter client=Desktop te_description="Compare database schema in Team Edition. Postgres schema compare with DDL scripts, migration reports, and Liquibase changelog support." description="Learn how to compare databases or schemas using DBeaver’s Schema Compare feature. Generate DDL scripts and migration reports." keywords="dbeaver compare two databases, dbeaver schema compare" -->
<!-- META products: [EE, UE, TE] -->
> **Note**: This feature is available in [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
- [Schema Compare process](#schema-compare-process)
  - [Select two entities to compare](#select-two-entities-to-compare)
  - [Specify objects for comparison](#specify-objects-for-comparison)
  - [Schema Compare settings](#schema-compare-settings)
  - [Results view](#results-view)
    - [Save operation as a task](#save-operation-as-a-task)
- [Schema Compare global preferences](#schema-compare-global-preferences)
- [Configure Liquibase extension libraries](#configure-liquibase-extension-libraries)
- [Troubleshooting](#troubleshooting)
<!-- END doctoc -->

DBeaver lets you compare two database structures and see how they differ. You can compare schemas or full
databases, view the changes in a clean diff, and generate scripts to bring one side in sync with the other. Under the
hood, DBeaver uses Liquibase snapshots to read metadata from both sides and highlight the differences between
them.

## Supported databases

- Amazon RDS MariaDB
- Amazon RDS MySQL
- Amazon RDS Oracle
- [BigQuery](Database-driver-BigQuery)
- CockroachDB
- [DB2 for LUW](Database-driver-IBM-Db2)
- [DB2i](Database-driver-IBM-Db2)
- EnterpriseDB
- [Google Cloud MSSQL](Database-driver-Microsoft-SQL-Server-on-Google-Cloud)
- [Google Cloud MySQL](Database-driver-MySQL-on-Google-Cloud)
- [Google Cloud PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud)
- [Greenplum](Database-driver-Greenplum)
- HSQL
- Informix
- [MariaDB](Database-driver-MariaDB)
- [MySQL](Database-driver-MySQL)
- [Netezza](Database-driver-Netezza)
- [Oracle](Oracle)
- [PostgreSQL](Database-driver-PostgreSQL)
- SAP HANA
- [Snowflake](Snowflake)
- [SQL Server](Database-driver-Microsoft-SQL-Server)
- [SQLite](Database-driver-SQLite)
- [Teradata](Database-driver-Teradata)
- Vertica
- YugabyteDB

## Schema Compare process

### Select two entities to compare

1. In the **Connections**, select two objects you want to compare - schemas or databases, depending on what your
   database supports

    > **Tip**: You can also start a compare through AI by sending a short request in AI chat. For supported commands,
    see [Data transfer actions](Data-Transfer-Actions).

2. Open the context menu
3. Choose **Compare/Migrate** -> **Compare/Migrate Schema** to open the comparison window

    ![](images/ug/tools/schema_compare/schema-compare-navigator.png)

### Specify objects for comparison

1. Make sure you selected the correct objects

    > **Tip**: If needed, switch source and target using **Swap sources**.

    ![](images/ug/tools/schema_compare/schema-compare-settings.png)

    Select only containers that actually hold tables:

    - **Schemas** - when the database supports schemas
    - **Databases** - when the database uses catalogs but not schemas
    - **Individual objects** - such as tables or views, when supported by the driver
    - **Datasources** - when the database doesn’t support schemas or catalogs

    > **Tip**: Use [Preferences](#schema-compare-global-preferences) to adjust additional Schema Compare options.

2. If everything looks right, click **Next** to continue to comparison settings

### Schema Compare settings

1. Review and adjust the settings you want to use

     ![](images/ug/tools/schema_compare/schema-compare-settings-types.png)

    | Setting                       | Description                                                                                                                                                                                                                     |
    |-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Export result to the file** | Additionally saves the generated diff to a file.                                                                                                                                                                                |
    | **Output folder**             | Folder where the generated file will be saved. Enabled only when **Export result to the file** is turned on.                                                                                                                    |
    | **Output file pattern**       | Lets you use variables such as database name or timestamp to build the file name. Enabled only when **Export result to the file** is turned on. See more details about [Pre-configured variables](Pre-configured-Variables). |
    | **Report Engine**             | Selects the output format: **DDL**, **Change Log**, **JSON**, **YAML**, or **Plain text**. Enabled only when **Export result to the file** is turned on.                                                                        |
    | **Object types**              | Chooses which structural objects to include in comparison (tables, columns, keys, views, etc.). With Liquibase PRO, you can work with extended metadata. For details, see the [Liquibase PRO guide](Liquibase-PRO).          |
    | **Create missing objects**    | Enables generation of `CREATE` statements for objects missing on target.                                                                                                                                                        |
    | **Alter existing objects**    | Enables generation of `ALTER` statements for changed objects.                                                                                                                                                                   |
    | **Drop unexpected objects**   | Enables generation of `DROP` statements for objects missing on source.                                                                                                                                                          |
    | **Case insensitive compare**  | Ignores case differences in object names (`test` vs `TesT`).                                                                                                                                                                    |

2. Click **Proceed** to generate the diff report

<!-- PRO versions: [UE] -->
> **Tip**: You can export the results of a Schema Compare operation to a remote file system
> via [Cloud Storage](Cloud-Storage) using the **Browser remote file system**
> button ![](images/icons/browser-remote-file-system-button.png).

### Results view

By default, you get a **DDL** diff. It shows the `CREATE`, `ALTER`, and `DROP` statements you need to run to make the
target schema match the source schema.

![](images/ug/tools/schema_compare/schema-compare-result-ddl.png)

Use the action panel to manage the results:

| Button/Option      | Description                                                                                                              |
|--------------------|--------------------------------------------------------------------------------------------------------------------------|
| **All**            | Enables all changes in the changes tree.                                                                                 |
| **None**           | Disables all changes in the changes tree.                                                                                |
| **Refresh Report** | Updates the comparison report to reflect any changes made to the selection or schema.                                    |
| **Show log**       | Opens the Schema Compare log. You can control the log detail level in [Preferences](#schema-compare-global-preferences). |
| **Export**         | Exports the current diff report to a `.txt` file.                                                                        |
| **Save**           | Saves the current state of the report.                                                                                   |
| **Copy**           | Copies the generated SQL or report text to the clipboard.                                                                |
| **Open in Editor** | Opens the current diff report in the [SQL Editor](SQL-Editor).                                                        |
| **Migrate**        | Executes the generated SQL statements on the target database, applying all selected changes.                             |

> **Warning**: Migration can’t be undone automatically. Make sure you have a [backup or can restore](Backup-Restore)
> the target database before applying changes.

#### Save operation as a task

If you run Schema Compare regularly, save it as a task. You can execute the task at any time or
add it to a [schedule](Task-Scheduler).

You can also include Schema Compare in a [composite task](Composite-Tasks). For example, if you export the result
as a script, the next step in the composite task can run that script automatically.

## Schema Compare global preferences

Go to **Preferences -> Editors -> Schema Compare** to configure global Schema Compare settings.

| Setting                                    | Description                                                                                                                                                                         |
|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Create missing objects**                 | Include `CREATE` statements for objects that exist only on the source side.                                                                                                         |
| **Alter existing objects**                 | Include `ALTER` statements for objects that differ between sides.                                                                                                                   |
| **Drop unexpected objects**                | Include `DROP` statements for objects that exist only on the target side.                                                                                                           |
| **Case insensitive compare**               | Ignore case differences in object names when comparing structures. The exact behavior depends on the database.                                                                      |
| **Quote all objects names in the DDL log** | Define how object names are quoted in the generated DDL log. When enabled, all object names are quoted. Otherwise, only reserved words or names with special characters are quoted. |
| **Log Level**                              | Set how much detail appears in the log: **OFF**, **SEVERE**, **WARNING**, **INFO**, **DEBUG**.                                                                                      |
| **Import Liquibase Pro Key**               | Import a Liquibase PRO license key. For details, see [Liquibase PRO](Liquibase-PRO).                                                                                             |

## Configure Liquibase extension libraries

Add database-specific Liquibase extensions for schema comparison and changelog generation.

This setting is separate from the Liquibase PRO license key.

1. Go to **Preferences -> Editors -> Schema Compare -> Liquibase Extension Libraries**.

    ![](images/ug/tools/schema_compare/liquibase-extension-libraries.png)

2. Choose one of the following options:

    - Select **Add JARs...** to add local extension libraries.
    - Select **Add Maven artifact...** to add an extension from Maven.

    DBeaver downloads Maven artifacts and their dependencies when you apply the configuration.

3. Select an extension and choose **Remove** to remove it.
4. Apply the configuration.

DBeaver validates the selected archives before saving the configuration and reports invalid extension libraries. The
configured extensions load alongside the bundled Liquibase providers for schema comparison and report generation.

> **Important**: Restart DBeaver after changing the extension libraries to apply the changes.

## Troubleshooting

If a comparison fails or produces unexpected results, try reducing the set of objects you compare. Some databases
supported by Liquibase may expose metadata differently through JDBC.

[Turn off specific object types](#schema-compare-settings) - such as sequences or views - and
run the comparison again. This often helps when a driver returns incomplete or unusual metadata.