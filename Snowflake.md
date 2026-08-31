<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Snowflake specialty](#snowflake-specialty)
- [Setting Up](#setting-up)
  - [Snowflake connection settings](#snowflake-connection-settings)
  - [Connection details](#connection-details)
  - [Secure Connection Configurations](#secure-connection-configurations)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Snowflake](#powering-snowflake)
  - [Snowflake database objects](#snowflake-database-objects)
  - [Snowflake features](#snowflake-features)
<!-- END doctoc -->

> **Important**: If your Snowflake connection stopped working after updating to version `25.0`, check the driver version.  
> If it’s `3.13.30` or older, please [update it](FAQ#how-to-update-driver-version) to the latest stable release manually.

This guide provides instructions on how to set up and use Snowflake with DBeaver.

Before you can start managing your database, it's essential to establish a connection in DBeaver. This involves
selecting the `Snowflake` option to connect to the Snowflake database. If you have not yet created a
connection in DBeaver, please refer to our [Creating a Connection](Create-Connection) article for guidance.

![](images/database/snowflake/snowflake-drivers.png)

## Snowflake specialty

Snowflake is a cloud-native data platform designed for fast, scalable analytics on large datasets. Its architecture
separates storage and compute, so you can scale each independently. Snowflake handles structured and semi-structured
data, supports concurrent workloads, and automatically manages performance, availability, and maintenance. Snowflake
stores data in a compressed columnar format and runs queries using MPP (massively parallel processing) for high
performance. For details, see the [Snowflake documentation](https://docs.snowflake.com/).

> **Warning**: This database may charge for metadata queries, such as listing tables or reading schema
> information. These queries can trigger compute usage or per-request billing. You can turn off metadata queries to
> avoid extra costs. For details, see [Disable metadata queries](Data-Editor#disable-metadata-queries).

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, AWS SSM and Kubernetes.

### Snowflake connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Snowflake database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your Snowflake database.

The page of the connection settings requires you to fill in specific fields to establish the initial connection.

![](images/database/snowflake/snowflake-connection-main.png)

| Field         | Description                                                                  |
|---------------|------------------------------------------------------------------------------|
| **Host**      | Enter the Snowflake account URL (e.g., `abcde12345.snowflakecomputing.com`). |
| **Port**      | Use port `443` for HTTPS connections.                                        |
| **Database**  | Enter the name of the database you want to connect to.                       |
| **Warehouse** | Enter the name of the virtual warehouse to use for query execution.          |
| **Schema**    | Enter the name of the schema that contains your tables and views.            |
| **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>       - [Username/password Authentication](Authentication-Snowflake#database-usernamepassword-authentication)<br>   - [Password from shell command](Password-from-Shell-Command)<br>    - [DBeaver Profile Authentication](Authentication-DBeaver-profile) ![](images/commercial.png 'Available only in PRO') <br>  - [Private key](Authentication-Snowflake#private-key-authentication) ![](images/commercial.png 'Available only in PRO') <br>  - [SSO (Browser)](Authentication-Snowflake#sso-authentication) ![](images/commercial.png 'Available only in PRO') <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).|  
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary. |
| **Driver Name**           | This field will be autofilled based on your selected driver type. |                    

> **Tip**: Click the **Test Connection** button to load the list of available warehouses/schemas from the server.

### Connection details

The **Connection Details** section in DBeaver allows you to customize your experience while working with Snowflake database. This includes
options for adjusting the **Connections View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### Secure Connection Configurations

DBeaver supports secure connections to your Snowflake database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes**, and **AWS SSM** connections, can be found in various referenced articles. For a
comprehensive understanding, please refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration) ![](images/commercial.png 'Available only in PRO')

- [**AWS SSM**](AWS-SSM-Configuration) ![](images/commercial.png 'Available only in PRO')

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering Snowflake

DBeaver provides a host of features designed for Snowflake databases. This includes the ability to view and manage
databases, along with numerous unique capabilities aimed at optimizing database operations.

### Snowflake database objects

DBeaver lets you view and manipulate a wide range of Snowflake database objects. DBeaver has extensive support for
various Snowflake metadata types, allowing you to interact with a wide variety of database objects, such as:

- Databases
  - Schemas
    - Tables
      - Columns
      - Primary Keys
      - Unique Keys
      - Foreign Keys
      - References
    - Views
    - Materialized Views ![](images/commercial.png 'Available only in PRO')
    - Procedures
    - Sequences ![](images/commercial.png 'Available only in PRO')
    - Stages ![](images/commercial.png 'Available only in PRO')
    - Pipes ![](images/commercial.png 'Available only in PRO')
    - Streams ![](images/commercial.png 'Available only in PRO')
    - Tasks ![](images/commercial.png 'Available only in PRO')
  - Data types

### Snowflake features

DBeaver is not limited to typical SQL tasks. It also includes numerous unique features specifically for Snowflake.
Beyond regular SQL operations, DBeaver provides a range of Snowflake-specific capabilities, such as:

| Category         | Feature                                              |
|------------------|------------------------------------------------------|
| Task management  | Automate workflows with **Tasks** and **Streams**.   |
| Access control   | Role-based Access Control (RBAC).                    |
| Authentication   | Support for **SSO** and **key pair authentication**. |

Additional features compatible with Snowflake, but not exclusive to it:

| Category           | Feature                                                             |
|--------------------|---------------------------------------------------------------------|
| Data Transfer      | [Data Import](Data-import).                                      |
|                    | [Data Export](Data-export).                                      |
| Data Visualization | [ERD Guide](ER-Diagrams).                                        |
| Query insights     | [Disable metadata queries](Data-Editor#disable-metadata-queries) |

![](images/database/snowflake/metadata-types.png)