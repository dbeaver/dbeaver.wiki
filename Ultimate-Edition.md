<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Ultimate Edition features](#ultimate-edition-features)
  - [Advanced Enterprise features in Ultimate Edition](#advanced-enterprise-features-in-ultimate-edition)
  - [Subscription model](#subscription-model)
  - [Integrated database drivers](#integrated-database-drivers)
    - [Cloud Explorer databases](#cloud-explorer-databases)
  - [CData drivers](#cdata-drivers)
  - [Supported databases](#supported-databases)
    - [Relational databases](#relational-databases)
    - [Non-Relational databases](#non-relational-databases)
<!-- END doctoc -->


[DBeaver Ultimate Edition](https://dbeaver.com/dbeaver-ultimate/) is perfect for users who require a powerful
set of tools for managing complex data environments and are also seeking enhanced cloud capabilities. This edition
builds on the features of the Enterprise Edition by adding specialized tools for cloud database management and
Kafka data streams. It offers seamless integration and efficient management of cloud data sources, making it an
excellent choice for users who need to extend their data handling into the cloud.

> **Note**: The DBeaver Ultimate Edition is designed for individual use only.

## Ultimate Edition features

The Ultimate Edition offering unique capabilities designed for complex, multi-platform data management tasks with a
strong emphasis on enhanced cloud integration:

- **Cloud Explorer**: A tool for managing and connecting cloud-hosted databases. [Learn more](Cloud-Explorer) <br> It
  offers integration with various cloud services:
    - **Amazon Web Services** [Learn more](AWS-Cloud-Explorer)
    - **Google Cloud Platform** [Learn more](Google-Cloud-Explorer)
    - **Microsoft Azure** [Learn more](Azure-Cloud-Explorer)

- **Cloud Storage support**: Enables file management within cloud environments of Amazon Web Services and Google
  Cloud Platform. [Learn more](Cloud-Storage)

- **Kafka support**: Provides integration with Apache Kafka.

### Advanced Enterprise features in Ultimate Edition

In addition to its unique features, the Ultimate Edition utilizes all the advanced capabilities from the Enterprise
Edition, including:

- **Data visualization**
    - **Data filtering and sorting**: Provides tools to filter and sort data directly within the
      database interface. [Learn more](Data-Filters).
    - **Color coding and highlighting**: Simplifies data analysis by color-coding and highlighting
      table rows and fields based on conditions. [Learn more](SQL-Code-Editor).
    - **Functional panels**: Enhance data manipulation by offering additional space in the Data Editor for managing
      complex data types, accessible via tabs in a dedicated panel. [Learn more](Panels).
    - **Tableau integration**: Facilitates integration with Tableau for advanced data visualization and
      analysis. [Learn more](Tableau-integration-in-DBeaver).

- **Query development**
    - **SQL Editor**: Provides code completion for easier writing, auto-formatting, spelling checks, and support for
      variables. [Learn more](SQL-Editor).
    - **Execution plan visualization**: Provides detailed visualizations of SQL execution
      plans. [Learn more](Query-Execution-Plan).
    - **Additional tools for query creation**:
        - **Visual Query Builder (VQB)**: Provides a graphical interface to construct SQL queries without writing
          code. [Learn more](Visual-Query-Builder).
        - **AI Assistant**: Integrates an AI Assistant and AI Chat to offer guidance and automation within the
          SQL Editor. [Learn more](AI-Smart-Assistance).
    - **SQL debugger**: Offers an SQL debugger specifically designed for PostgreSQL, aiding in query
      development and troubleshooting. [Learn more](PGDebugger)

- **Administrative tasks**
    - **Reverse engineering (ERD)**: Provides capabilities for reverse engineering databases into entity-relationship
      diagrams. [Learn more](ER-Diagrams).
    - **Forward engineering**:
        - **Metadata editor**: Enables the management and editing of database metadata. [Learn more](Database-Object-Editor).
        - **Edit mode for ER-Diagrams**: Offers functionalities for editing entity-relationship diagrams to aid in
          database design. [Learn more](Edit-mode).
    - **Administrative tools**:
        - **Backup and Restore**: Offers functionalities for backing up and restoring databases, ensuring data
          safety. [Learn more](Backup-Restore).
        - **Analyze and vacuum**: Tools for optimizing database performance by analyzing and vacuuming database objects.
    - **Permission and user management**: Manages database permissions and user accounts.
    - **Schema comparison**: Provides tools for comparing database schemas either within the same database or across
      different databases. [Learn more](Data-compare).
    - **Data comparison**: Offers tools for comparing data across databases or within different parts of the same
      database. [Learn more](Schema-compare).
    - **Mock data generator**: Provides tools for generating mock data, useful for testing and development
      purposes. [Learn more](Mock-Data-Generation).

- **Data migration**
    - **Export and Import from files**: Supports data export and import in up to 10 different file
      formats. [Learn more](Data-transfer).
    - **Direct transfer between databases**: Provides tools for efficient data migration directly between different
      databases or systems. [Learn more](Data-migration).

- **Security**
    - **Database authentication**: Implements database authentication mechanisms to secure access.
    - **Master and Project Password**:
        - **Master password**: Enables the use of a master password to enhance security across the
          DBeaver. [Learn more](Managing-Master-Password).
        - **Project password**: Facilitates the use of project-specific password to secure
          projects. [Learn more](Project-security).

- **Automation**
    - **Task manager**: A tool for managing and monitoring database tasks, enhancing productivity and
      organization. [Learn more](Task-Management).
    - **Task scheduler**: Allows for scheduling database tasks, automating routine
      operations. [Learn more](Task-Scheduler).
    - **Git integration**: Supports integration with Git for version control, and change
      tracking. [Learn more](Project-team-work).

### Subscription model

The DBeaver Ultimate Edition is offered as an annual subscription, which should be renewed to continue receiving updates and
support.

[Discover more about the DBeaver Ultimate Edition and subscribe](https://dbeaver.com/dbeaver-ultimate/).

### Integrated database drivers

The Ultimate Edition has a comprehensive set of JDBC drivers, offering connectivity to various databases without needing
separate downloads and configurations. Additionally, a versatile ODBC driver is supported for broader database
compatibility.

> For additional details on utilizing the ODBC driver, please consult the [ODBC-JDBC driver](ODBC-JDBC-Driver)
> article.

This edition also includes the Cloud Explorer feature, which provides access to cloud databases such as those on Amazon
Web Services (AWS), Google Cloud Platform (GCP), and Microsoft Azure. Cloud Explorer enables centralized authentication
and automatic configuration, simplifying the management of cloud database connections.

#### Cloud Explorer databases

For a list of supported databases, please refer to the [related section](Cloud-Explorer#supported-databases) in the
Cloud Explorer guide.

### CData drivers

Use CData JDBC drivers to connect to business applications such as HubSpot, Salesforce, and QuickBooks from DBeaver.
Browse the [CData JDBC driver catalog](https://www.cdata.com/jdbc/) for available data sources.

CData drivers are commercial products. You can start a 30-day trial or activate a purchased driver license.

> For information on enabling drivers, setting up connections, and purchasing or activating licenses, see the
> [CData drivers guide](CData-Drivers).

### Supported databases

The Ultimate Edition provides support for a wide range of databases. Below are tables listing the databases available and
specifying whether the Ultimate Edition offers enhanced features compared to the Community Edition.

> **<sup>*</sup>** Enhanced features may include additional metadata capabilities, such as the ability to manage and
> interact with specific database objects unique to certain systems. For instance, managing **Datashares** in Redshift or
> handling **Sequences** in Netezza. These features also cover various advanced authentication methods, and numerous other
> functionalities designed to improve security and data management.

#### Relational databases

| Database name                                                                        | Enhanced features<sup>*</sup> compared to the Community Edition | Available through Cloud Explorer |
|--------------------------------------------------------------------------------------|:---------------------------------------------------------------:|:--------------------------------:|
| **Altibase**                                                                         |                                -                                |                -                 |
| **Apache Arrow**                                                                     |               Not available in Community Edition                |                -                 |
| **Apache Calcite Avatica**                                                           |                                ✓                                |                -                 |
| [Apache Doris](Database-driver-Apache-Doris)                                      |                                -                                |                -                 |
| **Apache Kylin**                                                                     |                                -                                |                -                 |
| [Aurora DSQL](Database-driver-Aurora-DSQL)                                        |               Not available in Community Edition                |                ✓                 |
| **Azure SQL Server**                                                                 |                                ✓                                |                ✓                 |
| **Babelfish via TDS (beta)**                                                         |                                ✓                                |                -                 |
| **CUBRID**                                                                           |                                ✓                                |                -                 |
| **Cache**                                                                            |                                -                                |                -                 |
| [ClickHouse](Clickhouse)                                                          |                                -                                |                -                 |
| **CloudberryDB**                                                                     |                                -                                |                -                 |
| [ClickHouse (Legacy)](Clickhouse)                                                 |                                ✓                                |                -                 |
| **Cloudflare D1**                                                                    |                                -                                |                -                 |
| [CloudSQL - MySQL](Database-driver-MySQL-on-Google-Cloud)                         |               Not available in Community Edition                |                ✓                 |
| [CloudSQL - PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud)               |               Not available in Community Edition                |                ✓                 |
| [CloudSQL - SQL Server](Database-driver-Microsoft-SQL-Server-on-Google-Cloud)     |               Not available in Community Edition                |                ✓                 |
| **CockroachDB**                                                                      |                                -                                |                -                 |
| **CrateDB**                                                                          |                                -                                |                -                 |
| **CrateDB (Legacy)**                                                                 |                                -                                |                -                 |
| [Databricks](Database-driver-Databricks)                                          |                                ✓                                |                -                 |
| **Dameng**                                                                           |                                -                                |                -                 |
| [Db2 for IBM i](Database-driver-IBM-Db2)                                          |                                ✓                                |                -                 |
| [Db2 for LUW](Database-driver-IBM-Db2)                                            |                                -                                |                -                 |
| [Db2 for z/OS](Database-driver-IBM-Db2)                                           |                                ✓                                |                -                 |
| **Denodo 8**                                                                         |                                -                                |                -                 |
| **Derby Embedded**                                                                   |                                -                                |                -                 |
| **Derby Server**                                                                     |                                -                                |                -                 |
| **Dremio**                                                                           |                                -                                |                -                 |
| **DuckDB**                                                                           |                                -                                |                -                 |
| **EDB**                                                                              |                                ✓                                |                -                 |
| **Exasol**                                                                           |                                ✓                                |                -                 |
| **Firebird**                                                                         |               Not available in Community Edition                |                -                 |
| **Fujitsu Enterprise Postgres**                                                      |               Not available in Community Edition                |                -                 |
| **GaussDB**                                                                          |                                -                                |                -                 |
| **GizmoSQL**                                                                         |                                -                                |                -                 |
| [Google AlloyDB](Database-driver-AlloyDB-for-PostgreSQL)                          |               Not available in Community Edition                |                ✓                 |
| [Google Cloud Spanner](Database-driver-Google-Cloud-Spanner)                      |                                ✓                                |                ✓                 |
| [Greenplum](Database-driver-Greenplum)                                            |                                ✓                                |                -                 |
| **GreptimeDB**                                                                       |                                -                                |                -                 |
| **Greengage**                                                                        |               Not available in Community Edition                |                -                 |
| **H2 Embedded**                                                                      |                                ✓                                |                -                 |
| **H2 Embedded V.2**                                                                  |                                -                                |                -                 |
| **H2 Server**                                                                        |                                ✓                                |                -                 |
| **H2GIS Embedded**                                                                   |                                -                                |                -                 |
| **H2GIS Server**                                                                     |                                -                                |                -                 |
| **HANA**                                                                             |                                ✓                                |                -                 |
| **HSQL Embedded**                                                                    |                                -                                |                -                 |
| **HSQL Server**                                                                      |                                -                                |                -                 |
| **Informix**                                                                         |                                ✓                                |                -                 |
| **Ingres**                                                                           |                                -                                |                -                 |
| **InterSystems IRIS**                                                                |                                -                                |                -                 |
| **JDBCX**                                                                            |                                -                                |                -                 |
| **Jennifer**                                                                         |                                -                                |                -                 |
| **MS Access (UCanAccess)**                                                           |                                -                                |                -                 |
| [MariaDB](Database-driver-MariaDB)                                                |                                ✓                                |                -                 |
| **Materialize**                                                                      |                                -                                |                -                 |
| **MaxDB**                                                                            |                                -                                |                -                 |
| **Microsoft Fabric**                                                                 |               Not available in Community Edition                |                -                 |
| **Mimer SQL**                                                                        |                                -                                |                -                 |
| **MonetDB**                                                                          |                                -                                |                -                 |
| [MySQL](Database-driver-MySQL)                                                    |                                ✓                                |                ✓                 |
| [MySQL 5 (Legacy)](Database-driver-MySQL)                                         |                                ✓                                |                -                 |
| **NDB Cluster**                                                                      |                                -                                |                -                 |
| **NetSuite**                                                                         |               Not available in Community Edition                |                -                 |
| [Netezza](Database-driver-Netezza)                                                |                                ✓                                |                -                 |
| **NuoDB**                                                                            |                                -                                |                -                 |
| **ODBC**                                                                             |               Not available in Community Edition                |                -                 |
| **OceanBase**                                                                        |                                -                                |                -                 |
| **Ocient**                                                                           |                                -                                |                -                 |
| **OmniSci (formerly MapD)**                                                          |                                -                                |                -                 |
| **OpenEdge**                                                                         |                                -                                |                -                 |
| **OpenSearch**                                                                       |                                ✓                                |                -                 |
| [Oracle](Oracle)                                                                  |                                ✓                                |                ✓                 |
| **Pervasive SQL**                                                                    |                                -                                |                -                 |
| **PolarDB-X**                                                                        |                                -                                |                -                 |
| [PostgreSQL](Database-driver-PostgreSQL)                                          |                                ✓                                |                ✓                 |
| **PrestoDB**                                                                         |                                -                                |                -                 |
| **PrestoSQL**                                                                        |                                -                                |                -                 |
| **Raima**                                                                            |               Not available in Community Edition                |                -                 |
| [Redshift](Database-driver-Amazon-Redshift)                                       |                                ✓                                |                -                 |
| [Redshift Serverless](Database-driver-Amazon-Redshift)                            |                                ✓                                |                ✓                 |
| **RisingWave**                                                                       |                                -                                |                -                 |
| **SAP ASE jConnect**                                                                 |                                -                                |                -                 |
| [SQL Server](Database-driver-Microsoft-SQL-Server)                                |                                ✓                                |                ✓                 |
| [SQL Server (Old driver, jTDS)](Database-driver-Microsoft-SQL-Server)             |                                ✓                                |                -                 |
| [SQLite](Database-driver-SQLite)                                                  |                                ✓                                |                -                 |
| [SQLite Crypt](Database-driver-SQLite)                                            |               Not available in Community Edition                |                -                 |
| **SQream DB**                                                                        |                                -                                |                -                 |
| [Salesforce](Database-driver-Salesforce)                                          |               Not available in Community Edition                |                -                 |
| **Salesforce Data Cloud**                                                            |                                ✓                                |                -                 |
| **SingleStore**                                                                      |                                ✓                                |                -                 |
| [Snowflake](Snowflake)                                                            |                                ✓                                |                -                 |
| **StarRocks**                                                                        |                                -                                |                -                 |
| **Sybase jConnect**                                                                  |                                ✓                                |                -                 |
| **Sybase jTDS**                                                                      |                                ✓                                |                -                 |
| [Teradata](Database-driver-Teradata)                                              |                                ✓                                |                -                 |
| **TiDB**                                                                             |                                -                                |                -                 |
| **TiDB Cloud Lake**                                                                  |                                -                                |                -                 |
| [Trino](Database-driver-Trino)                                                    |                                -                                |                -                 |
| **VeloDB**                                                                           |               Not available in Community Edition                |                -                 |
| **Vertica**                                                                          |                                ✓                                |                -                 |
| **Virtuoso**                                                                         |                                -                                |                -                 |
| **YashanDB**                                                                         |                                -                                |                -                 |
| [Yellowbrick](Database-driver-Yellowbrick)                                        |                                -                                |                -                 |
| **YugabyteDB**                                                                       |                                -                                |                -                 |

#### Non-Relational databases

| Database name                                                                | Enhanced features<sup>*</sup> compared to the Community Edition | Available through Cloud Explorer |
|------------------------------------------------------------------------------|:---------------------------------------------------------------:|:--------------------------------:|
| **Apache Drill**                                                             |                                ✓                                |                -                 |
| [Apache Hive](Apache-Hive)                                                |                                ✓                                |                -                 |
| **Apache Ignite**                                                            |                                -                                |                -                 |
| **Apache IoTDB**                                                             |                                -                                |                -                 |
| **Apache Kyuubi**                                                            |                                -                                |                -                 |
| **Apache Phoenix**                                                           |                                -                                |                -                 |
| **Apache Spark**                                                             |                                -                                |                -                 |
| [Athena](Database-driver-Amazon-Athena)                                   |                                ✓                                |                ✓                 |
| **Azure Cosmos DB for Cassandra**                                            |               Not available in Community Edition                |                ✓                 |
| [Azure Cosmos DB for MongoDB](Database-driver-CosmosDB)                   |               Not available in Community Edition                |                ✓                 |
| [Azure Cosmos DB for NoSQL](Database-driver-Azure-CosmosDB-for-NoSQL)     |               Not available in Community Edition                |                ✓                 |
| [Cassandra](Cassandra)                                                    |               Not available in Community Edition                |                -                 |
| **Cloudera Impala**                                                          |                                -                                |                -                 |
| **CouchDB**                                                                  |               Not available in Community Edition                |                -                 |
| [Couchbase](Couchbase)                                                    |               Not available in Community Edition                |                -                 |
| [Couchbase 5+](Couchbase)                                                 |               Not available in Community Edition                |                -                 |
| [CSV](Database-driver-CSV)                                                |                                +                                |                -                 |
| **DDL**                                                                      |                                -                                |                -                 |
| **DBF**                                                                      |                                -                                |                -                 |
| [DocumentDB](AWS-DocumentDB)                                              |               Not available in Community Edition                |                ✓                 |
| [DynamoDB](AWS-DynamoDB)                                                  |               Not available in Community Edition                |                ✓                 |
| **Elasticsearch**                                                            |                                ✓                                |                -                 |
| **etcd**                                                                     |               Not available in Community Edition                |                -                 |
| [Firestore](Database-driver-Firestore)                                    |               Not available in Community Edition                |                ✓                 |
| **Gemfire XD**                                                               |                                -                                |                -                 |
| [Google BigQuery](Database-driver-BigQuery)                               |                                ✓                                |                ✓                 |
| [Google Cloud Bigtable](Google-Bigtable)                                  |               Not available in Community Edition                |                ✓                 |
| **Google Sheets**                                                            |               Not available in Community Edition                |                -                 |
| **DolphinDB**                                                                |                                -                                |                -                 |
| [InfluxDB](InfluxDB)                                                      |               Not available in Community Edition                |                -                 |
| [InfluxDB 2](InfluxDB)                                                    |               Not available in Community Edition                |                -                 |
| **TimechoDB**                                                                |                                -                                |                -                 |
| **Timeplus**                                                                 |                                -                                |                -                 |
| **Timeplus Proton**                                                          |                                -                                |                -                 |
| [InfluxDB 3](InfluxDB)                                                    |               Not available in Community Edition                |                -                 |
| **Kafka (ksqlDB)**                                                           |               Not available in Community Edition                |                -                 |
| [Keyspaces](AWS-Keyspaces)                                                |               Not available in Community Edition                |                ✓                 |
| [LDAP](Database-driver-LDAP)                                              |               Not available in Community Edition                |                -                 |
| **Machbase**                                                                 |                                -                                |                -                 |
| **Manticore Search**                                                         |                                -                                |                -                 |
| [MongoDB](MongoDB)                                                        |               Not available in Community Edition                |                -                 |
| [Neo4j](Database-driver-Neo4j)                                            |               Not available in Community Edition                |                -                 |
| [Neptune](Database-driver-Neptune)                                        |               Not available in Community Edition                |                ✓                 |
| **Open Distro Elasticsearch**                                                |                                ✓                                |                -                 |
| **OrientDB**                                                                 |                                -                                |                -                 |
| [Parquet](Database-driver-Parquet)                                        |               Not available in Community Edition                |                -                 |
| [Redis](Redis)                                                            |               Not available in Community Edition                |                -                 |
| **ScyllaDB**                                                                 |               Not available in Community Edition                |                -                 |
| **SnappyData**                                                               |                                -                                |                -                 |
| **Solr**                                                                     |                                -                                |                -                 |
| **TDengine**                                                                 |                                ✓                                |                -                 |
| **TDengine Cloud**                                                           |                                ✓                                |                -                 |
| **TimescaleDB**                                                              |                                -                                |                -                 |
| [Timestream](Database-driver-Amazon-Timestream)                           |               Not available in Community Edition                |                ✓                 |
| **Valkey**                                                                   |               Not available in Community Edition                |                -                 |
| [XLSX](Database-driver-XLSX)                                              |               Not available in Community Edition                |                -                 |
| **Yugabyte CQL**                                                             |               Not available in Community Edition                |                -                 |