<!-- frontmatter client=Desktop description="Learn to view query execution plans in DBeaver. Analyze SQL performance and efficiency visually with the execution plan tree viewer." te_description="Learn to view query execution plans in Team Edition. Analyze SQL performance and efficiency visually with the execution plan tree viewer." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
- [Generate an execution plan](#generate-an-execution-plan)
- [Simple plan view](#simple-plan-view)
  - [Simple plan view toolbar](#simple-plan-view-toolbar)
- [Detailed execution information](#detailed-execution-information)
<!-- END doctoc -->


View query execution plans to understand how a database executes SQL statements and identify expensive operations.

The execution plan view helps you:

- **Identify expensive operations**: Pinpoint which parts of your query consume the most resources.
- **Analyze execution flow**: Trace the sequence of database operations from start to finish.
- **Find bottlenecks**: Locate performance issues in joins, scans, and sorting operations.
- **Understand relationships**: Visualize how data moves between different query steps.

## Supported databases

> **Note**: Execution plans for databases marked with a star are available only
> in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions.

- [MySQL](Database-driver-MySQL)
- [PostgreSQL](Database-driver-PostgreSQL)
- [Greenplum](Database-driver-Greenplum)
- [Microsoft SQL Server](Database-driver-Microsoft-SQL-Server) ![](images/commercial.png 'Available only in PRO')
- [Oracle](Oracle)
- [DB2 LUW](Database-driver-IBM-Db2)
- SAP HANA
- [Google Cloud SQL for PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud) ![](images/commercial.png 'Available only in PRO')
- [Google Cloud SQL for SQL Server](Database-driver-Microsoft-SQL-Server-on-Google-Cloud) ![](images/commercial.png 'Available only in PRO')
- [Google Cloud SQL for MySQL](Database-driver-MySQL-on-Google-Cloud) ![](images/commercial.png 'Available only in PRO')
- [Couchbase](Couchbase) ![](images/commercial.png 'Available only in PRO')
- Firebird
- Exasol
- HSQLDB
- Vertica ![](images/commercial.png 'Available only in PRO')
- [ClickHouse](Clickhouse) ![](images/commercial.png 'Available only in PRO')
- [AlloyDB](Database-driver-AlloyDB-for-PostgreSQL) ![](images/commercial.png 'Available only in PRO')
- [Netezza](Database-driver-Netezza) ![](images/commercial.png 'Available only in PRO')
- OceanBase
- Ocient

## Generate an execution plan

1. Open the [SQL Editor](SQL-Editor).
2. Write a query.
3. Click **Explain Execution Plan** (![](images/ug/Exec-plan.png)) in the editor toolbar.

    > **Note** The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

    You can configure additional plan options before generating the execution plan.

    ![](images/ug/execution-plan/explain-plan-options.png)

    The available options depend on the database and driver.

    > **Tip**: Some databases support additional EXPLAIN parameters, such as `ANALYSE`, `VERBOSE`, `COSTS`, `BUFFERS`, or `TIMING`.

4. Click **OK** to generate the plan.

<!-- PRO versions: [LE, EE, UE] start -->
<!--

## Graph plan view

The Graph plan view displays the execution plan as a graph of connected nodes.

![](images/ug/execution-plan/graph-execution-plan.png)

Each node represents a database operation. Connections between nodes show the execution flow and relationships between
query steps. Learn more on how to [analyze the graph](#analyze-the-graph).

Select a node to view [detailed execution information](#detailed-execution-information).

> **Tip**: Some metrics are available only when specific EXPLAIN options are enabled during plan generation. If required metrics
> are missing, reevaluate (![](images/ug/Refresh-projects-icon.png)) the execution plan with additional EXPLAIN options
> enabled.

### Graph toolbar

| Button                                                                                 | Action                          | Description                                                                                                                            |
|----------------------------------------------------------------------------------------|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/ai/ai-smart-completion-button.png)                                          | Ask AI                          | Explains the execution plan and provides optimization tips using AI. For more information, see [AI Assistant](AI-Smart-Assistance). |
| ![](images/ug/Save-to-local-disk-button.png)                                           | Save plan                       | Saves the execution plan.                                                                                                              |
| ![](images/ug/execution-plan/toggle-direction.png)                                     | Toggle direction                | Switches the graph layout between horizontal and vertical modes.                                                                       |
| ![](images/ug/execution-plan/switch-view.png)                                          | Toggle layout                   | Switches between compact and tree graph layouts.                                                                                       |
| ![](images/ug/execution-plan/expand-all.png)                                           | Expand all                      | Expands all nodes in the graph.                                                                                                        |
| ![](images/ug/execution-plan/expand-light.png)                                         | Collapse all except heavy route | Collapse nodes except the heaviest execution path.                                                                                     |
| ![](images/erd/buttons/zoom-in-button.png) ![](images/erd/buttons/zoom-out-button.png) | Zoom In / Zoom Out              | Zooms in or out of the graph.                                                                                                          |
| ![](images/erd/buttons/search-button.png)                                              | Fit to screen                   | Fits the entire graph into the available space.                                                                                        |
| ![](images/ug/Refresh-projects-icon.png)                                               | Reevaluate                      | Reruns the execution plan using the current query and options.                                                                         |

### Analyze the graph

The graph highlights performance issues using the following visual cues:

- **Status bars**: Colored bars at the bottom of nodes provide a quick visual reference for the relative cost of
  individual operations. Nodes with high execution costs are highlighted in brighter colors, such as red or orange.
- **The heavy route**: DBeaver automatically identifies and colors the most expensive execution path in red to show the
  primary bottleneck.
- **Node metrics**: Each node displays key estimated values, including **Cost**, **Rows**, and percentage of total plan
  cost.

#### Understanding the heavy route

The **heavy route** is the slowest part of your query. If a query is slow, start your optimization here.

Nodes usually turn red for three reasons:

- The database scans the entire table because a suitable index is missing or cannot be used.

    > **Tip**: If you see a **Full Table Scan**, **Seq Scan**, or **Table Access (Full)** on a large table, try adding an
    index to the columns used in your `WHERE` clause.

- You are processing or sorting millions of rows at once.
- Tables are linked inefficiently because of missing keys.


-->
<!-- PRO versions: [LE, EE, UE] end -->

## Simple plan view

The simple plan view displays the execution plan as a table.

![](images/ug/execution-plan/simple-execution-plan.png)

Select a row to view [detailed execution information](#detailed-execution-information).

> **Tip**: Some metrics are available only when specific EXPLAIN options are enabled during plan generation. If required metrics
> are missing, reevaluate (![](images/ug/Refresh-projects-icon.png)) the execution plan with additional EXPLAIN options
> enabled.

### Simple plan view toolbar

| Button                                   | Action                 | Description                                                    |
|------------------------------------------|------------------------|----------------------------------------------------------------|
| ![](images/ug/Refresh-projects-icon.png) | Reevaluate the plan    | Reruns the execution plan using the current query and options. |
| ![](images/ug/View-Source-button.png)    | Open the source query  | Opens the SQL script associated with the execution plan.       |

## Detailed execution information

Select a node to view detailed execution information.

![](images/ug/execution-plan/execution_plan_details.png)

Execution plan data is provided directly by the database engine. The meaning of specific operations, metrics, and
attributes depends on the database system you are using. For detailed information about execution plan operations and
metrics, see the documentation for your database system.