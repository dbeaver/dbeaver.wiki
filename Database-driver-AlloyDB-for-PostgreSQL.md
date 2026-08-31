<!-- frontmatter client=Desktop description="Connect DBeaver to Google AlloyDB for PostgreSQL: configure the PostgreSQL driver, set up authentication, and establish connections." -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [AlloyDB specialty](#alloydb-specialty)
- [Setting Up](#setting-up)
- [AlloyDB connection settings](#alloydb-connection-settings)
  - [Connection details](#connection-details)
  - [Driver properties](#driver-properties)
- [ODBC and JDBC driver configuration](#odbc-and-jdbc-driver-configuration)
- [Secure connection configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering AlloyDB with DBeaver](#powering-alloydb-with-dbeaver)
- [AlloyDB database objects](#alloydb-database-objects)
- [AlloyDB additional features in DBeaver](#alloydb-additional-features-in-dbeaver)
<!-- END doctoc -->

AlloyDB for PostgreSQL is a fully managed database service, tailored for demanding enterprise workloads. It blends the
reliability and familiarity of PostgreSQL with Google's advanced technology. This service delivers enhanced performance,
scalability, and high availability, making it an ideal choice for critical business applications.

For more detailed information, visit [Google AlloyDB](https://cloud.google.com/alloydb?hl=en) webpage.

Before you can start managing your database, it's essential to establish a connection in DBeaver. This involves
selecting the `AlloyDB` option to connect to the AlloyDB database. If you have not yet created a
connection in DBeaver, please refer to our [Creating a Connection](Create-Connection) article for guidance.

![](images/database/alloydb/alloydb-drivers.png)

## AlloyDB specialty

AlloyDB for PostgreSQL is a fully managed database service, tailored for demanding enterprise workloads. It blends
the reliability and familiarity of PostgreSQL with Google's advanced technology and supports rich metadata structures,
including tables, views, indexes, sequences, and various data types. Its setup in DBeaver mostly replicates the PostgreSQL
driver configuration. AlloyDB includes support for SQL triggers, stored procedures, and user-defined functions, enhancing 
its utility for complex data operations. For a more comprehensive understanding of AlloyDB, please refer to the [official documentation](https://cloud.google.com/alloydb/docs).

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, SSL, and the setup of ODBC/JDBC drivers for AlloyDB.

> **Note**: The connection process in DBeaver utilizes the standard PostgreSQL driver, tailored to interact with the 
> AlloyDB service, highlighting its cloud-based characteristics.

## AlloyDB connection settings

In this subsection, we will outline the settings for establishing a direct connection to an AlloyDB database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your AlloyDB database.

1. The **Main** tab of the connection settings requires you to fill in specific fields to establish the initial connection.

    ![](images/database/alloydb/alloydb-connection-main.png)

    | Field                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
    |---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
    | **Driver Type**           | [Select the appropriate driver](#odbc-and-jdbc-driver-configuration) for your AlloyDB database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
    | **URL**                   | If you are connecting via URL, enter the URL of your AlloyDB database here. This field is hidden if you are connecting via the host.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
    | **Host**                  | If you are connecting via host, enter the host address of your AlloyDB database here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
    | **Database**              | Enter the name of the AlloyDB database you want to connect to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
    | **Show all databases**    | Displays all databases in the [Connections](Database-Navigator). <br>  **Note**: This option works only when the **Host** connection type is selected. It does not work when connecting via **URL**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
     | **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br> - [Username/password Authentication](Authentication-Database-Native)<br>   - [Password from shell command](Password-from-Shell-Command)<br>   - [DBeaver Profile Authentication](Authentication-DBeaver-profile) ![](images/commercial.png 'Available only in PRO')<br>  - [PostgreSQL Kerberos Authentication](Kerberos-Authentication) ![](images/commercial.png 'Available only in PRO')<br>- [PostgreSQL PgPass Authentication](Authentication-PostgreSQL-Pgpass)<br> - [PostgreSQL SSPI Authentication (Windows SSO)](Authentication-PostgreSQL-SSPI) ![](images/commercial.png 'Available only in PRO')<br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
     | **Local Client**          | Specify the local client, see our article about [local client configuration](Local-Client-Configuration).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
     | **Session role**          | This option allows you to define a specific role that your database session assumes upon connection. Setting a session role can be useful for managing permissions and access control within your AlloyDB database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
     | **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
     | **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
     | **Driver Settings**       | If there are any [specific driver settings](#driver-properties), configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

2. The **Advanced** tab of the connection settings offers additional options that allow you to customize your further
   connection to the AlloyDB database.

    ![](images/database/alloydb/alloydb-connection-settings.png)

    | Field                                         | Description                                                                                                                                                                         |
    |-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Show template databases**                   | Displays template databases. This option is available when **Show all databases** is checked.                                                                                       |
    | **Show databases unavailable for connection** | Show databases not available for connection in database list. This option is available when **Show all databases** is checked.                                                      |
    | **Show databases statistics**                 | Displays statistics for databases.                                                                                                                                                  |
    | **Read all data types**                       | Reads all data types from the server (including arrays).                                                                                                                            |
    | **Read table keys with columns**              | Enable reading table constraints during the column reading stage to ensure accurate recognition of keys. Note that this setting may decrease metadata loading performance.          |
    | **Replace legacy timezone**                   | Replaces legacy timezone settings. Enable only if you need to connect with legacy timezones like **Europe/Kyiv** or **Asia/Calcutta**. Only these two timezones are affected.       |
    | **Show `$$` quote as**                        | Displays `$$` quotes as code blocks or strings.                                                                                                                                     |
    | **Show `$tagName$` quote as**                 | Displays `$tagName$` quotes as code blocks or strings.                                                                                                                              |

### Connection details

The **Connection Details** section in DBeaver allows for further customization of your AlloyDB connection. This includes
options for adjusting the **Connections View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### Driver properties

While managing AlloyDB with DBeaver, it's important to understand that the underlying driver is the standard PostgreSQL
JDBC and ODBC driver.

The settings for AlloyDB **Driver properties** enable you to adjust the performance of the JDBC and ODBC driver.
These adjustments can influence the efficiency, compatibility, and features of your AlloyDB database.

For a complete walkthrough on setting up JDBC and ODBC drivers properties, you can refer to the official
[JDBC documentation](https://jdbc.postgresql.org/documentation/use/) and [ODBC documentation](https://odbc.postgresql.org/).
These guides detail each driver's properties and how they can be used to optimize AlloyDB database connections.

You can customize the driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
AlloyDB database connections. For a comprehensive guide on these settings, please refer to our [Driver manager](Driver-Manager) article.

## ODBC and JDBC driver configuration

DBeaver provides extensive capabilities for managing AlloyDB database connections via ODBC/JDBC drivers. This
functionality enables you to connect to your AlloyDB database using native ODBC drivers, offering an alternative when
specific DBeaver drivers are not available.

You can find a comprehensive, step-by-step guide on how to install the driver manager, set up drivers,
configure data sources, and establish connections in DBeaver in our [ODBC Driver Configuration](ODBC-JDBC-Driver) article.

## Secure connection configurations

DBeaver supports secure connections to your AlloyDB database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes**, **AWS SSM** and **SSL** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**SSL Configuration**](SSL-Configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration)

- [**AWS SSM**](AWS-SSM-Configuration)

## Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering AlloyDB with DBeaver

DBeaver provides a host of features designed for AlloyDB databases. This includes the ability to view schemas,
along with numerous unique capabilities aimed at optimizing database operations.

## AlloyDB database objects

DBeaver lets you view and manipulate a wide range of AlloyDB database objects. DBeaver has extensive support for
various AlloyDB metadata types, allowing you to interact with a wide variety of database objects, such as:

- Databases
    - Schemas
        - Data types
        - Tables
            - Columns
            - Constraints
            - Indexes
            - Foreign Keys
            - Dependencies
            - References
            - Partitions
            - Triggers
            - Rules
            - Policies
        - Foreign Tables
        - Views
        - Materialized Views
        - Functions
        - Sequences
        - Data types
        - Aggregate functions
    - Event Triggers
    - Extensions
    - Storage
        - Tablespaces
    - Roles
- Administer
    - Jobs
    - Session Manager
    - Lock Manager

## AlloyDB additional features in DBeaver

DBeaver provides additional features compatible with AlloyDB, but not exclusive to it:

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data Transfer      | [Data Import](Data-import)     |
|                    | [Data Export](Data-export)     |
| Session Management | [Session Manager](Session-Manager-Guide)     |
| Lock Management    | [Lock Manager](Lock-Manager)                 |
| Backup and Restore | [How to Backup/Restore data](Backup-Restore) |
| Script execution   | [Execute script with local client](Execute-Script-with-Local-Client#run-a-script-through-the-native-client) |
| Schema Management  | [Schema Compare](Schema-compare)             |
| Data Visualization | [GIS Guide](Working-with-Spatial-GIS-data)   |
|                    | [ERD Guide](ER-Diagrams)                     |
|                    | [Query Execution plan](Query-Execution-Plan) |