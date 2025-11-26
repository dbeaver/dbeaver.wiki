<!-- frontmatter client=Desktop description="Connect AWS Neptune to DBeaver. Set up secure SSH, Proxy, SSM, or Kubernetes and manage graph data effortlessly." -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Neptune specialty](#neptune-specialty)
- [Setting up](#setting-up)
- [Neptune connection settings](#neptune-connection-settings)
  - [Connection details](#connection-details)
- [Secure connection configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Neptune with DBeaver](#powering-neptune-with-dbeaver)
  - [Neptune database objects](#neptune-database-objects)
  - [Neptune additional features in DBeaver](#neptune-additional-features-in-dbeaver)
<!-- END doctoc -->

This documentation outlines the process of configuring and using AWS Neptune with DBeaver.

To manage databases using AWS Neptune in DBeaver, establishing a connection is essential. This is done by selecting
the `Neptune` option in the database connection settings of DBeaver. For those new to this process,
our [Creating a Connection](Create-Connection) article provides detailed guidance.

![](images/database/neptune/neptune-drivers.png)
<!-- PRO versions: [UE, TE] start -->
<!--


> **Tip**: Users with [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a>
> editions of DBeaver can connect to their AWS Neptune databases using the [Cloud Explorer](AWS-Cloud-Explorer).


-->
<!-- PRO versions: [UE] end -->
## Neptune specialty

AWS Neptune, as a graph database service, is specialized for use cases involving highly connected data, such as social
networks, recommendation engines, fraud detection, and knowledge graphs. Unlike traditional relational databases,
Neptune is optimized for storing and querying graph data models, including property graphs and RDF (Resource Description
Framework) data. For more detailed information, refer to
the [AWS Neptune database documentation](https://docs.aws.amazon.com/neptune/).

> **Important**: In DBeaver, AWS Neptune is read-only.

## Setting up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, Proxies, AWS SSM and Kubernetes.

## Neptune connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Neptune database using
DBeaver. Correctly configuring your connection ensures seamless interaction between DBeaver and your Neptune database.

The page of the connection settings requires you to fill in specific fields to establish the initial connection.

![](images/database/neptune/neptune-connection-main.png)

| Field                  | Description                                                                                                                                                                                                                                                                                                                                                           |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Host name**          | Enter the address of your AWS Neptune database here.                                                                                                                                                                                                                                                                                                                  |
| **Port**               | Enter the port number for your Neptune database. The default Neptune port is `8192`.                                                                                                                                                                                                                                                                                  |
| **Authentication**     | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>   - [AWS Neptune IAM](AWS-Credentials)<br>     - [DBeaver Profile](Authentication-DBeaver-profile) <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).    |
| **Connection Details** | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                            |
| **Driver Name**        | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                    |
| **Driver Settings**    | If there are any specific driver settings, configure them here. For detailed guide on driver properties please refer to the [official AWS Neptune documentation](https://s3.amazonaws.com/Neptune-downloads/drivers/JDBC/SimbaNeptuneJDBC-2.0.25.1001/doc/Simba+Neptune+JDBC+Connector+Install+and+Configuration+Guide.pdf).                                          |

### Connection details

The **Connection Details** section in DBeaver allows for further customization of your Neptune connection. This includes
options for adjusting the **Navigator View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Database Navigator](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

## Secure connection configurations

DBeaver supports secure connections to your Neptune database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes** and **AWS SSM** connections, can be found in various referenced articles.
For a comprehensive understanding, please refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration)

- [**AWS SSM**](AWS-SSM-Configuration)

## Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering Neptune with DBeaver

DBeaver provides a host of features designed for Neptune databases. This includes the ability to view schemas,
along with numerous unique capabilities aimed at optimizing database operations.

### Neptune database objects

DBeaver lets you view a range of Neptune database objects, such as:

- Schemas
    - Tables
        - Columns

### Neptune additional features in DBeaver

DBeaver provides additional features compatible with Neptune, but not exclusive to it:

| Category          | Feature                                     |
|-------------------|---------------------------------------------|
| Data Transfer     | [Data Export](Data-export) |
| Schema Management | [Schema Compare](Schema-compare)         |