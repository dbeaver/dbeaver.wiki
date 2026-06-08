<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [BigQuery specialty](#bigquery-specialty)
- [Setting up](#setting-up)
- [BigQuery connection settings](#bigquery-connection-settings)
  - [Connection details](#connection-details)
- [Secure connection configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering BigQuery with DBeaver](#powering-bigquery-with-dbeaver)
- [BigQuery database objects](#bigquery-database-objects)
- [BigQuery additional features in DBeaver](#bigquery-additional-features-in-dbeaver)
<!-- END doctoc -->

This documentation details the steps for configuring and utilizing BigQuery with DBeaver. The integration in DBeaver
supports distinctive BigQuery functionalities, accommodating its serverless infrastructure, robust scalability, and
compatibility with multi-cloud data analytics.

Before you can start managing your database, it's essential to establish a connection in DBeaver. If you have not yet created a
connection in DBeaver, please refer to our [Creating a Connection](Create-Connection) article for guidance.

DBeaver supports two BigQuery drivers. Select the appropriate one in the **Connect to a database** window:

- **BigQuery** - the standard driver for production use.
- **BigQuery (Experimental)** - based on the new [Google JDBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/jdbc-for-bigquery), currently in preview and not yet officially released.

![](images/database/bigquery/bigquery-drivers.png)

## BigQuery specialty

BigQuery is a fully managed, serverless data warehouse built for large-scale analytics. It’s optimized for fast SQL
queries across massive datasets and supports both structured and semi-structured data. BigQuery separates storage and
compute, and uses a distributed architecture to execute queries efficiently. Data is stored in a columnar format, and
the system can auto-scale to handle multiple workloads in parallel. BigQuery also supports advanced data types like 
`GEOGRAPHY` for spatial analysis, `BIGNUMERIC` for high-precision calculations, and `INTERVAL` for time-based
logic. You can customize schemas using views and automate workflows using stored procedures. For more on BigQuery
features, see the [BigQuery docs](https://cloud.google.com/bigquery/docs/introduction) overview.

> **Warning**: This database may charge for metadata queries, such as listing tables or reading schema
> information. These queries can trigger compute usage or per-request billing. You can turn off metadata queries to
> avoid extra costs. For details, see [Disable metadata queries](Data-Editor#disable-metadata-queries).

## Setting up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, Proxies, and Kubernetes.

## BigQuery connection settings

In this subsection, we will outline the settings for establishing a direct connection to a BigQuery database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your BigQuery database.

The page of the connection settings requires you to fill in specific fields to establish the initial connection.

![](images/database/bigquery/bigquery-connection-main.png)

| Field                     | Description                                                                                                                                                                            |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Project**               | Enter the project ID for the Google Cloud Project where the BigQuery service is located.                                                                                               |
| **Additional project(s)** | Specify any additional project IDs if applicable.                                                                                                                                      |
| **Host**                  | Set the host URL to the BigQuery API endpoint.                                                                                                                                         |
| **Port**                  | Enter the port number for your BigQuery database. The default BigQuery port is `443`.                                                                                                  |
| **Query dialect**         | Choose the SQL dialect used for query execution: **Standard** (recommended) or **Legacy** BigQuery SQL.                                                                                |
| **Enable session mode**   | Enable this option to maintain state across queries. This is useful for temporary tables or variables. Requires a valid location to be set for the connection to support session mode. |
| **Location**              | Choose a regional location where the session should run (appears when **Enable session mode** is checked).                                                                             |
| **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>      - [Default credentials](GCP-Credentials#default-credentials)<br>    - [Key file](GCP-Credentials#key-file)<br>    - [Web browser / SSO](GCP-Credentials#web-browser)<br>    - [OAuth (Pregenerated)](GCP-Credentials#oauth-pregenerated)<br>    - [DBeaver profile authentication](Authentication-DBeaver-profile) <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                            |
| **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                    |
| **Driver Settings**       | If there are any specific driver settings, configure them here.                                                                                                                                                                                                                                                                                                                       |

### Connection details

The **Connection Details** section in DBeaver allows for further customization of your BigQuery connection. This includes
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

DBeaver supports secure connections to your BigQuery database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes** and **AWS SSM** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration) ![](images/commercial.png 'Available only in PRO')

- [**AWS SSM**](AWS-SSM-Configuration) ![](images/commercial.png 'Available only in PRO')

## Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering BigQuery with DBeaver

DBeaver provides a host of features designed for BigQuery databases. This includes the ability to view schemas,
along with numerous unique capabilities aimed at optimizing database operations.

## BigQuery database objects

DBeaver lets you view and manipulate a range of BigQuery database objects, such as:

- Schemas
    - Tables
        - Columns
        - Keys
        - Foreign keys
        - Indexes
        - References
    - Views
    - Procedures
    - ML Models

## BigQuery additional features in DBeaver

DBeaver provides additional features compatible with BigQuery, but not exclusive to it:

| Category          | Feature                                                             |
|-------------------|---------------------------------------------------------------------|
| Data Transfer     | [Data Import](Data-import)                                       |
|                   | [Data Export](Data-export)                                       |
| Schema Management | [Schema Compare](Schema-compare)                                 |
|                   | [ERD Guide](ER-Diagrams)                                         |
| Data Generation   | [Mock Data Generation](Mock-Data-Generation)          |
| Query insights    | [Result details](Result-Details-Panel)                           |
|                   | [Disable metadata queries](Data-Editor#disable-metadata-queries) |
| Dashboards        | [Bytes Processed for Project](Dashboards)                        |