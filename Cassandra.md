<!-- frontmatter client=Desktop description="Learn how to connect DBeaver to Cassandra via database driver, browse tables, and execute CQL queries." keywords="cassandra cql, cassandra database" headline="DBeaver Documentation | Connect to Cassandra & Execute CQL" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Connecting to Cassandra cluster](#connecting-to-cassandra-cluster)
- [Browsing Cassandra tables](#browsing-cassandra-tables)
- [Executing CQL](#executing-cql)
- [ERD](#erd)
<!-- END doctoc -->

DBeaver supports Cassandra schema browser, data viewer and CQL queries execution.
It also supports various administrative tools.

## Connecting to Cassandra cluster

You can connect directly to a server or use SSH tunneling or SOCKS proxy.
DBeaver uses the DataStax Java driver to operate with a server. It supports Cassandra servers 2.x, 3.x or higher.  

![](images/database/cassandra/cassandra-connection-init.png)
![](images/database/cassandra/cassandra-connection-ssh.png)
![](images/database/cassandra/cassandra-connection-ssl.png)
![](images/database/cassandra/cassandra-connection-tcp.png)

## Browsing Cassandra tables

You can browse, view, edit and filter Cassandra tables the same way as with regular (relational) tables.
However, being a distributed key-value database, Cassandra does not support any kind of referential integrity. There are no foreign keys, references, etc.  
You should note that Cassandra has a very advanced (comparing to relational databases) data type system. Each column may be a collection, map, or set of values (with very big number of values). In some cases this makes browsing data in the "Grid" mode inconvenient.

![](images/database/cassandra/cassandra-schema.png)
![](images/database/cassandra/cassandra-data-grid.png)

## Executing CQL

CQL [Cassandra Query Language](http://cassandra.apache.org/doc/4.0/cql/) is a very simple SQL language dialect.  
It supports simple SELECT queries, DDL statements (like CREATE TABLE) and some other query types.

You can use the standard DBeaver SQL editor to execute CQL queries.
DBeaver supports Cassandra query execution, results scrolling, data export/import, mock data generation and other features.
Data viewer (of individual tables or custom CQL query results) query tracing is supported.  

![](images/database/cassandra/cassandra-cql-trace.png)

## ERD

Physical ERD (Entity Relation Diagram) does not make much sense for Cassandra as there are no foreign keys.
However, you can make you own [custom ERD](Custom-Diagrams) and connect an actual Cassandra table with each other using logical associations.