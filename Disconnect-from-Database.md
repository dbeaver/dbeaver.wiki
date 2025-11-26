<!-- frontmatter client=Desktop description="Disconnect from databases in DBeaver. Close active connections, manage sessions, and free up database resources when you're finished working." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Disconnect from Database](#disconnect-from-database)
<!-- END doctoc -->


## Disconnect from Database

You might need to disconnect from a database to free up resources or close transactions. To disconnect from a database, click the connection in the [Database Navigator](Database-Navigator) or [Projects](Projects) view, and then click the Disconnect button in the toolbar or click **Database -> Disconnect** on the main menu:

![](images/ug/Disconnect-from-DB.png)

You can also right-click the connection and click **Disconnect** on the context menu.

> **Note**: The Disconnect button and menu items are available only for those connections that are activated, that is, marked with the connected sign: ![](images/ug/DB-icon-connected.png).

When DBeaver disconnects from a database, its icon changes to its original state (not connected), for example, ![](images/ug/DB-icon-not-connected.png) for PostgreSQL database.

To disconnect from all active connections, click **Database -> Disconnect All** on the main menu.