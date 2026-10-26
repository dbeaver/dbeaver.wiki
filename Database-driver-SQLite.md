<!-- frontmatter client=Desktop te_description="Connect to SQLite with ODBC driver support in DBeaver Team Edition. Configure native ODBC/JDBC drivers and manage your database connections." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Setting Up](#setting-up)
  - [SQLite connection configuration](#sqlite-connection-configuration)
    - [General SQLite connection settings](#general-sqlite-connection-settings)
    - [SQLite Crypt connection settings](#sqlite-crypt-connection-settings)
      - [Extensions in Community Edition](#extensions-in-community-edition)
    - [Remote database connection](#remote-database-connection)
      - [Synchronization](#synchronization)
  - [Connection details](#connection-details)
  - [SQLite driver properties](#sqlite-driver-properties)
  - [Secure Connection Configurations](#secure-connection-configurations)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering SQLite with DBeaver](#powering-sqlite-with-dbeaver)
  - [SQLite database objects](#sqlite-database-objects)
<!-- END doctoc -->


This guide provides instructions on how to set up and use SQLite with DBeaver.

To connect to SQLite, enter **SQLite** in the search field on the initial **Connect to a database** page, then select the
**SQLite** data source. For information on creating a connection, see
[Database Connection](Create-Connection).

DBeaver interacts with the SQLite server using a specific driver, supporting all versions of SQLite. DBeaver also supports
SQLite extensions such as SQLite Crypt (Cipher).
You can also create a sample database in DBeaver. See our [Creating a Sample Database article](Sample-Database) for
more information.
![](images/database/sqlite/sqlite-drivers.png)

<!-- PRO versions: [LE, EE, UE, TE] start -->
<!--

> **Tip**: DBeaver can create a connection directly from [AI Chat](AI-chat#import-files).  
> 
> Upload **SQLite** file in AI Chat and click **Open as table**.

-->
<!-- PRO versions: [LE, EE, UE, TE] end -->

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, Kubernetes, and the setup of ODBC/JDBC drivers for SQLite.

### SQLite connection configuration

#### General SQLite connection settings

In this subsection, we will outline the settings for establishing a direct connection to a SQLite database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your SQLite database.

The page of the connection settings requires you to fill in specific fields to establish the initial connection.

![](images/database/sqlite/sqlite-connection-main.png)

| Field                     | Description                                                                                                                          |
|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                                                            |
| **Driver Type**           | [Select the appropriate driver](#odbc-and-jdbc-driver-configuration) for your SQLite database.                                       |
| **URL**                   | If you are connecting via URL, enter the URL of your SQLite database here. This field is disabled if you're connecting via the host. |
| **Path**                  | Enter the path to the database file.                                                                                                 |
| **Database is remote**    | If the SQLite database resides on a remote server, check this box. [Reed more](#remote-database-connection).                         |
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                           |
| **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                   |
| **Driver Settings**       | If there are any [specific driver settings](#sqlite-driver-properties), configure them here.                                         |

#### SQLite Crypt connection settings

This subsection outlines the settings to establish a connection to encrypted SQLite databases.

![](images/database/sqlite/sqlite-crypt-connection-main.png)

| Field                 | Description                                                                                                                                                                                                                                                                                                                                |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Path**              | Enter the path to the database file.                                                                                                                                                                                                                                                                                                       |
| **Cipher**            | Choose the encryption algorithm for your database. Available options include `AES 128`,  `AES 256`, `ChaCha20`, `SQLCipher`, `SQLCipher v1`, `SQLCipher v2`, `SQLCipher v3`, `SQLCipher v4`, `RC4`, and `Custom` option. For more details, refer to the [SQLite Ciphers documentations](https://utelle.github.io/SQLite3MultipleCiphers/). |
| **Password**          | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                         |
| **Cipher parameters** | These parameters are read-only and change according to the chosen Cipher. You can customize them only if you select **Custom** in the Cipher field.                                                                                                                                                                                        |

<!-- PRO versions: [LE, EE, UE] start -->
<!--


#### SQLite extensions

DBeaver supports the addition of SQLite extensions to enhance database functionality. Extensions can introduce new
custom functions, collating sequences, or virtual tables, which are useful for advanced data manipulation or utilizing
encryption algorithms not natively supported.

![](images/database/sqlite/sqlite-extensions.png)

To import an SQLite extension, do the following:

1. Locate the **Extensions** tab in your SQLite connection settings.

2. Click on the **Add** button.

3. Enter the path to the extension file you wish to import.

> **Note**: Make sure the extension you are importing matches your operating system and CPU architecture to ensure
> compatibility.


-->
<!-- PRO versions: [LE, EE, UE] end -->
##### Extensions in Community Edition

To enable and load SQLite extensions in the Community Edition, follow these steps:

1. Set the `enable_load_extension` property to `true` in Driver properties tab.
2. Execute `SELECT load_extension('extension-name.so')` either as a bootstrap query in
   the [Connection Initialization Settings](Configure-Connection-Initialization-Settings) or in
   the [SQL editor](SQL-Editor).

> **Note**: You need to have a 64-bit version of the extension library. 
#### Remote database connection

When connecting to a remote SQLite database in DBeaver:

1. Specify a local path in the connection settings. This path should mirror the path on the remote server.

2. Set up an [SSH](SSH-Configuration) tunnel.

##### Synchronization

To maintain consistency between your local SQLite database and the remote server, follow these steps:

1. Make local changes to your database.

2. Save changes.

3. Click the **Synchronize** button ![](images/icons/synchronize-button.png) in the main [toolbar](Application-Window-Overview#toolbar).

4. A dialog will prompt you with two options:

   ![](images/database/sqlite/SQLite-synchronization-window.png)

  - **Save local changes to server**: This will push your local changes to the server.
  - **Load remote changes from server**: This will pull the server's data to your local environment. After selecting
    this, refresh the result set to view updated data.

### Connection details

The **Connection Details** section in DBeaver allows you to customize your experience while working with SQLite database. This includes
options for adjusting the **Connections View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### SQLite driver properties

The settings for SQLite **Driver properties** enable you to adjust the performance of the SQLite JDBC and ODBC driver.
These adjustments can influence the efficiency, compatibility, and features of your SQLite database.

For a complete walkthrough on setting up SQLite JDBC and ODBC drivers properties, you can refer to the official
[SQLite JDBC documentation](https://github.com/xerial/sqlite-jdbc) and [SQLite ODBC documentation](http://www.ch-werner.de/sqliteodbc/html/index.html).
These guides detail each driver's properties and how they can be used to optimize SQLite database connections. 

You can customize the SQLite driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
SQLite database connections. For a comprehensive guide on these settings, please refer to our [Driver manager](Driver-Manager) article.

<!-- PRO versions: [LE, EE, UE] start -->
<!--


### ODBC and JDBC Driver Configuration

DBeaver provides extensive capabilities for managing SQLite database connections via ODBC/JDBC drivers. This
functionality enables you to connect to your SQLite database using native ODBC drivers, offering an alternative when
specific DBeaver drivers are not available.

This process is similar across most databases that support ODBC/JDBC drivers. For a comprehensive, step-by-step guide on
how to install the driver manager, set up drivers, configure data sources, and establish connections in DBeaver, you can
refer to our [ODBC Driver Configuration](ODBC-JDBC-Driver) article.


-->
<!-- PRO versions: [LE, EE, UE] end -->

### Secure Connection Configurations

DBeaver supports secure connections to your SQLite database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes** and **AWS SSM** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration) ![](images/commercial.png 'Available only in PRO')

- [**Proxy Configuration**](Proxy-configuration) ![](images/commercial.png 'Available only in PRO')

- [**Kubernetes Configuration**](Kubernetes-configuration) ![](images/commercial.png 'Available only in PRO')

- [**AWS SSM**](AWS-SSM-Configuration) ![](images/commercial.png 'Available only in PRO')

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering SQLite with DBeaver

DBeaver provides a host of features designed for SQLite databases. This includes the ability to view and manage
tables, along with numerous unique capabilities aimed at optimizing database operations.

### SQLite database objects

DBeaver lets you view and manipulate a few SQLite database objects. DBeaver has extensive support for
various SQLite metadata types, allowing you to interact with:

- Tables
- Views