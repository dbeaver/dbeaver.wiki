<!-- frontmatter client=Desktop description="Track and manage SQL query history in DBeaver. Filter queries, configure automatic cleanup, and view execution statistics." te_description="Track and manage SQL query history in Team Edition desktop. Filter queries, configure automatic cleanup, and view execution statistics." keywords="sql query history, query logging" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Properties](#properties)
  - [Query log storage and display settings](#query-log-storage-and-display-settings)
  - [SQL history database](#sql-history-database)
    - [Cleanup old records](#cleanup-old-records)
    - [Record task history](#record-task-history)
    - [Maintain the query history database](#maintain-the-query-history-database)
- [Clearing query history](#clearing-query-history)
<!-- END doctoc -->


The **Query Manager** provides a comprehensive view of all SQL queries executed in DBeaver. It logs queries
along with execution details such as execution time, duration, affected rows, and errors.

![](images/ug/Query-Manager.png)

The **Query Manager** allows you to:

- **Show or hide** session, transactions, and queries.
- **Store query logs** in a file and configure the number of displayed records.
- **Filter queries** by type, time range, connection, catalog, or schema. ![](images/commercial.png 'Available only in PRO')
- **Manage SQL history** by defining storage settings and enabling automatic cleanup. ![](images/commercial.png 'Available only in PRO')
- **Clear query history** manually or configure automatic deletion. ![](images/commercial.png 'Available only in PRO')

> **Note**: Query history is saved after a restart only
> in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition),
> and <a href="https://dbeaver.com/docs/team-edition/">Team</a> Editions.

To access the **Query Manager**:

- Go to **Window -> Show View -> Query Manager** in the DBeaver's [menu bar](Application-Window-Overview#menu-bar).
- Alternatively, click the arrow next to the [Transaction Log](Transaction-Log) button in the DBeaver's [toolbar](Application-Window-Overview#toolbar), then select **Query Manager** from the dropdown.

## Properties

To customize the **Query Manager** view, open the **context menu** in the **Query Manager** view.
You can also go to **Window -> Preferences -> Connections -> Query Manager**.

![](images/ug/Query-Manager-properties.png)

| Option                    | Description                                          |
|---------------------------|------------------------------------------------------|
| **User queries**          | Display queries manually executed by the user.       |
| **Filtered user queries** | Show queries that match specific filter criteria.    |
| **User scripts**          | Include SQL scripts executed by the user.            |
| **Utility functions**     | List internal system functions used by the database. |
| **Metadata read**         | Show queries that retrieve database metadata.        |
| **Metadata write (DDL)**  | Display queries that modify the database structure.  |
| **Sessions**              | Show active database sessions.                       |
| **Transactions**          | Display database transactions.                       |
| **Queries**               | Include executed SQL queries.                        |

> **Tip**: Click the **Refresh** button ![](images/icons/refresh.png) in the toolbar to update the **Query
Manager** and see the latest queries.

### Query log storage and display settings

To store query logs in a file and control how many entries appear in the **Query Manager**, configure the settings in 
**Window -> Preferences -> Connections -> Query Manager**.

| Setting                                     | Description                                                                                          |
|---------------------------------------------|------------------------------------------------------------------------------------------------------|
| **Max number of records to show**           | Sets the maximum number of query log entries displayed in the **Query Manager**.                     |
| **Save log to file(s)**                     | Enables query log storage. Select this option and specify the folder in **Log files folder**.        |
| **Log files folder**                        | Defines the location where query logs are saved.                                                     |
| **Days to store log**                       | Specifies how long logs are kept before being deleted.                                               |
| **Skip metadata queries** ![](images/commercial.png 'Available only in PRO') | Prevents Query Manager from storing queries that the application executes to read database metadata. |

> **Note**: Changes to storage settings take effect only after restarting the application.

<!-- PRO versions: [EE, AWS] start -->
<!--


### Filters

To filter queries in the **Query Manager** by time range, connection, catalog, or schema, open the filter settings:  

- Right-click in the **Query Manager** view and select **Filters**.  
- Click the **Filters** button ![](images/icons/filter-button.png) in the toolbar.

| Filter         | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| **Range from** | Shows queries executed after the selected date and time.                    |
| **Range to**   | Shows queries executed before the selected date and time.                   |
| **Connection** | Filters queries by a specific database connection or shows all connections. |
| **Catalog**    | Filters queries by one or more catalogs.                                    |
| **Schema**     | Filters queries by one or more schemas.                                     |

Once you've selected the filters, use the following buttons:  

- **Apply Filters** – Applies the selected filters and updates the query list.  
- **Reset Filters** – Clears all selected filters and restores the default view.  


-->
### SQL history database

By default, DBeaver stores query history in a local database file. You can check its location in **Window ->
Preferences -> Connections -> Query Manager -> SQL History Database** or by clicking the **Database settings** button in the
**Query Manager's** toolbar.

- The **Database path** field shows the current location of the query history database (`qmdb` file).
- This file (H2 database) contains all logged queries, their execution times, and related metadata.

> **Note**: Modifying or deleting this file may result in losing the query history.

#### Cleanup old records

DBeaver provides an option to automatically remove old query history records. To enable this feature:

1. Navigate to **Window -> Preferences -> Connections -> Query Manager -> SQL History Database**
2. Select the **Cleanup old records** checkbox. 
3. Specify the **Days to keep history**. It will retain only the records from the specified number of days and delete
   older entries.

When you select **Apply** or **OK**, DBeaver asks for confirmation and starts the cleanup immediately. It then
runs the cleanup once a day.

> **Tip**: If you set **Days to keep history** to 1, DBeaver will retain only the records from the last day, removing
> everything older than that during cleanup.

#### Record task history

Select **Record task history** to save task runs in the local task history storage.

#### Maintain the query history database

Use the buttons in the **Maintenance** section to manage the query history database:

| Button                  | Description                                                                                  |
|-------------------------|----------------------------------------------------------------------------------------------|
| **Backup database**     | Saves a backup copy of the query history database.                                            |
| **Repair database**     | Repairs the database. Back up the database first because repair can result in lost query history. |
| **Compact database**    | Compacts the database. Back up the database first because compaction can result in lost query history. |
| **Clean database**      | Deletes all SQL queries from the database.                                                    |

<!-- PRO versions: [EE, AWS] end -->

## Clearing query history

You can erase all entries from the **Query Manager** by clicking the **Clear Log** button ![](images/icons/clear-log-button.png) in the view's toolbar.  

- In **Community Edition**, the query history is automatically deleted after a restart.
- You can clear history manually by going to **Help -> Clear History** and selecting **Query Log History**. ![](images/commercial.png 'Available only in PRO')