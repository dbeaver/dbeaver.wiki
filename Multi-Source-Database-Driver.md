<!-- frontmatter client=Desktop status=new description="Use Multi Source Database to query and join data across multiple JDBC databases without moving or copying the data." keywords="Multi Source Database, multi-format connection, cross-database queries, cross-database join, query multiple databases, combine databases, federated database, virtual database, Apache Calcite" -->
<!-- META products: [UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Multi Source database specialty](#multi-source-database-specialty)
- [Setting up](#setting-up)
  - [Driver properties](#driver-properties)
  - [Export schema](#export-schema)
- [Powering Multi Source Database with DBeaver](#powering-multi-source-database-with-dbeaver)
- [Multi Source Database objects](#multi-source-database-objects)
- [Multi Source Database features](#multi-source-database-features)
<!-- END doctoc -->

> **Note**: This feature is available in [Ultimate](Ultimate-Edition) edition only</a>.
<!-- version 26.2 -->

DBeaver supports cross-database queries through Multi Source Database, giving you one SQL editor for data
stored across multiple JDBC databases. Combine tables from different database systems in a single query without moving
or copying the source data.

![](images/database/multi-source/multi-source-drivers.png)

> **Important**: Multi Source Database is read-only.

## Multi Source database specialty

Multi Source Database is based on Apache Calcite, which provides a virtual SQL layer over existing JDBC connections.
In DBeaver, this layer acts as a multi-source connection to the schemas and tables you select.

The driver works with any JDBC data source configured in DBeaver. Use it to run read-only cross-database joins
and analytical queries across different database systems. For example, one query can join a PostgreSQL table with a
MySQL table.

Multi Source Database is read-only. You can query and join data from source connections, but you can't change source
data or database objects through this connection.

> For information about the underlying query engine, see the [Apache Calcite documentation](https://calcite.apache.org/docs/).

## Setting up

Set up each source connection before you create a Multi Source Database connection. A source connection is a regular
database connection in DBeaver that provides data for Multi Source Database. Select an existing connection
from Connections, or create and configure a new one. The multi-source connection reuses its settings and credentials.

> All source connections must belong to the same project. You can't add another Multi Source Database connection as a
> source.

1. Create and test each source connection.
2. On the [toolbar](Application-Window-Overview#toolbar), select **Create Multi Source Database** (![](images/database/multi-source/create-multi-source-database.png)).

    - Alternatively, click the **New Database Connection** button ![](images/ug/new-connection-wizard-button.png) and select **Multi Source Database**.
    - Or select **Database -> Create Multi Source Database**.

3. On the **Configuration** page, select **Add database** (![](images/plus-button.png)), choose a source connection, and
   confirm your selection. 

    > To add a datasource from Connections, drag it to the configuration tree.

4. Expand each source connection and select the schemas and tables to include. Clear a connection checkbox to keep it
   in the configuration without using it.

    ![](images/database/multi-source/expand-each-source-connection.png)

    > By default, a selected schema includes all its tables. After you select individual tables, the connection includes
    > only that list. Add new source tables to the selection when you want to query them.

5. To change the Apache Calcite settings, open the [Driver properties](#driver-properties) tab.
6. Select **Finish** to save the Multi Source Database connection.

### Driver properties

Open the **Driver properties** tab to configure Multi Source Database. The following property is available:

| Property                     | Default | Description                                                                                 |
|------------------------------|---------|---------------------------------------------------------------------------------------------|
| `join.transitive.predicates` | `true`  | Infer filtering conditions from joins and push them to the source connections when possible |

### Export schema

Export the schema when you want to reuse the Multi Source Database configuration in an external Apache Calcite
environment. The model describes the JDBC sources, schemas, and selected tables. The classpath file lists the JDBC
driver libraries that Apache Calcite needs to connect to those sources.

To export the current configuration, select **Export schema** on the **Configuration** page:

1. Select `JSON` or `YAML` as the model format.
2. Select the export folder. DBeaver creates `calcite-model.json` or `calcite-model.yaml` and
   `calcite-model.classpath`, then opens the folder.

> **Important**: Exported Calcite models can contain the JDBC URL, user name, and saved password from the included
> connections. Store exported files securely.

## Powering Multi Source Database with DBeaver

Use one SQL editor to query data from the selected source connections. Apache Calcite plans the query and sends
applicable operations to the underlying connections.

Queries in a Multi Source Database connection follow [Apache Calcite syntax](https://calcite.apache.org/docs/reference.html).
Source-specific SQL features might not be available in a cross-database query.

> **Example**:
> 
> The following query joins customer data from SQLite with booking details from PostgreSQL:
> 
> ```sql
> SELECT
>     c."CustomerId",
>     b."book_ref",
>     b."book_date",
>     b."total_amount" AS "flight_cost"
> FROM "SQLite"."Customer" AS c
> CROSS JOIN "postgresql_bookings"."bookings" AS b
> LIMIT 10;
> 
> ```

## Multi Source Database objects

DBeaver lets you browse the selected source objects in Connections:

- Schemas
    - Tables
        - Columns
    - Views
    - Procedures
    - Data Types

> **Note**: The connection doesn't expose indexes, table constraints, or references. Relationship-based tools don't have
> relationship metadata for Multi Source Database objects.

## Multi Source Database features

DBeaver provides the following features compatible with Multi Source Database connections, but not exclusive to it:

| Category          | Feature                             |
|-------------------|-------------------------------------|
| Data transfer     | [Data Import](Data-import)       |
|                   | [Data Export](Data-export)       |
| Schema management | [Schema Compare](Schema-compare) |
| Data Compare      | [Data Compare](Data-compare)     |