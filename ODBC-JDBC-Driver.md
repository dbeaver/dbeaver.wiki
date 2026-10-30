<!-- frontmatter client=Desktop te_description="Configure ODBC connections in Team Edition. Use native ODBC database drivers to connect to any database via driver manager setup." description="An ODBC driver allows you to create a connection to almost any database with that driver in DBeaver. Learn how to create an ODBC connection." keywords="dbeaver odbc, dbeaver odbc connection, dbeaver odbc driver" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Install the ODBC driver manager](#install-the-odbc-driver-manager)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS](#macos)
- [Install ODBC drivers](#install-odbc-drivers)
- [Configure ODBC DSN](#configure-odbc-dsn)
- [Create ODBC connections](#create-odbc-connections)
  - [Use a configured DSN](#use-a-configured-dsn)
  - [Use manual configuration](#use-manual-configuration)
- [Make existing connections use the ODBC driver](#make-existing-connections-use-the-odbc-driver)
- [Troubleshooting](#troubleshooting)
  - [Driver not found or Cannot load driver](#driver-not-found-or-cannot-load-driver)
  - [Data source name not found](#data-source-name-not-found)
  - [Connection fails for another reason](#connection-fails-for-another-reason)
<!-- END doctoc -->

ODBC lets you connect to almost any database in DBeaver using ODBC drivers. Use it when DBeaver
doesn't have a dedicated driver for your database, or when you prefer an ODBC-based workflow.

DBeaver's native drivers use JDBC and generally perform better and support more database-specific features.
Use ODBC only when no JDBC driver exists for your database.

> **Tip**: ODBC is a generic interface. Some database-specific features may not be available through it. If you need
> full database functionality, use a dedicated driver for your specific database instead.

The following databases have been tested with ODBC in DBeaver:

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

Other ODBC drivers may also work but haven't been officially tested.

> **Important**: DBeaver does not and will not support 32-bit ODBC drivers due to the technical limitations of the
> 64-bit Java Virtual Machine (JVM).

## Install the ODBC driver manager

DBeaver connects to ODBC drivers through an ODBC driver manager - a component installed at the OS level.

### Windows

The driver manager is pre-installed on Windows. Open it with <kbd>WIN+R</kbd> and type `odbcad32`.

### Linux

Install unixODBC for your distribution, for example:

- [Ubuntu/Debian](https://www.unixodbc.org/)
- [Fedora](https://packages.fedoraproject.org/pkgs/unixODBC/unixODBC/)

### macOS

Install unixODBC through Homebrew:

```bash
brew install unixodbc
```

Alternatively, download unixODBC from the [official site](https://www.unixodbc.org/) and build it from source.

> **Important**: 
> 
> DBeaver needs to know where unixODBC's library files are. Add this line to
> [dbeaver.ini](Configuration-files-in-DBeaver#how-to-locate-the-dbeaver-ini), then restart DBeaver:
> 
> ```
> -Djna.library.path=/opt/homebrew/lib
> ```
>
> Use `/usr/local/lib` instead on an Intel Mac.

## Install ODBC drivers

- **Windows**: Install the driver using Windows Installer (`.msi`) - same as any other software.
- **Linux/macOS**: Install from a package manager or build manually. Then register the driver with the driver manager by
  adding it through the driver manager UI, or by editing `odbcinst.ini` directly.

> Additionally, you can configure a data source (DSN) after installing the driver. See the
> [unixODBC documentation](https://www.unixodbc.org/) for details.

## Configure ODBC DSN

1. Open the driver manager.
2. Go to the **User DSN** or **System DSN** tab:

    - **User DSN** - accessible only to the current user.
    - **System DSN** - accessible to all users on this machine.

3. Click **Add** and choose the appropriate driver.
4. Configure the data source settings and click **OK**.

## Create ODBC connections

Open the **New Database Connection** dialog and select **ODBC**. You can connect in two ways:

| Connection type | When to use                                           |
|-----------------|-------------------------------------------------------|
| **DSN**         | A DSN is already configured in your OS driver manager |
| Manual          | Configure the connection only in DBeaver     |

> The **Properties** table is expanded for a new connection or when it contains entries. Otherwise, it is hidden under the
> collapsed **Properties** expander.

### Use a configured DSN

Use this if you already configured a DSN in your OS driver manager. A DSN is a saved configuration
that stores the driver and connection parameters. Switch to the **DSN** connection type and choose your DSN from the
drop-down.

![](images/odbc/odbc-connection-datasource-dropdown.png)

### Use manual configuration

Use this if you want the connection settings to live only in DBeaver, without creating a DSN in the OS. Switch
to **Manual** connection type, choose the driver from the drop-down, and fill in the connection parameters.

![](images/odbc/odbc-connection-manual-dropdown.png)

## Make existing connections use the ODBC driver

Use this if you already have a database connection configured in DBeaver and want it to communicate through an
ODBC driver instead. This keeps all database-specific features intact - unlike creating a new ODBC connection from
scratch.

> **Note**: Database-specific authentication methods and settings aren't available in this mode.

To switch, open an existing connection and choose **ODBC** from the driver type drop-down.

![](images/odbc/odbc-connection-substitution.png)

## Troubleshooting

### Driver not found or Cannot load driver

- Make sure you installed a 64-bit driver. 32-bit drivers won't work.
- On Linux/macOS, check that the driver is registered in the driver manager.
- On macOS, make sure `dbeaver.ini` has `-Djna.library.path` pointing to your driver manager's `lib` directory. See
  [Install the ODBC driver manager](#macos) above.

### Data source name not found

- Verify the DSN exists in the driver manager under **User DSN** or **System DSN**.
- On Linux/macOS, make sure you registered the driver with the same driver manager that DBeaver is using.

### Connection fails for another reason

Check DBeaver's own log files for the underlying error. See [Log files](Log-files) for where to find them.