<!-- frontmatter client=Desktop description="Definitions of terms used in DBeaver." -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Cloud Explorer](#cloud-explorer)
- [Cloud Storage](#cloud-storage)
- [Composite task](#composite-task)
- [Connection](#connection)
- [Connection type](#connection-type)
- [Connections](#connections)
- [Data Editor](#data-editor)
- [Database Object Editor](#database-object-editor)
- [Datasource](#datasource)
- [Driver Manager](#driver-manager)
- [ERD](#erd)
- [Global configuration](#global-configuration)
- [Master password](#master-password)
- [Network profile](#network-profile)
- [Project](#project)
- [Properties Editor](#properties-editor)
- [Query Manager](#query-manager)
- [Session Manager](#session-manager)
- [SQL Editor](#sql-editor)
- [Task](#task)
- [Task Scheduler](#task-scheduler)
- [Virtual column](#virtual-column)
- [Virtual key](#virtual-key)
- [Visual Query Builder](#visual-query-builder)
- [Workspace](#workspace)
<!-- END doctoc -->


## Cloud Explorer

A tool for connecting to databases hosted on AWS, Google Cloud, and Microsoft Azure. Database endpoints are read directly
from each cloud provider, so users don't need to configure every connection manually. [Learn more](Cloud-Explorer)

## Cloud Storage

A file manager for opening and managing files in cloud object storage. It supports Amazon S3, Google Cloud Storage, and Azure Blob
Storage. [Learn more](Cloud-Storage)

## Composite task

A sequence of existing, newly created, or composite tasks that run together. [Learn more](Composite-Tasks)

## Connection

A saved database connection configuration, also called a datasource, with a driver, host, port, database, authentication
settings, and optional network settings. [Learn more](Create-Connection)

## Connection type

A named set of settings that distinguishes database environments. For example, Test can represent staging, while
Production represents live databases and can use safeguards such as manual commits and confirmations. It also controls
automatic cleanup of idle transactions and connections, and background color. [Learn more](Connection-Types)

## Connections

A hierarchical tree of database connections and database objects. It includes schemas, tables, and other objects that
users can open and manage. [Learn more](Database-Navigator)

## Data Editor

A data grid for viewing and editing data from database tables, other database objects, and query results. It includes
filtering
and sorting controls, alternative layouts, and panels for inspecting values and related
information. [Learn more](Data-Editor)

## Database Object Editor

A multi-tab editor for inspecting and managing database objects, including Properties, Data, and Diagram tabs. [Learn
more](Database-Object-Editor)

## Datasource

A database connection definition, also called a connection. It contains the driver, connection parameters,
authentication settings, and network settings. [Learn more](Data-Sources-Json-Reference)

## Driver Manager

A catalog of database drivers and their libraries, connection URL templates, and properties. Users can add, copy, edit,
hide, or delete drivers. [Learn more](Driver-Manager)

## ERD

An entity relationship diagram that visualizes database structure and table relationships. [Learn more](ER-Diagrams)

## Global configuration

Settings and credentials that apply across the DBeaver workspace. Secure storage uses this scope for global network
profiles, global proxy credentials, Maven repository credentials, and AI profile credentials.

## Master password

A password used to encrypt credentials and sensitive data in DBeaver secure
storage. [Learn more](Managing-Master-Password)

## Network profile

Saved SSH, proxy, Kubernetes, or AWS SSM settings that can be reused by multiple connections. A profile can be available
globally or limited to one project. [Learn more](Network-profiles)

## Project

A group of database connections, scripts, diagrams, and other related files. [Learn more](Projects)

## Properties Editor

The Properties tab of the Database Object Editor. It lets users view and change supported properties of a selected
database item, including table column definitions where supported. Database-specific tabs and controls let users manage
supported sub-entities. [Learn more](Properties-Editor)

## Query Manager

A list of executed queries and their details. The details include execution time, duration, affected rows, and
errors. [Learn more](Query-Manager)

## Session Manager

A list of active database sessions with controls for searching and terminating them when supported by the database. Some
databases also support disconnecting sessions. [Learn more](Session-Manager-Guide)

## SQL Editor

An editor for writing, running, saving, and reusing SQL queries and scripts. Query results open in Data Editor
tabs. [Learn more](SQL-Editor)

## Task

A database operation saved with its settings so users can run it again. Tasks automate routine actions such as data
transfer, data import, or data export. [Learn more](Task-Management)

## Task Scheduler

A schedule for running saved tasks automatically at specified times or intervals. [Learn more](Task-Scheduler)

## Virtual column

A calculated column defined in DBeaver with an expression. Its value appears in query results without changing the
underlying database schema. [Learn more](Virtual-column-expressions)

## Virtual key

A set of columns defined in DBeaver to identify rows in a table that has no physical primary key or unique
index. [Learn more](Virtual-Keys)

## Visual Query Builder

A graphical editor for creating SQL queries without writing SQL. Users add tables and configure columns, joins, filters,
and sorting, and DBeaver converts the visual configuration into SQL. [Learn more](Visual-Query-Builder)

## Workspace

The location where configuration and other application files are stored. It contains connections, settings, scripts,
diagrams, and other local data. By default, DBeaver uses `workspace6` inside `DBeaverData`. [Learn more](Workspace-Location)