<!-- frontmatter client=Desktop description="DBeaver Lite manual and docs: Learn Lite Edition features, including AI Assistant, ERD diagrams, data filtering, charts, and database support." keywords="data visualization tool, lightweight sql client, dbeaver lite manual, dbeaver lite docs" -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Lite Edition features](#lite-edition-features)
  - [Subscription model](#subscription-model)
  - [Integrated database drivers](#integrated-database-drivers)
  - [CData drivers](#cdata-drivers)
  - [Supported databases](#supported-databases)
    - [Relational databases](#relational-databases)
    - [Non-Relational databases](#non-relational-databases)
<!-- END doctoc -->


[DBeaver Lite Edition](https://dbeaver.com/dbeaver-lite/) is tailored for users who need basic tools to work with
databases. This version offers a streamlined interface that focuses on simple database tasks like viewing data and
running queries. It is especially useful for business users who need an easy-to-use tool.

> **Note**: The DBeaver Lite Edition is designed for individual use only.

## Lite Edition features

Key features included in the Lite Edition are designed to support everyday database tasks with minimal hassle:

- **Data Visualization**
    - **Color coding and highlighting**: Simplifies data analysis by color-coding and highlighting
      table rows and fields based on conditions. [Learn more](SQL-Code-Editor).
    - **Data filtering and sorting**: Provides tools to filter and sort data directly within the
      database interface. [Learn more](Data-Filters).
    - **Analytical charts**: Offers tool for creating analytical charts to represent data
      visually. [Learn more](Managing-Charts).
    - **Entity relationship diagrams**: Visualize database schemas through entity-relationship
      diagrams. [Learn more](ER-Diagrams).

- **Data import/export**
    - **Office formats support (XLS)**: Enables users to import and export data in Office formats, specifically
      Excel (`XLS`). [Learn more](Data-transfer).

- **Query development**
    - **AI Assistant in SQL Editor**: Integrates an AI Assistant and AI Chat to offer guidance and automation within the
      SQL Editor. [Learn more](AI-Smart-Assistance).
    - **Search in query history**: Enables searching through previous queries for easier management and reuse.
    - **Spelling**: Provides spelling verification to improve the quality and accuracy of SQL
      scripts. [Learn more](Spelling).
    - **Visual query builder**: Provides a graphical interface to construct SQL queries without writing
      code. [Learn more](Visual-Query-Builder).

- **Comprehensive security support**: Ensures secure access to databases within your environment, even if
  they are protected by Single Sign-On (SSO), Kerberos, SSL, and other security measures.

### Subscription model

The DBeaver Lite Edition is offered as an annual subscription, which should be renewed to continue receiving updates and
support.

[Discover more about the DBeaver Lite Edition and subscribe](https://dbeaver.com/dbeaver-lite/).

### Integrated database drivers

The Lite Edition has a comprehensive set of JDBC drivers, offering connectivity to various databases without needing
separate downloads and configurations. Additionally, a versatile ODBC driver is supported for broader database
compatibility.

> For additional details on utilizing the ODBC driver, please consult the [ODBC-JDBC driver](ODBC-JDBC-Driver)
> article.

### CData drivers

Use CData JDBC drivers to connect to business applications such as HubSpot, Salesforce, and QuickBooks from DBeaver.
Browse the [CData JDBC driver catalog](https://www.cdata.com/jdbc/) for available data sources.

CData drivers are commercial products. You can start a 30-day trial or activate a purchased driver license.

> For information on enabling drivers, setting up connections, and purchasing or activating licenses, see the
> [CData drivers guide](CData-Drivers).

### Supported databases

The Lite Edition provides support for a wide range of databases. Below are tables listing the databases available and
specifying whether the Lite Edition offers enhanced features compared to the Community Edition.

> **<sup>*</sup>** Enhanced features may include additional metadata capabilities, such as the ability to manage and
> interact with specific database objects unique to certain systems. For instance, managing **Roles** in Redshift.
> These features also cover various advanced authentication methods, and numerous other functionalities designed to
> improve security and data management.

#### Relational databases

| Database name                                                                        | Enhanced features<sup>*</sup> compared to the Community Edition |
|--------------------------------------------------------------------------------------|:---------------------------------------------------------------:|
| **Altibase**                                                                         |                                -                                |
| **Apache Arrow**                                                                     |               Not available in Community Edition                |
| **Apache Calcite Avatica**                                                           |                                ✓                                |
| [Apache Doris](Database-driver-Apache-Doris)                                      |                                -                                |
| **Apache Kylin**                                                                     |                                -                                |
| [Aurora DSQL](Database-driver-Aurora-DSQL)                                        |               Not available in Community Edition                |
| **Azure SQL Server**                                                                 |                                ✓                                |
| **Babelfish via TDS (beta)**                                                         |                                ✓                                |
| **CUBRID**                                                                           |                                ✓                                |
| **Cache**                                                                            |                                -                                |
| [ClickHouse](Clickhouse)                                                          |                                -                                |
| **CloudberryDB**                                                                     |                                -                                |
| [ClickHouse (Legacy)](Clickhouse)                                                 |                                ✓                                |
| **Cloudflare D1**                                                                    |                                -                                |
| [CloudSQL - MySQL](Database-driver-MySQL-on-Google-Cloud)                         |               Not available in Community Edition                |
| [CloudSQL - PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud)               |               Not available in Community Edition                |
| [CloudSQL - SQL Server](Database-driver-Microsoft-SQL-Server-on-Google-Cloud)     |               Not available in Community Edition                |
| **CockroachDB**                                                                      |                                -                                |
| **CrateDB**                                                                          |                                -                                |
| **CrateDB (Legacy)**                                                                 |                                -                                |
| [Databricks](Database-driver-Databricks)                                          |                                ✓                                |
| **Dameng**                                                                           |                                -                                |
| [Db2 for IBM i](Database-driver-IBM-Db2)                                          |                                ✓                                |
| [Db2 for LUW](Database-driver-IBM-Db2)                                            |                                -                                |
| [Db2 for z/OS](Database-driver-IBM-Db2)                                           |                                ✓                                |
| **Denodo 8**                                                                         |                                -                                |
| **Derby Embedded**                                                                   |                                -                                |
| **Derby Server**                                                                     |                                -                                |
| **Dremio**                                                                           |                                -                                |
| **DuckDB**                                                                           |                                -                                |
| **EDB**                                                                              |                                ✓                                |
| **Exasol**                                                                           |                                ✓                                |
| **FerretDB**                                                                         |               Not available in Community Edition                |
| **Firebird**                                                                         |                                ✓                                |
| [Firestore](Database-driver-Firestore)                                            |               Not available in Community Edition                |
| **Fujitsu Enterprise Postgres**                                                      |               Not available in Community Edition                |
| **GaussDB**                                                                          |                                -                                |
| **GizmoSQL**                                                                         |                                -                                |
| [Google AlloyDB](Database-driver-AlloyDB-for-PostgreSQL)                          |               Not available in Community Edition                |
| [Google Cloud Spanner](Database-driver-Google-Cloud-Spanner)                      |                                ✓                                |
| [Greenplum](Database-driver-Greenplum)                                            |                                ✓                                |
| **GreptimeDB**                                                                       |                                -                                |
| **Greengage**                                                                        |               Not available in Community Edition                |
| **H2 Embedded**                                                                      |                                ✓                                |
| **H2 Embedded V.2**                                                                  |                                -                                |
| **H2 Server**                                                                        |                                ✓                                |
| **H2GIS Embedded**                                                                   |                                -                                |
| **H2GIS Server**                                                                     |                                -                                |
| **HANA**                                                                             |                                ✓                                |
| **HSQL Embedded**                                                                    |                                -                                |
| **HSQL Server**                                                                      |                                -                                |
| **Informix**                                                                         |                                ✓                                |
| **Ingres**                                                                           |                                -                                |
| **InterSystems IRIS**                                                                |                                -                                |
| **JDBCX**                                                                            |                                -                                |
| **Jennifer**                                                                         |                                -                                |
| **MS Access (UCanAccess)**                                                           |                                -                                |
| [MariaDB](Database-driver-MariaDB)                                                |                                ✓                                |
| **Materialize**                                                                      |                                -                                |
| **MaxDB**                                                                            |                                -                                |
| **Microsoft Fabric**                                                                 |               Not available in Community Edition                |
| **Mimer SQL**                                                                        |                                -                                |
| **MonetDB**                                                                          |                                -                                |
| [MySQL](Database-driver-MySQL)                                                    |                                ✓                                |
| [MySQL 5 (Legacy)](Database-driver-MySQL)                                         |                                ✓                                |
| **NDB Cluster**                                                                      |                                -                                |
| **NetSuite**                                                                         |               Not available in Community Edition                |
| [Netezza](Database-driver-Netezza)                                                |                                ✓                                |
| **NuoDB**                                                                            |                                -                                |
| **ODBC**                                                                             |               Not available in Community Edition                |
| **OceanBase**                                                                        |                                -                                |
| **Ocient**                                                                           |                                -                                |
| **OmniSci (formerly MapD)**                                                          |                                -                                |
| **OpenEdge**                                                                         |                                -                                |
| **OpenSearch**                                                                       |                                ✓                                |
| [Oracle](Oracle)                                                                  |                                ✓                                |
| **Pervasive SQL**                                                                    |                                -                                |
| **PolarDB-X**                                                                        |                                -                                |
| [PostgreSQL](Database-driver-PostgreSQL)                                          |                                ✓                                |
| **PrestoDB**                                                                         |                                -                                |
| **PrestoSQL**                                                                        |                                -                                |
| **Raima**                                                                            |               Not available in Community Edition                |
| [Redshift](Database-driver-Amazon-Redshift)                                       |                                ✓                                |
| [Redshift Serverless](Database-driver-Amazon-Redshift)                            |                                ✓                                |
| **RisingWave**                                                                       |                                -                                |
| **SAP ASE jConnect**                                                                 |                                -                                |
| [SQL Server](Database-driver-Microsoft-SQL-Server)                                |                                ✓                                |
| [SQL Server (Old driver, jTDS)](Database-driver-Microsoft-SQL-Server)             |                                ✓                                |
| [SQLite](Database-driver-SQLite)                                                  |                                ✓                                |
| [SQLite Crypt](Database-driver-SQLite)                                            |               Not available in Community Edition                |
| **SQream DB**                                                                        |                                -                                |
| [Salesforce](Database-driver-Salesforce)                                          |               Not available in Community Edition                |
| **Salesforce Data Cloud**                                                            |                                ✓                                |
| **SingleStore**                                                                      |                                ✓                                |
| [Snowflake](Snowflake)                                                            |                                ✓                                |
| **StarRocks**                                                                        |                                -                                |
| **Sybase jConnect**                                                                  |                                ✓                                |
| **Sybase jTDS**                                                                      |                                ✓                                |
| [Teradata](Database-driver-Teradata)                                              |                                ✓                                |
| **TiDB**                                                                             |                                -                                |
| **TiDB Cloud Lake**                                                                  |                                -                                |
| [Trino](Database-driver-Trino)                                                    |                                -                                |
| **VeloDB**                                                                           |               Not available in Community Edition                |
| **Vertica**                                                                          |                                ✓                                |
| **Virtuoso**                                                                         |                                -                                |
| **YashanDB**                                                                         |                                -                                |
| [Yellowbrick](Database-driver-Yellowbrick)                                        |                                -                                |
| **YugabyteDB**                                                                       |                                -                                |

#### Non-Relational databases

| Database name                                                                | Enhanced features<sup>*</sup> compared to the Community Edition |
|------------------------------------------------------------------------------|:---------------------------------------------------------------:|
| **Apache Drill**                                                             |                                ✓                                |
| [Apache Hive](Apache-Hive)                                                |                                ✓                                |
| **Apache Ignite**                                                            |                                -                                |
| **Apache IoTDB**                                                             |                                -                                |
| **Apache Kyuubi**                                                            |                                -                                |
| **Apache Phoenix**                                                           |                                -                                |
| **Apache Spark**                                                             |                                -                                |
| [Athena](Database-driver-Amazon-Athena)                                   |                                ✓                                |
| **Azure Cosmos DB for Cassandra**                                            |               Not available in Community Edition                |
| [Azure Cosmos DB for MongoDB](Database-driver-CosmosDB)                   |               Not available in Community Edition                |
| [Azure Cosmos DB for NoSQL](Database-driver-Azure-CosmosDB-for-NoSQL)     |               Not available in Community Edition                |
| [Cassandra](Cassandra)                                                    |               Not available in Community Edition                |
| **Cloudera Impala**                                                          |                                -                                |
| **CouchDB**                                                                  |               Not available in Community Edition                |
| [Couchbase](Couchbase)                                                    |               Not available in Community Edition                |
| [Couchbase 5+](Couchbase)                                                 |               Not available in Community Edition                |
| [CSV](Database-driver-CSV)                                                |                                +                                |
| **DDL**                                                                      |                                -                                |
| **DBF**                                                                      |                                -                                |
| [DocumentDB](AWS-DocumentDB)                                              |               Not available in Community Edition                |
| [DynamoDB](AWS-DynamoDB)                                                  |               Not available in Community Edition                |
| **Elasticsearch**                                                            |                                ✓                                |
| **etcd**                                                                     |               Not available in Community Edition                |
| **Gemfire XD**                                                               |                                -                                |
| [Google BigQuery](Database-driver-BigQuery)                               |                                ✓                                |
| [Google Cloud Bigtable](Google-Bigtable)                                  |               Not available in Community Edition                |
| **Google Sheets**                                                            |               Not available in Community Edition                |
| **DolphinDB**                                                                |                                -                                |
| [InfluxDB](InfluxDB)                                                      |               Not available in Community Edition                |
| [InfluxDB 2](InfluxDB)                                                    |               Not available in Community Edition                |
| **TimechoDB**                                                                |                                -                                |
| **Timeplus**                                                                 |                                -                                |
| **Timeplus Proton**                                                          |                                -                                |
| [InfluxDB 3](InfluxDB)                                                    |               Not available in Community Edition                |
| [Keyspaces](AWS-Keyspaces)                                                |               Not available in Community Edition                |
| [LDAP](Database-driver-LDAP)                                              |               Not available in Community Edition                |
| **Machbase**                                                                 |                                -                                |
| **Manticore Search**                                                         |                                -                                |
| [MongoDB](MongoDB)                                                        |               Not available in Community Edition                |
| [Neo4j](Database-driver-Neo4j)                                            |               Not available in Community Edition                |
| [Neptune](Database-driver-Neptune)                                        |               Not available in Community Edition                |
| **Open Distro Elasticsearch**                                                |                                ✓                                |
| **OrientDB**                                                                 |                                -                                |
| [Parquet](Database-driver-Parquet)                                        |               Not available in Community Edition                |
| [Redis](Redis)                                                            |               Not available in Community Edition                |
| **ScyllaDB**                                                                 |               Not available in Community Edition                |
| **SnappyData**                                                               |                                -                                |
| **Solr**                                                                     |                                -                                |
| **TDengine**                                                                 |                                ✓                                |
| **TDengine Cloud**                                                           |                                ✓                                |
| **TimescaleDB**                                                              |                                -                                |
| [Timestream](Database-driver-Amazon-Timestream)                           |               Not available in Community Edition                |
| **Valkey**                                                                   |               Not available in Community Edition                |
| [XLSX](Database-driver-XLSX)                                              |               Not available in Community Edition                |
| **Yugabyte CQL**                                                             |               Not available in Community Edition                |