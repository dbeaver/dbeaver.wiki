<!-- frontmatter client=Desktop te_description="Connect to Google Cloud PostgreSQL with JDBC drivers, SSL security, and optimized configuration for PostgreSQL on Cloud SQL." description="Connect to Google Cloud Postgres with DBeaver. Complete guide for Cloud SQL PostgreSQL connection setup, authentication, and configuration." -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Feature Highlights](#feature-highlights)
- [Setting Up](#setting-up)
- [PostgreSQL connection settings](#postgresql-connection-settings)
  - [Connection details](#connection-details)
  - [Driver properties](#driver-properties)
- [ODBC and JDBC driver configuration](#odbc-and-jdbc-driver-configuration)
- [Secure connection configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Google Cloud PostgreSQL with DBeaver](#powering-google-cloud-postgresql-with-dbeaver)
- [Google Cloud PostgreSQL database objects](#google-cloud-postgresql-database-objects)
- [Google Cloud PostgreSQL additional features in DBeaver](#google-cloud-postgresql-additional-features-in-dbeaver)
<!-- END doctoc -->

Google Cloud SQL for PostgreSQL is a managed database service provided
by [Google Cloud](https://cloud.google.com/sql/postgresql?hl=en), offering the robust capabilities of Google Cloud PostgreSQL with
the added benefits of cloud hosting. This guide is designed to assist in the setup and management of Google Cloud SQL for
PostgreSQL databases using DBeaver.

Before you can start managing your database, it's essential to establish a connection in DBeaver. This involves
selecting the `CloudSQL - PostgreSQL` option to connect to the Google Cloud SQL service. If you have not yet created a
connection in DBeaver, please refer to our [Creating a Connection](Create-Connection) article for guidance.

![](images/database/gcp_postgresql/gcp-postgresql-drivers.png)

<!-- PRO versions: [UE] start -->
<!--

> **Tip**: You can connect to your databases using the [Cloud Explorer](Cloud-Explorer).

-->
<!-- PRO versions: [UE] end -->

## Feature Highlights

DBeaver extends beyond standard SQL tasks, offering a suite of PostgreSQL-specific features. These capabilities enhance the
functionality and management of Google Cloud PostgreSQL databases, catering to specific needs and advanced use cases.

- **Data Types**: DBeaver supports complex data types unique to this system. This includes
  Arrays and various structures, enabling intricate data organization and manipulation.

- **Extensions and Security**: DBeaver includes robust support for Extensions, broadening the database's
  functionality. It also provides comprehensive security features, encompassing Permissions, Policies, and
  Roles management, ensuring thorough control over database access and operations.

- **Data Organization**: For effective data handling, DBeaver supports Partitions. This feature assists in
  efficient data segmentation and organization, enhancing database performance and management.

- **External Data Integration**: The platform also facilitates the integration of Foreign Tables. This
  feature enables seamless access and manipulation of external data sources, providing a more flexible and expansive
  data management environment.

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, SSL, and the setup of ODBC/JDBC drivers for Google Cloud PostgreSQL.

> **Note**: The connection process in DBeaver utilizes the standard PostgreSQL driver, tailored to interact with the Google Cloud
> SQL for PostgreSQL service, highlighting its cloud-based characteristics.

## PostgreSQL connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Google Cloud PostgreSQL database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your Google Cloud PostgreSQL database.

1. The first page of the connection settings requires you to fill in specific fields to establish the initial connection.

    ![](images/database/gcp_postgresql/gcp-postgresql-connection-main.png)
    
    | Field                     | Description                                                                                                                                                                                                                                                                                                                                                                           |
    |---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                                                                                                                                                                                                                                                                                                             |
    | **Driver Type**           | [Select the appropriate driver](#odbc-and-jdbc-driver-configuration) for your Google Cloud PostgreSQL database.                                                                                                                                                                                                                                                                       |
    | **URL**                   | If you are connecting via URL, enter the URL of your Google Cloud PostgreSQL database here. This field is hidden if you are connecting via the host.                                                                                                                                                                                                                                  |
    | **Host/Instance**         | For a direct connection to a Google Cloud SQL instance, use the format `project:region:instance`. Here, `project` refers to your Google Cloud project ID, `region` denotes the geographical location of your instance, and `instance` is the unique ID of your Google Cloud SQL instance.                                                                                             |
    | **Database**              | Enter the name of the Google Cloud PostgreSQL database you want to connect to.                                                                                                                                                                                                                                                                                                        |
    | **Show all databases**    | Displays all databases in the [Connections](Database-Navigator). <br>  **Note**: This option works only when the **Host** connection type is selected. It does not work when connecting via **URL**.                                                                                                                                                                        |
     | **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>      - [Google Cloud IAM](GCP-Credentials)<br>    - [DBeaver Profile Authentication](Authentication-DBeaver-profile) <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
     | **Local Client**          | Specify the local client, see our article about [local client configuration](Local-Client-Configuration).                                                                                                                                                                                                                                                                          |
     | **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                            |
     | **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                    |
     | **Driver Settings**       | If there are any [specific driver settings](#driver-properties), configure them here.                                                                                                                                                                                                                                                                                                 |

2. The second page of the connection settings offers additional options that allow you to customize your further
   connection to the Google Cloud PostgreSQL database.

    ![](images/database/gcp_postgresql/gcp-postgresql-connection-settings.png)

    | Field                                         | Description                                                                                                                                                                                                |
    |-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Show template databases**                   | Displays template databases. This option is available when **Show all databases** is checked.                                                                                                              |
    | **Show databases unavailable for connection** | Displays databases unavailable. This option is available when **Show all databases** is checked.                                                                                                           |
    | **Show databases statistics**                 | Displays statistics for databases.                                                                                                                                                                         |
    | **Read all data types**                       | Reads all data types from the server.                                                                                                                                                                      |
    | **Read table keys with columns**              | Reads table keys with columns.                                                                                                                                                                             |
    | **Replace legacy timezone**                   | Replaces legacy timezone settings. Enable only if you need to connect with legacy timezones like **Europe/Kyiv** or **Asia/Calcutta**. Only these two timezones are affected.                              |
    | **Show `$$` quote as**                        | Displays `$$` quotes as code blocks or strings.                                                                                                                                                            |
    | **Show `$tagName$` quote as**                 | Displays `$tagName$` quotes as code blocks or strings.                                                                                                                                                     |

### Connection details

The **Connection Details** section in DBeaver allows for further customization of your Google Cloud PostgreSQL connection. This includes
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

While managing PostgreSQL databases hosted on Google Cloud with DBeaver, it's important to understand that the underlying
driver is the standard PostgreSQL JDBC and ODBC driver.

The settings for Google Cloud PostgreSQL **Driver properties** enable you to adjust the performance of the PostgreSQL JDBC and ODBC driver.
These adjustments can influence the efficiency, compatibility, and features of your Google Cloud PostgreSQL database.

For a complete walkthrough on setting up PostgreSQL JDBC and ODBC drivers properties, you can refer to the official
[PostgreSQL JDBC documentation](https://jdbc.postgresql.org/documentation/use/) and [PostgreSQL ODBC documentation](https://odbc.postgresql.org/).
These guides detail each driver's properties and how they can be used to optimize Google Cloud PostgreSQL database connections.

You can customize the PostgreSQL driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
Google Cloud PostgreSQL database connections. For a comprehensive guide on these settings, please refer to our [Driver manager](Driver-Manager) article.

## ODBC and JDBC driver configuration

DBeaver provides extensive capabilities for managing Google Cloud PostgreSQL database connections via ODBC/JDBC drivers. This
functionality enables you to connect to your Google Cloud PostgreSQL database using native ODBC drivers, offering an alternative when
specific DBeaver drivers are not available.

You can find a comprehensive, step-by-step guide on how to install the driver manager, set up drivers,
configure data sources, and establish connections in DBeaver in our [ODBC Driver Configuration](ODBC-JDBC-Driver) article.

## Secure connection configurations

DBeaver supports secure connections to your Google Cloud PostgreSQL database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes**, **AWS SSM** and **SSL** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**SSL Configuration**](SSL-Configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration)

- [**AWS SSM**](AWS-SSM-Configuration)

## Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering Google Cloud PostgreSQL with DBeaver

DBeaver provides a host of features designed for Google Cloud PostgreSQL databases. This includes the ability to view schemas,
along with numerous unique capabilities aimed at optimizing database operations.

## Google Cloud PostgreSQL database objects

DBeaver lets you view and manipulate a wide range of Google Cloud PostgreSQL database objects. DBeaver has extensive support for
various PostgreSQL metadata types, allowing you to interact with a wide variety of database objects, such as:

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

## Google Cloud PostgreSQL additional features in DBeaver

DBeaver provides additional features compatible with Google Cloud PostgreSQL, but not exclusive to it:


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