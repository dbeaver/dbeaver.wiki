<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [View referenced data](#view-referenced-data)
- [View referencing data](#view-referencing-data)
<!-- END doctoc -->


The **References** panel shows related records from other tables connected by foreign keys.
It helps you explore table relationships directly in the [Data editor](Data-Editor).

> To open the **References** click **Panels -> References** on the [Right sidebar](Data-Editor#right-sidebar) or
> use [shortcut](Shortcuts#panels).

![](images/ug/reference-panel-list.png)

## View referenced data

If the current table references another table using a foreign key, the panel displays the matching row from that table.
In this case, **record view** is enabled by default, but you can turn it off as in a regular data viewer.

![](images/ug/references-panel-fk.png)

> **Tip**: Click **Open** on the panel toolbar to open the referenced table in a new tab.

## View referencing data

If another table references the current one, the panel shows all rows that refer to the selected primary key in the
current table.

![](images/ug/references-panel-references.png)