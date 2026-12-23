<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Community Edition features](#community-edition-features)
- [Integrated database drivers](#integrated-database-drivers)
- [Supported databases](#supported-databases)
  - [Relational databases](#relational-databases)
  - [Non-relational databases](#non-relational-databases)
<!-- END doctoc -->


DBeaver Community Edition is a free, open-source database management tool for database administrators, developers, and
analysts. It provides tools for working with databases, writing SQL, editing data, and managing database objects.

You can use Community Edition without license activation or subscription keys.

> Paid desktop editions offer many capabilities beyond Community Edition. Examples include additional
> [database integrations](Database-drivers), [Visual Query Builder](Visual-Query-Builder), and
> [analytical charts](Managing-Charts) for query results in Lite, Enterprise, and Ultimate;
> [task scheduling](Task-Scheduler) and [data comparison](Data-compare) in Enterprise and Ultimate; and
> [Cloud Explorer](Cloud-Explorer) for working with cloud databases in Ultimate.

## Community Edition features

Community Edition includes tools for working with data, SQL queries, database objects, and connections.

- **Database organization**
    - **Connections and objects**: Navigate connections, schemas, and objects hierarchically in **Connections**. Filter
      objects, organize work in projects, and save frequently used objects as bookmarks.
    - **Database object editing**: View and edit properties, structure, and DDL for supported database objects.
      [Learn more](Database-Object-Editor)
    - **Database diagrams**: View ER diagrams for existing database objects or create custom diagrams.
      [Learn more about ER diagrams](ER-Diagrams) and [custom diagrams](Custom-Diagrams).

- **Query development**
    - **SQL Editor**: Write and run multiple scripts, save SQL files, and use autocomplete, templates, formatting,
      variables, query outlines, client-side commands, execution plans, and semantic error markers when enabled in the
      editor settings. [Learn more](SQL-Editor)
    - **Query execution monitoring**: Use Query Manager to log and filter query executions, including duration, row
      counts, and errors. [Learn more](Query-Manager)

- **Data visualization**
    - **Data viewing and editing**: Work in grid or text views, edit values inline, inspect individual cells, define
      virtual keys, use lookup values, and navigate related records. View XML, JSON, and spatial data for supported data
      types when the required plugin is available. [Learn more](Data-Editor)
    - **Result-set filtering and sorting**: Filter and sort result sets in the Data Editor. [Learn more](Data-Filters)
    - **Result-set color customization**: Customize result-set colors with color mappings. [Learn more](SQL-Code-Editor)

- **Data import and export**: Move data between databases and external formats. [Learn more](Data-transfer)

- **Administrative tasks**
    - **Backup and restore**: Use native tools to back up and restore PostgreSQL, MySQL, and H2 databases.
      [Learn more](Backup-Restore)
    - **Transaction management**: Manage transaction modes and isolation levels, review pending transactions, and use
      transaction logs. [Learn more](Auto-and-Manual-Commit-Modes)

- **Secure connections**: Connect through SSL and proxies when supported by connection handlers and drivers, and set
  connections to read-only mode.

## Integrated database drivers

Community Edition connects to databases through built-in and downloadable Maven-based JDBC drivers. You can also
configure custom JDBC drivers through the Driver Manager or the Generic driver. 

> For information on configuring drivers, see [Driver Manager](Driver-Manager).

## Supported databases

### Relational databases

- **Altibase**
- **Apache Calcite Avatica**
- [Apache Doris](Database-driver-Apache-Doris)
- **Apache Kylin**
- [Athena](Database-driver-Amazon-Athena)
- **Athena (Legacy)**
- **Azure SQL Server**
- **Babelfish via TDS (beta)**
- [BigQuery](Database-driver-BigQuery)
- [BigQuery (Legacy)](Database-driver-BigQuery)
- **Cache**
- [ClickHouse](Clickhouse)
- [ClickHouse (Legacy)](Clickhouse)
- **Cloudberry**
- [Cloudflare D1](Database-driver-Cloudflare-D1)
- **CockroachDB**
- **CrateDB**
- **CrateDB (Legacy)**
- **CUBRID**
- **Dameng**
- **Databend**
- [Databricks](Database-driver-Databricks)
- [Db2 for IBM i](Database-driver-IBM-Db2)
- [Db2 for LUW](Database-driver-IBM-Db2)
- **Db2 for LUW (Old 8.x)**
- [Db2 for z/OS](Database-driver-IBM-Db2)
- **Denodo**
- **Derby Embedded**
- **Derby Server**
- **DolphinDB**
- **Dremio**
- **DuckDB**
- **EDB**
- **Exasol**
- **Firebird**
- **Firebird Embedded**
- **GaussDB**
- **GBase 8s**
- **GizmoSQL**
- **Google Cloud Spanner**
- **Google Cloud SQL - PostgreSQL**
- **Greengage**
- [Greenplum](Database-driver-Greenplum)
- **GreptimeDB**
- **H2 Embedded**
- **H2 Embedded V.2.1**
- **H2 Embedded V.2.4+**
- **H2 Server**
- **H2GIS Embedded**
- **H2GIS Server**
- **HANA**
- **HSQL Embedded**
- **HSQL Server**
- **Informix**
- **Ingres**
- **InterSystems IRIS**
- **JDBCX**
- **Jennifer**
- **Kingbase**
- **LibSQL**
- [MariaDB](Database-driver-MariaDB)
- **Materialize**
- **MaxDB**
- **Mimer SQL**
- **MonetDB**
- **MS Access (UCanAccess)**
- [MySQL](Database-driver-MySQL)
- **MySQL (Old)**
- [MySQL 5 (Legacy)](Database-driver-MySQL)
- **NDB Cluster**
- [Netezza](Database-driver-Netezza)
- **NuoDB**
- **OceanBase**
- **Ocient**
- **OmniSci (formerly MapD)**
- **OpenEdge**
- **OpenSearch**
- [Oracle](Oracle)
- **Pervasive SQL**
- **PolarDB-X**
- [PostgreSQL](Database-driver-PostgreSQL)
- **PostgreSQL (Old)**
- **PrestoDB**
- **PrestoSQL**
- [Redshift](Database-driver-Amazon-Redshift)
- **RisingWave**
- [Salesforce](Database-driver-Salesforce)
- **Salesforce Data 360**
- **Salesforce Data 360 (Legacy)**
- **SAP ASE jConnect**
- [Snowflake](Snowflake)
- [SQL Server](Database-driver-Microsoft-SQL-Server)
- [SQL Server (Old driver, jTDS)](Database-driver-Microsoft-SQL-Server)
- [SQLite](Database-driver-SQLite)
- **SQream DB**
- **StarRocks**
- **Sybase jConnect**
- **Sybase jTDS**
- **Teiid**
- [Teradata](Database-driver-Teradata)
- **TiDB**
- **TiDB Cloud Lake**
- **Timeplus**
- **Timeplus Proton**
- [Trino](Database-driver-Trino)
- **Vertica**
- **Virtuoso**
- **YashanDB**
- [Yellowbrick](Database-driver-Yellowbrick)
- **YugabyteDB**

### Non-relational databases

- **Apache Drill**
- [Apache Hive 2](Apache-Hive)
- [Apache Hive 4+](Apache-Hive)
- **Apache Ignite**
- **Apache IoTDB**
- **Apache Kyuubi**
- **Apache Phoenix**
- **Apache Spark**
- [Cassandra](Cassandra)
- **Cloudera Impala**
- [Couchbase](Couchbase)
- [CSV Basic](Database-driver-CSV)
- **DBF**
- **Elasticsearch**
- **Machbase**
- **Manticore Search**
- [MongoDB](MongoDB)
- [Neo4j](Database-driver-Neo4j)
- **Open Distro Elasticsearch**
- **OrientDB**
- [Redis](Redis)
- **SnappyData**
- **Solr**
- **TDengine**
- **TDengine Cloud**
- **TimechoDB**
- **TimescaleDB**
- [Timestream](Database-driver-Amazon-Timestream)