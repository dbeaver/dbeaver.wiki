<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Databricks specialty](#databricks-specialty)
- [Setting up](#setting-up)
- [Databricks connection settings](#databricks-connection-settings)
  - [Connection details](#connection-details)
  - [Databricks driver properties](#databricks-driver-properties)
  - [Secure connection configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Databricks with DBeaver](#powering-databricks-with-dbeaver)
  - [Databricks database objects](#databricks-database-objects)
- [Databricks features in DBeaver](#databricks-features-in-dbeaver)
<!-- END doctoc -->


This guide provides instructions on how to set up and use Databricks with DBeaver.

Before you can start managing your database, it's essential to establish a connection in DBeaver. This involves
selecting the `Databricks` option to connect to the Databricks database. If you have not yet created a
connection in DBeaver, please refer to our [Creating a Connection](Create-Connection) article for guidance.

![](images/database/databricks/databricks-drivers.png)

## Databricks specialty

Databricks, based on Apache Spark, is a distributed computing system primarily used for machine learning and
big data analytics. Its architecture is specially optimized for handling large-scale data processing and advanced 
analytics tasks. Databricks integrates with MLlib in Apache Spark, offering scalable algorithms and utilities
for machine learning tasks. It also facilitates collaborative work through its notebooks, allowing teams to share
code, visualizations, and insights effectively. For more detailed information and a comprehensive understanding of
Databricks, please refer to the [official documentation](https://docs.databricks.com/aws/en/getting-started/).

> **Warning**: This database may charge for metadata queries, such as listing tables or reading schema
> information. These queries can trigger compute usage or per-request billing. You can turn off metadata queries to
> avoid extra costs. For details, see [Disable metadata queries](Data-Editor#disable-metadata-queries).

## Setting up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH and proxies for Databricks.

## Databricks connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Databricks database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your Databricks database.

The page of the connection settings requires you to fill in specific fields to establish the initial connection.

![](images/database/databricks/databricks-connection-main.png)

| Field                     | Description                                                                                     |
|---------------------------|-------------------------------------------------------------------------------------------------|
| **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                       |
| **Host/Instance**         | If you are connecting via host or instance, enter the address of your Databricks database here. |
| **Database**              | Enter the name of the Databricks database you want to connect to.                               |
| **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>      - [Username/password Authentication](Authentication-Database-Native)<br>   - [Password from shell command](Password-from-Shell-Command)<br>   - [DBeaver Profile Authentication](Authentication-DBeaver-profile) ![](images/commercial.png 'Available only in PRO')<br>   - [OAuth (Machine to Machine)](Authentication-Databricks#machine-to-machine) ![](images/commercial.png 'Available only in PRO')<br> - [OAuth (Machine to Machine)](Authentication-Databricks#user-to-machine) ![](images/commercial.png 'Available only in PRO')<br>   - [Personal Access Token](Authentication-Databricks#personal-access-token) ![](images/commercial.png 'Available only in PRO') <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                                                                     |
| **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                             |
| **Driver Settings**       | If there are any [specific driver settings](#databricks-driver-properties), configure them here.                                                                                                                                                                                                                                                                                                                               |

### Connection details

The **Connection Details** section in DBeaver allows you to customize your experience while working with a Databricks database. This includes
options for adjusting the **Connections View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### Databricks driver properties

The settings for Databricks **Driver properties** enable you to adjust the performance of Databricks JDBC driver.
These adjustments can influence the efficiency, compatibility, and features of your Databricks database.

For a complete walkthrough on setting up Databricks JDBC driver properties, you can refer to the official
[Databricks JDBC documentation](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-jdbc-driver-install-and-configuration-guide.pdf).
These guides detail each driver's properties and how they can be used to optimize Databricks database connections. 

You can customize the Databricks driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
Databricks database connections. For a comprehensive guide on these settings, please refer to our [Driver manager](Driver-Manager) article.

### Secure connection configurations

DBeaver supports secure connections to your Databricks database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes** and **AWS SSM** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration) ![](images/commercial.png 'Available only in PRO')

- [**AWS SSM**](AWS-SSM-Configuration) ![](images/commercial.png 'Available only in PRO')

## Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering Databricks with DBeaver

DBeaver provides a host of features designed for Databricks databases. This includes the ability to view and manage
databases, along with numerous unique capabilities aimed at optimizing database operations.

### Databricks database objects

DBeaver lets you view and manipulate a wide range of Databricks database objects. DBeaver has extensive support for
various Databricks metadata types, allowing you to interact with a wide variety of database objects, such as:

- Databases
    - Tables
        - Columns
        - Keys
        - Foreign keys
        - References
    - Views
    - Procedures

## Databricks features in DBeaver

DBeaver is not limited to typical SQL tasks. It also includes numerous additional features compatible with Databricks,
but not exclusive to it:

| Category           | Feature                                                    |
|--------------------|------------------------------------------------------------|
| Data Transfer      | [Data Import](Data-import)                              |
|                    | [Data Export](Data-export)                              |
| Data Visualization | [ERD Guide](ER-Diagrams)                                |
|                    | [GIS Guide](Working-with-Spatial-GIS-data)              |
| Data Generation    | [Mock Data Generation](Mock-Data-Generation) |