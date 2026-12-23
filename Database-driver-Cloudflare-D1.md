<!-- frontmatter client=Desktop title="Cloudflare D1" description="Connect to Cloudflare D1 in DBeaver. Configure account access, discover databases, manage D1 databases, and use SQL and metadata features." te_description="Connect to Cloudflare D1 in Team Edition desktop. Configure account access, discover databases, manage D1 databases, and use SQL and metadata features." keywords="cloudflare d1, dbeaver cloudflare d1, cloudflare database" status=new -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- version 26.3 -->
<!-- START doctoc -->
#### Table of contents
- [Cloudflare D1 specialty](#cloudflare-d1-specialty)
- [Setting up](#setting-up)
- [Cloudflare D1 connection settings](#cloudflare-d1-connection-settings)
  - [Connection details](#connection-details)
  - [Account access and database discovery](#account-access-and-database-discovery)
  - [Cloudflare D1 driver properties](#cloudflare-d1-driver-properties)
- [Secure connection configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Cloudflare D1 with DBeaver](#powering-cloudflare-d1-with-dbeaver)
  - [Cloudflare D1 database objects](#cloudflare-d1-database-objects)
  - [Cloudflare D1 additional features in DBeaver](#cloudflare-d1-additional-features-in-dbeaver)
<!-- END doctoc -->

This guide provides instructions on how to set up and use Cloudflare D1 with DBeaver.

To connect to Cloudflare D1, enter **Cloudflare D1** in the search field on the initial **Connect to a database** page,
then select the **Cloudflare D1** data source. For information on creating a connection, see [Create connection](Create-Connection).

![](images/database/cloudflare-d1/cloudflare-d1-drivers.png)

## Cloudflare D1 specialty

Cloudflare D1 is a serverless SQL database built on SQLite. It stores relational data in tables and supports SQLite SQL
syntax. The driver uses the SQLite dialect.

DBeaver supports Cloudflare D1 features provided by the service, including global read replication with
read-only [replicas](#configure-read-replication) and [Time Travel](#restore-a-cloudflare-d1-database-with-time-travel)
for point-in-time recovery.

> For more details, see the [Cloudflare D1 documentation](https://developers.cloudflare.com/d1/).

## Setting up

Configure a direct connection to Cloudflare D1 with your Cloudflare account ID, API token, and database ID.

## Cloudflare D1 connection settings

Use the **Main** tab to configure the initial connection.

![](images/database/cloudflare-d1/cloudflare-d1-connection-main.png)

| Field                  | Description                                                                                                                                                                                                         |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Database**           | Select a database from the list, or enter its UUID                                                                                                                                                                  |
| **Authentication**     | Enter your [Cloudflare Account ID](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/) and [API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) |
| **Load databases**     | Load the D1 databases available to the API token                                                                                                                                                                    |
| **Connection Details** | Configure [additional connection details](#connection-details)                                                                                                                                                      |
| **Driver Name**        | Review the automatically selected driver name                                                                                                                                                                       |
| **Driver Settings**    | Configure [Cloudflare D1 driver properties](#cloudflare-d1-driver-properties)                                                                                                                                       |

### Connection details

Use the **Connection Details** section to configure connection views, security restrictions, filters, initialization,
and shell commands. For information on these settings, see the following articles:

- [Connection details](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security restrictions](Managing-security-restrictions-for-database-connection)
- [Filters](Configure-Filters)
- [Connection initialization](Configure-Connection-Initialization-Settings)
- [Shell commands](Working-with-Shell-Commands-in-DBeaver)

### Account access and database discovery

Enter the Cloudflare **Account ID** and **API token**, then select **Load databases**. DBeaver requests the
databases available to the token and shows their names and UUIDs in the **Database** field.

Select the initial database and save the connection. DBeaver uses this database when it opens the connection.

### Cloudflare D1 driver properties

The Cloudflare D1 driver uses the DBeaver JDBC driver for the Cloudflare D1 API. Configure its properties from the
**Driver Settings** page.

> For information about the open-source [DBeaver JDBC driver for Cloudflare D1](https://github.com/dbeaver/dbeaver-jdbc-d1),
> see its GitHub repository.

## Secure connection configurations

DBeaver connects to Cloudflare through the API endpoint. For information on configuring a proxy, see [Proxy configuration](Proxy-configuration).

## Secure Storage with Secret Providers

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see
[Secret Providers](Secret-Providers).

## Powering Cloudflare D1 with DBeaver

DBeaver provides features compatible with Cloudflare D1, including SQL editing, data browsing, metadata browsing, and database
object management.

### Cloudflare D1 database objects

DBeaver lets you browse Cloudflare D1 database objects in the Connections tree:

- Catalog
    - Schema
        - Tables
            - Columns
            - Keys
            - Foreign Keys
            - Indexes
            - References
            - Triggers
        - Views
        - Indexes
        - Sequences
        - Table Triggers
        - Data Types

> **Note**: Cloudflare D1 doesn't support transaction-control statements such as `BEGIN`, `COMMIT`, `ROLLBACK`, or
> `SAVEPOINT` through the D1 API. D1 manages transactions for API calls, and it commits multiple statements through the
> API batch operation.

<!-- PRO versions: [LE, EE, UE] start -->
<!--


### Manage Cloudflare D1 databases

DBeaver lets you create and delete Cloudflare D1 databases from the Connections tree.

#### Create a database

1. In the Connections tree, right-click the Cloudflare D1 database catalog and select **Create New Database**.

    ![](images/database/cloudflare-d1/cloudflare-d1-create-database.png)

2. Enter a database name.
3. Select a **Jurisdiction** or a **Primary location hint**.
#### Delete a database

1. In the Connections tree, select the database and choose the delete action.
2. Enter the database UUID to confirm the deletion.

If the database is selected as the initial database, choose another initial database and reconnect before deleting it.

### Configure read replication

1. In DBeaver, right-click the Cloudflare D1 database catalog in the Connections tree and select **View Database**.
2. Open the [Properties editor](Properties-Editor).
3. Set **Read replication mode**.

    ![](images/database/cloudflare-d1/cloudflare-d1-read-replication.png)

    | Read replication mode | Description                                   |
    |-----------------------|-----------------------------------------------|
    | **AUTO**              | Enable read-only replicas for read queries    |
    | **DISABLED**          | Use the primary database instance for queries |

4. Save the database properties.

> For information about D1 read replication, see [Global read replication](https://developers.cloudflare.com/d1/best-practices/read-replication/).

### Restore a Cloudflare D1 database with Time Travel

1. In DBeaver, right-click the Cloudflare D1 database catalog in the Connections tree and select **Time Travel
   (backup / restore)**.

    ![](images/database/cloudflare-d1/cloudflare-d1-time-travel.png)

2. In the **Restore D1 database** dialog, select a recovery point by **Date and time** or enter a saved **Bookmark**.
3. Review the recovery point, then select **Restore database**. The restore replaces the current data and schema with the
   selected state.
4. Save the current bookmark before restoring if you might need to return to the current state.

> For information about D1 Time Travel, see [Time Travel and backups](https://developers.cloudflare.com/d1/reference/time-travel/).


-->
<!-- PRO versions: [LE, EE, UE] end -->

### Cloudflare D1 additional features in DBeaver

DBeaver provides additional features compatible with Cloudflare D1, but not exclusive to it:

| Category           | Feature                                                           |
|--------------------|-------------------------------------------------------------------|
| Data Transfer      | [Data Import](Data-import)                                     |
|                    | [Data Export](Data-export)                                     |
| Data Visualization | [ERD Guide](ER-Diagrams)                                       |
|                    | [Visual Query Builder](Visual-Query-Builder) ![](images/commercial.png 'Available only in PRO') |
|                    | [Charts](Managing-Charts) ![](images/commercial.png 'Available only in PRO')                    |