<!-- frontmatter client=Desktop description="Learn how to use Panels. This guide covers the Value Viewer, Metadata panel, Calculations panel, and Grouping for data analysis." keywords="dbeaver sum column, dbeaver group by" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Available panels](#available-panels)
- [Open Panels](#open-panels)
<!-- END doctoc -->


Panels provide additional space in the [Data editor](Data-Editor) where you can explore and work with data in
different ways. They open as tabs on the right side of the **Data** tab and are especially useful when working with
complex types (structures, arrays), long text, or binary data.

![](images/ug/Panels.png)

## Available panels

Each panel focuses on a specific task:

| Panel                                                     | Description                                                                                                                                      |
|-----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| [**Value viewer**](Value-Panel)                 | View and edit cell values, including complex types, text, and binary content.                                                                    |
| [**Metadata**](Metadata-Panel)                         | Display metadata for the current row and its columns.                                                                                            |
| [**Calc**](Calc-Panel)                                 | Calculate basic statistics like `COUNT`, `SUM`, or `AVG` for selected data.                                                                      |
| [**Grouping**](Grouping-Panel)                         | Group and aggregate data using SQL-like `GROUP BY` functions.                                                                                    |
| [**References**](References-Panel)                     | View related records from other tables linked by foreign keys.                                                                                   |
| [**Result details**](Result-Details-Panel)             | Show query execution details such as job ID, bytes processed, and cache usage.This panel is specific to [BigQuery](Database-driver-BigQuery). |
| [**Query trace**](Query-Trace-Panel) ![](images/commercial.png 'Available only in PRO') | Trace query execution steps across database nodes. This panel is specific to [Cassandra](Cassandra) and Yugabyte CQL.                         |

## Open Panels

To open a Panels, click **Panels** (![](images/icons/panels-button.png)) on the bottom toolbar or use [shortcut](Shortcuts#panels).

> By default, the [Value viewer](Value-Panel) opens, but you can switch to any other panel from the dropdown menu
> next to **Panels**.