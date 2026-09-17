<!-- frontmatter client=Desktop description="Learn how the Session Manager allows you to terminate, disconnect, view, and search for sessions." keywords="dbeaver session manager" headline="DBeaver Documentation | Session Manager Guide" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
- [How to use](#how-to-use)
<!-- END doctoc -->


The Session Manager in DBeaver lets you view, search, and manage active database sessions - including
terminating or disconnecting them.

## Supported databases

- Altibase
- [AlloyDB](Database-driver-AlloyDB-for-PostgreSQL) ![](images/commercial.png 'Available only in PRO')
- [Db2 for LUW](Database-driver-IBM-Db2)
- Exasol
- Fujitsu Enterprise Postgres
- [Greenplum](Database-driver-Greenplum)
- [MariaDB](Database-driver-MariaDB)
- [MongoDB](MongoDB) ![](images/commercial.png 'Available only in PRO')
- [MySQL](Database-driver-MySQL)
- [MySQL on Google Cloud](Database-driver-MySQL-on-Google-Cloud) ![](images/commercial.png 'Available only in PRO')
- [Netezza](Database-driver-Netezza) ![](images/commercial.png 'Available only in PRO')
- [Oracle](Oracle)
- [PostgreSQL](Database-driver-PostgreSQL)
- [PostgreSQL on Google Cloud](Database-driver-PostgreSQL-on-Google-Cloud)
- [Redshift](Database-driver-Amazon-Redshift) ![](images/commercial.png 'Available only in PRO')
- [Microsoft SQL Server](Database-driver-Microsoft-SQL-Server)
- [Microsoft SQL Server on Google Cloud](Database-driver-Microsoft-SQL-Server-on-Google-Cloud) ![](images/commercial.png 'Available only in PRO')

## How to use

To open the Session Manager:

1. In the [**Connections**](Database-Navigator), navigate to your desired database.
2. Go to the **Administer** section.

    ![](images/ug/tools/session_manager/administer-section.png)

3. Double-click on **Session Manager** or right-click and select **View Session Manager**.

![](images/ug/tools/session_manager/session-manager-editor.png)

Right-click a session or select it and use the toolbar buttons at the bottom of the editor. Available actions depend on your database type.

| Button                          | Image                                                                      | Description                                                                            |
|---------------------------------|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| **Kill Session**                | ![](images/icons/kill-session-text-button.png)               | Terminates the selected session forcefully.                                            |
| **Disconnect Session**          | ![](images/icons/disconnect-session-button.png)         | Disconnects the selected session from the server.                                      |
| **Show Active/All Connections** | ![](images/icons/show-active-all-connections-button.png)        | Toggles between active sessions only and all sessions.                                 |
| **Show Background**             | ![](images/icons/show-background-connections-button.png) | Shows background processes running in the session.                                     |
| **Show Inactive**               | ![](images/icons/show-inactive-connections-button.png)   | Shows inactive sessions.                                                               |
| **Refresh**                     | ![](images/icons/refresh-sessions-button.png)           | Updates the session list.                                                              |
| **Configure Auto-Refresh**      | ![](images/icons/configure-auto-refresh-button.png)                        | Sets up automatic session list refresh.                                                |
| **SQL Script**                  | ![](images/icons/sql-button.png)                                           | Runs a SQL script that displays sessions as a table.                                   |







