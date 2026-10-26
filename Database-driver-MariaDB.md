<!-- frontmatter client=Desktop description="Configure MariaDB JDBC driver and MariaDB connection settings in DBeaver. Set up secure connections, ODBC drivers, and database features." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Setting Up](#setting-up)
  - [MariaDB connection settings](#mariadb-connection-settings)
    - [Connection details](#connection-details)
  - [MariaDB driver properties](#mariadb-driver-properties)
  - [Secure Connection Configurations](#secure-connection-configurations)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering MariaDB with DBeaver](#powering-mariadb-with-dbeaver)
  - [MariaDB database objects](#mariadb-database-objects)
  - [MariaDB features in DBeaver](#mariadb-features-in-dbeaver)
<!-- END doctoc -->


This guide provides instructions on how to set up and use MariaDB with DBeaver. DBeaver provides specialized features like support for unique data types including MariaDB Enumerations and Sets, as well as a variety of storage engines such as InnoDB and MyISAM.

To connect to MariaDB, enter **MariaDB** in the search field on the initial **Connect to a database** page, then select
the **MariaDB** data source. For information on creating a connection, see
[Database Connection](Create-Connection).

DBeaver interacts with the MariaDB server using a specific driver, it supports all versions of MariaDB.

![](images/database/mariadb/mariadb-drivers.png)

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, SSL, and the setup of ODBC/JDBC drivers for MariaDB.

### MariaDB connection settings

In this subsection, we will outline the settings for establishing a direct connection to a MariaDB database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your MariaDB database.

The page of the connection settings requires you to fill in specific fields to establish the initial connection.

![](images/database/mariadb/mariadb-connection-main.png)

| Field                     | Description                                                                                                                                 |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                                                                   |
| **Driver Type**           | [Select the appropriate driver](#odbc-and-jdbc-driver-configuration) for your MariaDB database.                                             |
| **URL**                   | If you are connecting via URL, enter the URL of your MariaDB database here. This field is disabled if you're connecting via the host.       |
| **Host**                  | If you are connecting via host, enter the host address of your MariaDB database here.                                                       |
| **Database**              | Enter the name of the MariaDB database you want to connect to.                                                                              |
| **Show all databases**    | Displays all databases in the [Connections](Database-Navigator). If not enabled, only the database from the connection is shown.  |
| **Port**                  | Enter the port number for your MariaDB database. The default MariaDB port is `3306`.                                                        |
| **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>      - [Username/password Authentication](Authentication-Database-Native)<br>   - [Password from shell command](Password-from-Shell-Command)<br>    - [AWS RDS IAM Authentication](AWS-Credentials) ![](images/commercial.png 'Available only in PRO')<br> - [Azure AD Authentication for MySQL](Authentication-Microsoft-Entra-ID) ![](images/commercial.png 'Available only in PRO')<br>  - [DBeaver Profile Authentication](Authentication-DBeaver-profile) ![](images/commercial.png 'Available only in PRO')<br>  - [Kerberos Authentication](Kerberos-Authentication) ![](images/commercial.png 'Available only in PRO')<br>  - [Two-factor Authentication](Authentication-MySQL-Two-factor) ![](images/commercial.png 'Available only in PRO')<br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
| **Local Client**          | Specify the local client.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Server Time Zone**      | This setting is responsible for determining the time zone used by the MariaDB server.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Driver Settings**       | If there are any [specific driver settings](#mariadb-driver-properties), configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

#### Connection details

The **Connection Details** section in DBeaver allows you to customize your experience while working with MariaDB database. This includes
options for adjusting the **Connections View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### MariaDB driver properties

The settings for MariaDB **Driver properties** enable you to adjust the performance of the MariaDB JDBC and ODBC driver.
These adjustments can influence the efficiency, compatibility, and features of your MariaDB database.

For a complete walkthrough on setting up MariaDB JDBC and ODBC drivers properties, you can refer to the official
[MariaDB JDBC documentation](https://dev.MariaDB.com/doc/connector-j/8.1/en/) and [MariaDB ODBC documentation](https://dev.MariaDB.com/doc/connector-odbc/en/).
These guides detail each driver's properties and how they can be used to optimize MariaDB database connections. 

You can customize the MariaDB driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
MariaDB database connections. For a comprehensive guide on these settings, please refer to our [Driver manager](Driver-Manager) article.

<!-- PRO versions: [LE, EE, UE] start -->
<!--

### ODBC and JDBC Driver Configuration

DBeaver provides extensive capabilities for managing MariaDB database connections via ODBC/JDBC drivers. This
functionality enables you to connect to your MariaDB database using native ODBC drivers, offering an alternative when
specific DBeaver drivers are not available.

This process is similar across most databases that support ODBC/JDBC drivers. For a comprehensive, step-by-step guide on
how to install the driver manager, set up drivers, configure data sources, and establish connections in DBeaver, you can
refer to our [ODBC Driver Configuration](ODBC-JDBC-Driver) article.

-->
<!-- PRO versions: [LE, EE, UE] end -->

### Secure Connection Configurations

DBeaver supports secure connections to your MariaDB database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes**, **AWS SSM** and **SSL** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**SSL Configuration**](SSL-Configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration) ![](images/commercial.png 'Available only in PRO')

- [**AWS SSM**](AWS-SSM-Configuration) ![](images/commercial.png 'Available only in PRO')

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering MariaDB with DBeaver

DBeaver provides a host of features designed for MariaDB databases. This includes the ability to view and manage
databases, along with numerous unique capabilities aimed at optimizing database operations.

### MariaDB database objects

DBeaver lets you view and manipulate a wide range of MariaDB database objects. DBeaver has extensive support for
various MariaDB metadata types, allowing you to interact with a wide variety of database objects, such as:

- Databases
    - Tables
        - Columns
        - Constraints
        - Foreign Keys
        - References
        - Triggers
        - Indexes
        - Partitions
    - Views
    - Procedures
    - Packages
    - Events
- Users
- Administer
    - Session Manager

### MariaDB features in DBeaver

DBeaver is not limited to typical SQL tasks. It also includes numerous unique features specifically for MariaDB.
Beyond regular SQL operations, DBeaver provides a range of MariaDB-specific capabilities, such as:

| Category            | Feature                                                                             |
|---------------------|-------------------------------------------------------------------------------------|
| Data Types          | MariaDB Enumerations and Sets                                                       |
| Security            | MariaDB User Management                                                             |
| Storage Engines     | InnoDB, MyISAM, MRG_MyISAM, Archive,<br> Blackhole, CSV, Memory, Performance_schema |
| Database Management | MariaDB Events                                                                      |
|                     | MariaDB Stored Procedures                                                           |

Additional features compatible with MariaDB, but not exclusive to it:

| Category            | Feature                                         |
|---------------------|-------------------------------------------------|
| Data Transfer       | [Data Import](Data-import)     |
|                     | [Data Export](Data-export)     |
| Session Management  | [Session Manager](Session-Manager-Guide)     |
| Backup and Restore  | [How to Backup/Restore data](Backup-Restore) |
| Script execution    | [Execute script with local client](Execute-Script-with-Local-Client#run-a-script-through-the-native-client) |
| Schema Management   | [Schema Compare ](Schema-compare)            |
| Data Visualization  | [GIS Guide](Working-with-Spatial-GIS-data)   |
|                     | [ERD Guide](ER-Diagrams)                     |