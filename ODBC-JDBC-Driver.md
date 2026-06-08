<!-- frontmatter client=Desktop te_description="Configure JDBC & ODBC connections in Team Edition. Use native ODBC database drivers to connect to any database via driver manager setup." description="An ODBC driver allows you to create a connection to almost any database with that driver in DBeaver. Learn how to create an ODBC connection." keywords="dbeaver odbc, dbeaver odbc connection, dbeaver odbc driver" headline="DBeaver Documentation | ODBC JDBC Driver" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.
<!-- START doctoc -->
#### Table of contents
- [Installing ODBC driver manager](#installing-odbc-driver-manager)
- [Installing ODBC drivers](#installing-odbc-drivers)
- [Configuring ODBC data sources](#configuring-odbc-data-sources)
- [Creating ODBC connections in DBeaver](#creating-odbc-connections-in-dbeaver)
- [Making existing DBeaver connections use ODBC driver](#making-existing-dbeaver-connections-use-odbc-driver)
<!-- END doctoc -->

ODBC allows you to create a connection to almost any database in DBeaver by using native ODBC drivers. You can use it as
an alternative to DBeaver drivers, or if DBeaver does not have a driver for your database.

As of now, we aim to support any ODBC drivers. However, the following database drivers have been verified for
compatibility:

- [Amazon Athena](Database-driver-Amazon-Athena)
- [Amazon Redshift](Database-driver-Amazon-Redshift)
- [BigQuery](Database-driver-BigQuery)
- [DB2 for LUW](Database-driver-IBM-Db2)
- [DB2 for IBM i](Database-driver-IBM-Db2)
- [MariaDB](Database-driver-MariaDB)
- [MySQL](Database-driver-MySQL)
- Microsoft Access
- [Oracle](Oracle)
- [PostgreSQL](Database-driver-PostgreSQL)
- [SQL Server](Database-driver-Microsoft-SQL-Server)
- [SQLite](Database-driver-SQLite)
- [Snowflake](Snowflake)

> **Important**: DBeaver does not and will not support 32-bit ODBC drivers due to the technical limitations of the
64-bit Java Virtual Machine (JVM).

## Installing ODBC driver manager

DBeaver works with ODBC drivers using ODBC driver manager. A driver manager is a component is installed in
your operating system that provides access to drivers written in native programming languages.

- On **Windows**, a driver manager is already installed by default.
  <br>You can access it by pressing <kbd>WIN+R</kbd> and typing `odbcad32`.
- On **Linux** and **macOS**, you need to install this component separately.
  <br>We recommend the [iODBC driver manager](https://www.iodbc.org/) as it's confirmed to work flawlessly
  with DBeaver against Linux and macOS. To install, follow the provided instructions.
  <br>You can access it by typing `iodbcadm-gtk` in the terminal.

## Installing ODBC drivers

- On **Windows**, it's done by installing a driver using Windows Installer (`.msi`).
  The installation is the same as for any other software.
- On **Linux** and **macOS**, a driver can be either installed from a package manager or by building it manually.
  <br>Once a driver is installed, you need to add it to the driver manager. Open the driver manager,
  go to **ODBC Drivers** tab, press **Add a driver** and select required files.

## Configuring ODBC data sources

**Note: The process is mostly the same for all operating systems.**

1. Open the driver manager
1. Go to **User DSN** or **System DSN** tab
    1. Choose **User DSN** if you want to create a data source accessible only by the current user
    1. Choose **System DSN** if you want to create a data source accessible by all users
1. Click **Add** and choose the appropriate driver
1. Configure data source settings and click **OK**

## Creating ODBC connections in DBeaver

Open the **New Database Connection** dialog and select **ODBC** (Not **ODBC - Legacy**).

If you want to use a **configured ODBC data source**, switch to **Data Source** connection type and choose it from a
drop-down menu:

| Data Source                                     | Data Source (drop-down)                                  |
|-------------------------------------------------|----------------------------------------------------------|
| ![](images/odbc/odbc-connection-datasource.png) | ![](images/odbc/odbc-connection-datasource-dropdown.png) |

If you want to use an **ODBC driver directly** and manually configure connection parameters, switch to **Manual**
connection type and choose an appropriate driver from a drop-down menu and fill the rest of the fields according to your
configuration:

| Manual                                      | Manual (drop-down)                                   |
|---------------------------------------------|------------------------------------------------------|
| ![](images/odbc/odbc-connection-manual.png) | ![](images/odbc/odbc-connection-manual-dropdown.png) |

## Making existing DBeaver connections use ODBC driver

DBeaver allows you to replace the underlying database driver of a connection with our ODBC driver.
This is not the same as creating a new ODBC connection as it keeps all database-specific functionality untouched.

> **Note**: In this mode, you can't use database-specific authentication methods and settings.

To do so, open existing connection and choose **ODBC** as the driver type from the drop-down menu:

![](images/odbc/odbc-connection-substitution.png)