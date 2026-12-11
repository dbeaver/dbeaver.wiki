<!-- frontmatter client=Desktop description="Learn how to create a MongoDB connection with DBeaver. Easily connect using the MongoDB database driver." keywords="dbeaver mongodb, dbeaver mongo, connect to mongodb, mongodb gui tools" headline="DBeaver Documentation | Connect to MongoDB with DBeaver" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Setting Up](#setting-up)
  - [MongoDB connection settings](#mongodb-connection-settings)
    - [Connection details](#connection-details)
  - [MongoDB driver properties](#mongodb-driver-properties)
  - [Secure Connection Configurations](#secure-connection-configurations)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering MongoDB with DBeaver](#powering-mongodb-with-dbeaver)
  - [MongoDB database objects](#mongodb-database-objects)
  - [MongoDB features in DBeaver](#mongodb-features-in-dbeaver)
    - [Browsing MongoDB collections](#browsing-mongodb-collections)
  - [Database operations](#database-operations)
    - [Executing JavaScript](#executing-javascript)
    - [JavaScript sessions](#javascript-sessions)
    - [MongoDB transactions](#mongodb-transactions)
    - [Executing SQL](#executing-sql)
      - [SELECT queries](#select-queries)
        - [Conditions](#conditions)
        - [Nested fields](#nested-fields)
        - [Working with object IDs](#working-with-object-ids)
        - [Working with JOINs](#working-with-joins)
        - [Aggregate functions](#aggregate-functions)
      - [INSERT statement](#insert-statement)
      - [UPDATE statement](#update-statement)
      - [DELETE statement](#delete-statement)
      - [CREATE TABLE statement](#create-table-statement)
      - [DROP TABLE statement](#drop-table-statement)
      - [Working with dates](#working-with-dates)
<!-- END doctoc -->

This guide describes how to connect to and use MongoDB with DBeaver.

To connect to MongoDB, enter **MongoDB** in the search field on the **Connect to a database** page, then select the
**MongoDB** data source. Each connection uses one of two drivers:

- **Current MongoDB driver** - the default for MongoDB 4.2 and later.
- **Legacy MongoDB driver** - for MongoDB versions earlier than 4.2.

> For information on creating a connection, see [Create a connection](Create-Connection). 

> To switch between current and legacy drivers, see [MongoDB connection settings](#mongodb-connection-settings).

![](images/database/mongodb/mongodb-drivers.png)

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies and SSL.


### MongoDB connection settings

In this subsection, we will outline the settings for establishing a direct connection to a MongoDB database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your MongoDB database.

1. The **Main** tab of the connection settings requires you to fill in specific fields to establish the initial connection.

    ![](images/database/mongodb/mongodb-connection-init.png)
    
   | Field                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
   |---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   | **Connect by (Host/URL)** | Choose whether you want to connect using a host or a URL.                                                                                                                                                                                                                                                                                                                                                                                                               |
   | **URL**                   | If you are connecting via URL, enter the URL of your MongoDB database here. This field is disabled if you're connecting via the host.                                                                                                                                                                                                                                                                                                                                   |
   | **Host**                  | If you are connecting via host, enter the host address of your MongoDB database here.                                                                                                                                                                                                                                                                                                                                                                                   |
   | **Database**              | Enter the name of the MongoDB database you want to connect to.                                                                                                                                                                                                                                                                                                                                                                                                          |
   | **Replica Set**           | Specify the name of the replica set if your MongoDB instance is a part of a replica set configuration.                                                                                                                                                                                                                                                                                                                                                                  |
   | **Port**                  | Enter the port number for your MongoDB database. The default MongoDB port is `27017`.                                                                                                                                                                                                                                                                                                                                                                                   |
   | **Authentication**        | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br>    - MongoDB Authentication <br>    - [Password from shell command](Password-from-Shell-Command) <br>     - [DBeaver Profile Authentication](Authentication-DBeaver-profile)  <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).  |
   | **Connection Details**    | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                                                                                                              |
   | **Driver Name**           | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                                                                                                                      |
   | **Driver Settings**       | If there are any [specific driver settings](#mongodb-driver-properties), configure them here.                                                                                                                                                                                                                                                                                                                                                                           |

2. The second page of the connection settings offers additional options that allow you to customize your further
   connection to the MongoDB database.

    ![](images/database/mongodb/mongodb-advanced-settings.png)

   | Field                         | Description                                                                                                      |
   |-------------------------------|------------------------------------------------------------------------------------------------------------------|
   | **Enable casual consistency** | Select to enable causal consistency for operations using the connection's MongoDB client session; off by default |
   | **Legacy server version**     | Select to use the legacy driver for versions earlier than `4.2`                                                  |

#### Connection details

The **Connection Details** section in DBeaver allows you to customize your experience while working with MongoDB database. This includes
options for adjusting the **Connections View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### MongoDB driver properties

You can customize the MongoDB driver in DBeaver via the **Edit Driver** page, accessible by clicking on the **Driver
Settings** button on the first page of the driver settings. This page offers a range of settings that can influence your
MongoDB database connections. For a comprehensive guide on these settings, please refer to our [Driver manager](Driver-Manager) article.

### Secure Connection Configurations

DBeaver supports secure connections to your MongoDB database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes**, **AWS SSM** and **SSL** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**SSL Configuration**](SSL-Configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration)

- [**AWS SSM**](AWS-SSM-Configuration)

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering MongoDB with DBeaver

DBeaver provides a host of features designed for MongoDB databases. This includes the ability to view and manage
collections, along with numerous unique capabilities aimed at optimizing database operations.

### MongoDB database objects

DBeaver lets you view and manipulate a wide range of MongoDB database objects. DBeaver has extensive support for
various MongoDB metadata types, allowing you to interact with a wide variety of database objects, such as:

- Databases
  - Collections
  - Java Script
  - Users
- Administration
  - Active Operations

### MongoDB features in DBeaver

DBeaver is not confined to handling typical SQL tasks. It also embraces the NoSQL database spectrum, offering numerous
unique features specifically designed for MongoDB. Beyond standard SQL operations, DBeaver facilitates a plethora of
MongoDB-specific capabilities, such as:

| Category            | Feature                                          |
|---------------------|--------------------------------------------------|
| Data Types          | BSON Data Types (e.g., Object ID, ISODate)       |
| Security            | User-Based Access Control                        |
| Database Management | MongoDB Stored Procedures (JavaScript Functions) |

Additional features compatible with MongoDB, but not exclusive to it:

| Category           | Feature                                     |
|--------------------|---------------------------------------------|
| Data Transfer      | [Data Import](Data-import)               |
|                    | [Data Export](Data-export)               |
| Session Management | [Session Manager](Session-Manager-Guide) |

#### Browsing MongoDB collections

You can view or edit MongoDB collection content as standard relational tables (in grid/plain text presentations/chart) or as
[JSON documents](Working-with-XML-and-JSON). You can switch between these presentations using the [toolbar](Data-Editor#left-sidebar) of the Data Editor.

![](images/database/mongodb/mongodb-data-json.png)

### Database operations

#### Executing JavaScript

Execute JavaScript statements in the [SQL editor](SQL-Editor) as usual. DBeaver supports all JavaScript queries for
MongoDB versions 2 and 3, as well as a subset of the `mongo` shell queries.

Here is an example that creates a user in the current database:

```js
db.createUser({
    user: 'testuser',
    pwd: 'test',
    roles: []
})
```

This example returns all documents in the collection 'test_col':
```js
db.test_col.find()
```

> **Note**: Scripts will be executed in the current database. You can not set an explicit database name in your query. 
> The current database can be changed on the SQL Editor toolbar or on the [Connections](Database-Navigator).  

#### JavaScript sessions

<!-- version 26.3 -->

Use JavaScript sessions to run operations with a session context:

```js
try {
    var session = db.getMongo().startSession();
    var sessionDb = session.getDatabase("test");
    print("test_users: " + sessionDb.test_users.count());
    print("qa_10615_user_hobbies: " + sessionDb.qa_10615_user_hobbies.count());
} finally {
    session.endSession();
}
```

The session API supports these operations:

| Operation                      | Description                        |
|--------------------------------|------------------------------------|
| `db.getMongo().startSession()` | Starts a client session            |
| `session.startTransaction()`   | Starts a transaction               |
| `session.getDatabase()`        | Returns a database for the session |
| `session.commitTransaction()`  | Commits the transaction            |
| `session.abortTransaction()`   | Discards the transaction changes   |
| `session.endSession()`         | Ends the session                   |

![](images/database/mongodb/mongodb-javascript-session.png)

#### MongoDB transactions

On a deployment that supports transactions, use the session methods in a `try`/`catch` block:

```js
try {
    var session = db.getMongo().startSession();
    session.startTransaction();
    var sessionDb = session.getDatabase("test");
    sessionDb.myCollection.insertOne({ status: "ok" });
    session.commitTransaction();
} catch (error) {
    session.abortTransaction();
    throw error;
} finally {
    session.endSession();
}
```

MongoDB transactions use the same transaction modes in the [SQL Editor](SQL-Editor) and [Data Editor](Data-Editor).
In **Manual commit** mode, changes remain in the open transaction until you select **Commit** or **Rollback** on the
toolbar. In **Auto-commit** mode, DBeaver commits each change immediately.

> For information on switching transaction modes and configuring their defaults, see
> [Auto and Manual Commit Modes](Auto-and-Manual-Commit-Modes).

**Reconnect** keeps the current transaction mode. If you disconnect and connect again, DBeaver uses the default
transaction mode from the connection settings. If MongoDB aborts a transaction on the server, DBeaver starts a
new transaction for the next operation in **Manual commit** mode. If a commit result is unknown, select **Commit** again
before running another operation. Switching to **Auto-commit** commits the active transaction before the mode changes.

> **Important**: MongoDB standalone deployments do not support transactions. Use a replica set or a sharded cluster, and
> set the feature compatibility version to `4.0` or later for a replica set or `4.2` or later for a sharded cluster.

#### Executing SQL

You can use standard SQL statements (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) to manipulate data in MongoDB.

##### SELECT queries

SELECT queries can include `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN` and `HAVING` clauses.

```sql
SELECT * FROM test_col 
WHERE propName.subProp='value'

UPDATE FROM test_col 
SET propsName.val1=123
WHERE propName.subProp='value'
```

> **Note**: The MongoDB dialect does not support SQL sub-queries.

###### Conditions
SELECT queries with `WHERE` clauses support `AND`, `OR`, `<`, `<=`, `>`, `>=`, `=` and `!=` operators:

```sql
SELECT * FROM Employees
WHERE (Country = 'CA' OR Country = 'RU') AND Age > 20;
```
> **Tip**: Be aware that `AND` has a higher precedence than `OR` and will be evaluated first; enclose it with parentheses
> to maintain the correct order.

###### Nested fields

You can differentiate nested JSON fields using a dot. Enclose fields containing special characters (like spaces or
dashes) with double quotes, as demonstrated below:

```sql
SELECT title FROM movies WHERE info."imdb-details".rating > 6
```

###### Working with object IDs

To find a document by ID, use the `ObjectId` function:

```sql
SELECT * FROM documents
WHERE _id = ObjectId('5f9c458018e3c69d0adc0fbd')
ORDER BY value DESC
```

###### Working with JOINs

The SQL dialect for MongoDB supports `LEFT JOIN` and `INNER JOIN` currently:

```sql
SELECT
    ar.Name as Artist,
    al.Title as Album,
    SUM(tr.Milliseconds) as Duration
FROM Track tr
INNER JOIN Album al ON tr.AlbumId = al.AlbumId
INNER JOIN Artist ar ON al.ArtistId = ar.ArtistId
GROUP BY Artist, Album
ORDER BY Duration DESC
```

Remember to specify aliases for both the source and target tables in a defined order, as shown:
```sql
SELECT *
FROM <source> <source-alias>
INNER JOIN <target> <target-alias> ON <source-alias>.column = <target-alias>.column
```

Executing the script below does not yield a merged document but produces separate documents for `Track` and `Album`:
```sql
SELECT *
FROM Track tr
INNER JOIN Album al ON tr.AlbumId = al.AlbumId
```

###### Aggregate functions

In version 22.x only `COUNT` function is supported.  

##### INSERT statement

You cannot use conditions in `INSERT` statements, only the basic form is supported:

```sql
INSERT INTO <collection-name> (field1, field2) VALUES (val1, val2);
```

##### UPDATE statement

While you can use various expressions in the `WHERE` clause, sub-selects or joins are not permissible.

```sql
UPDATE <collection-name> SET field2=val3 WHERE field1=val1;
```

##### DELETE statement

You may use any expression in the `WHERE` clause, but sub-selects or joins are not allowed.

```sql
DELETE FROM <collection-name> WHERE field1=val1;
```

##### CREATE TABLE statement

In the `CREATE TABLE` statement, only the collection name can be specified, column lists are not allowed.

```sql
CREATE TABLE  <collection-name>;
```

##### DROP TABLE statement

```sql
DROP TABLE  <collection-name>;
```

##### Working with dates

When working with dates, ensure to specify them in ISO format. This is applicable in both JavaScript and SQL dialects:

```js
db.dates.insert([
    { value: new Date('2016-05-18T16:00:00Z') },
    { value: new Date('2017-05-18T16:00:00Z') },
    { value: new Date('2018-05-18T16:00:00Z') },
    { value: new Date('2019-05-18T16:00:00Z') },
    { value: new Date('2020-05-18T16:00:00Z') }	
])
```

To query data in JavaScript, follow this example:

```js
db.dates.find({
    value: { $gte: new Date('2018-05-18T16:00:00Z') }
})
```

When querying data in the SQL dialect, you can use either the ISO format or UNIX timestamp (in milliseconds):

```sql
SELECT value FROM dates
WHERE value > ISODate('2018-05-18T16:00:00.000Z')
ORDER BY value DESC

SELECT value FROM dates
WHERE value > ISODate(1526659200000)
ORDER BY value DESC
```