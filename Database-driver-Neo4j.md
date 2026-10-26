<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Neo4j specialty](#neo4j-specialty)
- [Setting up](#setting-up)
- [Neo4j connection settings](#neo4j-connection-settings)
  - [Connection details](#connection-details)
  - [Secure Connection Configurations](#secure-connection-configurations)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Neo4j with DBeaver](#powering-neo4j-with-dbeaver)
- [Neo4j database objects](#neo4j-database-objects)
- [Neo4j features in DBeaver](#neo4j-features-in-dbeaver)
<!-- END doctoc -->

This guide provides instructions on how to set up and use Neo4j with DBeaver.

Start creating a connection in DBeaver. On the initial **Connect to a database** page, enter **Neo4j** in the
search field and select the **Neo4j** data source. For information on creating a connection, see
[Database Connection](Create-Connection).

DBeaver connects to Neo4j using a dedicated JDBC driver. It supports all modern Neo4j versions.

![](images/database/neo4j/neo4j-driver.png)

## Neo4j specialty

Neo4j is a graph database built for working with connected data. It stores data as **nodes** and **relationships**, not
tables. This format is great for things like networks, hierarchies, and recommendations.

Neo4j uses **Cypher** – a SQL-like language designed for graph patterns. It’s optimized for exploring
relationships, not just rows.

> For more, see the [Neo4j documentation](https://neo4j.com/docs/).

## Setting up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, AWS SSM and Kubernetes.

> **Tip**: When you connect to Neo4j for the first time, DBeaver will prompt you to download the driver.
> Click the value under the **Version** column to open a dropdown menu and choose the version you need. For more on
> changing or updating the version, see [how to update driver version](FAQ#how-to-update-driver-version).

## Neo4j connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Neo4j database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your Neo4j database.

The connection settings page requires you to fill in specific fields to establish the initial connection.

![](images/database/neo4j/neo4j-connection-main.png)

| Field                     | Description                                                                                                                         |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                                                           |
| **URL**                   | If you are connecting via URL, enter the URL of your Neo4j database here. This field is disabled if you're connecting via the host. |
| **Host**                  | If you are connecting via host, enter the host address of your Neo4j database here.                                                 |
| **Port**                  | Enter the port number for your Neo4j database. The default Neo4j port is `7687`.                                                    |
| **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>      - [Username/password Authentication](Authentication-Database-Native)<br>   - [Password from shell command](Password-from-Shell-Command)<br>  - [DBeaver Profile Authentication](Authentication-DBeaver-profile) <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Driver Settings**       | If there are any specific driver settings, configure them here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

### Connection details

The **Connection Details** section in DBeaver allows you to customize your experience while working with Neo4j database. This includes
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

DBeaver supports secure connections to your Neo4j database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes**, and **AWS SSM** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration)

- [**AWS SSM**](AWS-SSM-Configuration)

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering Neo4j with DBeaver

DBeaver provides the ability to view and manage databases.

## Neo4j database objects

DBeaver lets you view and work with Neo4j database objects. It supports key metadata types, so you can explore and manage:

- Databases
  - Tables (Nodes)
    - Columns (Properties)
    - Constraints
    - Indexes
    - Foreign Keys (Relationships)
  - Data types

## Neo4j features in DBeaver

In addition, Neo4j includes a range of features designed to enhance the user experience and efficiency when working
with Neo4j databases. Here are some of the key features:

| Category                | Feature                                         |
|-------------------------|-------------------------------------------------|
| Data Transfer           | [Data Export](Data-export)                   |
| Browsing collections    | [JSON documents](Working-with-XML-and-JSON)  |