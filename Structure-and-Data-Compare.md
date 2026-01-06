<!-- frontmatter client=Desktop -->
<!-- META products: [CE, EE, UE, TE] -->
> **Note**: This feature is available in Community, [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Schema Compare and Changelog](#schema-compare-and-changelog)
  - [Schema Compare](#schema-compare)
  - [Liquibase Changelog](#liquibase-changelog)
  - [Supported databases](#supported-databases)
  - [Objects included in comparison](#objects-included-in-comparison)
  - [Additional Liquibase resources](#additional-liquibase-resources)
- [Data Compare](#data-compare)
- [Simple Structure Compare](#simple-structure-compare)
<!-- END doctoc -->

DBeaver provides tools to compare database structures and data and to track changes. You can use
**Schema Compare** to review schema differences in detail, **Liquibase Changelog** to generate changelogs,
**Data Compare** to compare table data or query results, and **Simple Structure Compare** for quick object-level checks.

## Schema Compare and Changelog

### Schema Compare

Schema Compare shows the differences between two database structures. It highlights changes in a clean diff view and
generates scripts to align one side with the other.

![](images/ug/tools/schema_compare/schema-compare-result-ddl.png)

> See [Schema Compare](Schema-compare) guide.

### Liquibase Changelog

Changelog generation creates a snapshot of selected containers or objects.
It outputs a Liquibase Changelog with creation statements for tables, views, keys, sequences, and other metadata.

![](images/ug/tools/schema_compare/changelog-result.png)

> See [Liquibase Changelog](Liquibase-Changelog) guide.

### Supported databases

Schema Compare and Liquibase Changelog works with any JDBC-compatible database that
[Liquibase supports](https://docs.liquibase.com/secure/integration-guide-5-0/what-databases-are-supported-by-liquibase).

Both features have been tested with the databases below and work reliably with them:

| Database                                        | Database                                                  |
|-------------------------------------------------|-----------------------------------------------------------|
| **CockroachDB**                                 | [**Oracle**](Oracle)                                   |
| [**Databricks**](Database-driver-Databricks) | [**PostgreSQL**](Database-driver-PostgreSQL)           |
| [**DB2**](Database-driver-IBM-Db2)           | [**Redshift**](Database-driver-Amazon-Redshift)        |
| **Derby**                                       | **SAP HANA**                                              |
| **EnterpriseDB**                                | [**Snowflake**](Snowflake)                             |
| **Firebird**                                    | [**SQLite**](Database-driver-SQLite)                   |
| [**Greenplum**](Database-driver-Greenplum)   | [**SQL Server**](Database-driver-Microsoft-SQL-Server) |
| **Informix**                                    | [**Teradata**](Database-driver-Teradata)               |
| [**MySQL/MariaDB**](Database-driver-MySQL)   | **Vertica**                                               |
| [**Netezza**](Database-driver-Netezza)       | **YugabyteDB**                                            |
| [**DB2i**](Database-driver-IBM-Db2)          |                                                           |

> **Note**: Some databases, such as **SQLite** and **Firebird**, don’t use catalogs or schemas.
> In those cases, the entire **datasource** is compared as a single unit.

### Objects included in comparison

Most databases let you compare core structural objects, such as:

- tables
- views
- columns
- primary keys
- foreign keys
- indexes
- sequences
- unique constraints

> With Liquibase PRO, you can work with extended metadata. For details, see the [Liquibase PRO guide](Liquibase-PRO).

### Additional Liquibase resources

For more information on Liquibase, refer to:

- [how Liquibase works](https://www.liquibase.com/how-liquibase-works)
- [core Liquibase usage concepts](https://www.liquibase.org/get-started/core-usage)
- [Liquibase PRO get started](https://www.liquibase.org/get-started/quickstart)

## Data Compare

Data Compare checks differences between two tables or two query results. It helps you spot changes in rows and values,
navigate differences quickly, and generate SQL scripts to sync data between sources.

![](images/ug/tools/data-compare/data-compare-viewer.png)

> See the [Data Compare](Data-compare) guide.

## Simple Structure Compare

Simple Structure Compare compares two individual objects side by side. It works as a lightweight, built-in tool for
reading metadata, exploring child nodes, and highlighting differences in tables, columns, keys, indexes, and other
structural elements.

![](images/ug/tools/schema_compare/simple-structure-compare-result.png)

> See the [Simple Structure Compare](Simple-Structure-Compare) guide.