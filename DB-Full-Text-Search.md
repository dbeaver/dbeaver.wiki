<!-- frontmatter client=Desktop description="Search database content across tables and connections with case-sensitive options, fast search, and LOB data support in DBeaver." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Use full text search](#use-full-text-search)
<!-- END doctoc -->


## Use full text search

To do a full text search in the database, click the arrow next to the Search icon in the main toolbar and then click **File Search** on the dropdown menu:

![](images/ug/Full-Text-Search-menu.png)

Alternatively, you can click the **Search** button on the main menu and then click the **DB Full-Text** tab in the Search window:

![](images/ug/Full-Text-Search-window.png)

Now you need to choose the database connection or database objects against which to run the search – expand the tree in the **Databases** field to the database connections level or further down and select the checkboxes next to the required connections or database objects.  
> **Note**: The **Search** button is enabled only when you select the right level of checkboxes – database connections or lower nodes.

You can apply a case-sensitive search, fast search and search in numbers and LOBs.

After you click **Search**, the results will open in [Search](Search-Tool) view:

![](images/ug/Search-results-view.png)

Double-clicking a row in the Search view opens the respective object in a dedicated [Database Object editor](Database-Object-Editor).