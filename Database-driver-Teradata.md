<!-- frontmatter client=Desktop description="Set up Teradata JDBC driver connections in DBeaver with ODBC support, SSH tunneling, and customizable driver properties." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Setting Up](#setting-up)
  - [Teradata connection settings](#teradata-connection-settings)
    - [Connection details](#connection-details)
  - [Teradata driver properties](#teradata-driver-properties)
  - [Secure Connection Configurations](#secure-connection-configurations)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Teradata with DBeaver](#powering-teradata-with-dbeaver)
  - [Teradata database objects](#teradata-database-objects)
  - [Teradata features in DBeaver](#teradata-features-in-dbeaver)
<!-- END doctoc -->


This guide provides instructions on how to set up and use Teradata with DBeaver. DBeaver enhances your experience with specialized support for Teradata features, including unique data types like Vargraphic and Long Vargraphic, as well as advanced security options through Roles and Profiles.

To connect to Teradata, enter **Teradata** in the search field on the initial **Connect to a database** page, then select
the **Teradata** data source. For information on creating a connection, see
[Database Connection](Create-Connection).

DBeaver interacts with the Teradata server using a specific driver, supporting all versions of Teradata.

![](images/database/teradata/teradata-drivers.png)

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, Kubernetes, and the setup of ODBC/JDBC drivers for Teradata.

### Teradata connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Teradata database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your Teradata database.

1. The **Main** tab of the connection settings requires you to fill in specific fields to establish the initial connection.

    ![](images/database/teradata/teradata-connection-main.png)

    | Field                                         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
    |-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Connect by (Host/URL)**                     | Choose whether you want to connect using a host or a URL.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
    | **Driver Type**                               | [Select the appropriate driver](#odbc-and-jdbc-driver-configuration) for your Teradata database.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
    | **URL**                                       | If you are connecting via URL, enter the URL of your Teradata database here. This field is disabled if you're connecting via the host.                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | **Host**                                      | If you are connecting via host, enter the host address of your Teradata database here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | **Database/Schema**                           | Enter the name of the Teradata database/schema you want to connect to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | **Port**                                      | Enter the port number for your Teradata database. The default Teradata port is `1025`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | **Authentication**                            | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>      - [Username/password Authentication](Authentication-Database-Native)<br>   - [Password from shell command](Password-from-Shell-Command)<br>    - [DBeaver Profile Authentication](Authentication-DBeaver-profile) ![](images/commercial.png 'Available only in PRO')<br>  - [Kerberos](Kerberos-Authentication) ![](images/commercial.png 'Available only in PRO')<br>  - [LDAP Mechanism](Authentication-LDAP-Mechanism) ![](images/commercial.png 'Available only in PRO')<br>  - Single Sign-On ![](images/commercial.png 'Available only in PRO')<br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
    | **Use TLS protocol**                          | If you enable this checkbox, the connection will use TLS (Transport Layer Security) to encrypt the data that is transmitted between DBeaver and the Teradata database.                                                                                                                                                                                                                                                                                                                                                                                                          |
    | **Connection Details**                        | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
    | **Driver Name**                               | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
    | **Driver Settings**                           | If there are any [specific driver settings](#teradata-driver-properties), configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

2. The second page of the connection settings offers additional options that allow you to customize your further
   connection to the Teradata database.

    ![](images/database/teradata/teradata-additional-options.png)

    | Field                                         | Description                                                                                                                                                    |
    |-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Show all databases**                        | Displays all server databases in the [Connections](Database-Navigator).                                                                              |
    | **Show databases and users hierarchically**   | Enable this checkbox to view databases and associated user permissions in a hierarchical structure.                                                            |
    | **Show only databases in the Connections tree** | Displays databases in the Connections tree and exclude other types of objects like schemas, tables, and users.                                                   |
    | **Use Teradata format**                       | Use the `FORMAT` clause to control how values are displayed instead of default formatting. If no `FORMAT` is defined for a column, default formatting is used. |

#### Connection details

The **Connection Details** section in DBeaver allows you to customize your experience while working with MySQL database. This includes
options for adjusting the **Connections View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### Teradata driver properties

The settings for Teradata **Driver properties** enable you to adjust the performance of the Teradata JDBC and ODBC driver.
These adjustments can influence the efficiency, compatibility, and features of your Teradata database.

For a complete walkthrough on setting up Teradata JDBC and ODBC drivers properties, you can refer to the official
[Teradata JDBC documentation](https://downloads.teradata.com/download/connectivity/jdbc-driver) and [Teradata ODBC documentation](https://docs.teradata.com/r/Enterprise_IntelliFlex_Lake_VMware/ODBC-Driver-for-Teradata-User-Guide-17.20).
These guides detail each driver's properties and how they can be used to optimize Teradata database connections. 

You can customize the Teradata driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
Teradata database connections. For a comprehensive guide on these settings, please refer to our [Driver manager](Driver-Manager) article.

<!-- PRO versions: [LE, EE, UE] start -->
<!--

### ODBC and JDBC Driver Configuration

DBeaver provides extensive capabilities for managing Teradata database connections via ODBC/JDBC drivers. This
functionality enables you to connect to your Teradata database using native ODBC drivers, offering an alternative when
specific DBeaver drivers are not available.

This process is similar across most databases that support ODBC/JDBC drivers. For a comprehensive, step-by-step guide on
how to install the driver manager, set up drivers, configure data sources, and establish connections in DBeaver, you can
refer to our [ODBC Driver Configuration](ODBC-JDBC-Driver) article.

-->
<!-- PRO versions: [LE, EE, UE] end -->

### Secure Connection Configurations

DBeaver supports secure connections to your Teradata database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes** and **AWS SSM** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration) ![](images/commercial.png 'Available only in PRO')

- [**AWS SSM**](AWS-SSM-Configuration) ![](images/commercial.png 'Available only in PRO')

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering Teradata with DBeaver

DBeaver provides a host of features designed for Teradata databases. This includes the ability to view and manage
databases, along with numerous unique capabilities aimed at optimizing database operations.

### Teradata database objects

DBeaver lets you view and manipulate a wide range of Teradata database objects. DBeaver has extensive support for
various Teradata metadata types, allowing you to interact with a wide variety of database objects, such as:

- Databases
    - Tables
        - Columns
        - Keys
        - Foreign keys
        - Indexes
        - References
        - Triggers
    - Views
    - Indexes
    - Procedures
    - Macros
    - Data Types
- Administration
    - Zones
    - Maps
    - Users
    - Roles
    - Profiles

### Teradata features in DBeaver

DBeaver is not limited to typical SQL tasks. It also includes numerous unique features specifically for Teradata.
Beyond regular SQL operations, DBeaver provides a range of Teradata-specific capabilities, such as:

| Category            | Feature                                 |
|---------------------|-----------------------------------------|
| Data Types          | Teradata Vargraphic and Long Vargraphic |
| Security            | Teradata Roles and Profiles             |
| Database Management | Teradata Procedures                     |
| 	                   | Teradata Macros                         |

Additional features compatible with Teradata, but not exclusive to it:

| Category            | Feature                                        |
|---------------------|------------------------------------------------|
| Data Transfer       | [Data Import](Data-import)    |
|                     | [Data Export](Data-export)    |
| Schema Management   | [Schema Compare](Schema-compare)            |
| Data Visualization  | [ERD Guide](ER-Diagrams)                    |