<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [JDBC and ODBC](#jdbc-and-odbc)
- [CData drivers](#cdata-drivers)
- [Related articles](#related-articles)
<!-- END doctoc -->


DBeaver uses database drivers to connect to different databases. Drivers are small components that translate
application requests into database-specific commands. Most drivers are bundled or can be downloaded automatically. If a
driver is missing, you can add it manually using the [Driver Manager](Driver-Manager).

DBeaver works with a wide range of databases:

- **SQL databases** - PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, DB2, SQLite, Firebird, H2, and more
- **NoSQL databases** - MongoDB, Cassandra, Redis, DynamoDB, etc.
- **Cloud services** - Amazon RDS, Aurora, Google Cloud Spanner, Snowflake, BigQuery, and others
- **Analytics platforms** - ClickHouse, Vertica, Greenplum, Redshift, and more

> For details, see the list of supported databases for your edition:
>
<!-- PRO versions: [CE] start -->
> - [Community Edition](Community-Edition)
<!-- PRO versions: [CE] end -->
> - [Lite Edition](Lite-Edition)
> - [Enterprise Edition](Enterprise-Edition)
> - [Ultimate Edition](Ultimate-Edition)

You can also use [Cloud Explorer](Cloud-Explorer) to browse and manage cloud resources like AWS, Google Cloud, and
Azure directly in DBeaver.

## JDBC and ODBC

By default, DBeaver uses **JDBC drivers**, which are Java libraries (`.jar` files). Lite, Enterprise, and Ultimate
editions also support **ODBC drivers**.

> For details, see [ODBC driver](ODBC-JDBC-Driver).

## CData drivers

Use CData JDBC drivers to connect to business applications such as HubSpot, Salesforce, and Zendesk. For the full list of
available drivers, see the [CData JDBC driver catalog](https://www.cdata.com/jdbc/).

CData drivers are commercial drivers with a 30-day trial and purchased license activation. 

> For information on enabling drivers, configuring connections, and managing licenses,
> see [CData drivers](CData-Drivers).

## Related articles

- [Driver Manager](Driver-Manager) - how to add or configure drivers manually
- [ODBC driver](ODBC-JDBC-Driver) - using ODBC with DBeaver
- [FAQ](FAQ) - common questions about connections and drivers
- [Log files](Log-files) - where to find logs for troubleshooting