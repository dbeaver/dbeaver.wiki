<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Filter by object type](#filter-by-object-type)
- [Filter by connection status](#filter-by-connection-status)
- [Filter using the context menu](#filter-using-the-context-menu)
- [Filter multiple objects at once](#filter-multiple-objects-at-once)
<!-- END doctoc -->


In the [Connections](Database-Navigator) and [Database Object Editor](Database-Object-Editor), you can
filter database objects to simplify the tree view. Filters apply to connections, schemas, tables, views, and other objects.

> A dots icon `(...)` next to a node name means that a filter is active on its subnodes.
> 
> ![](images/ug/Filtered-object.png)

## Filter by object type

Use the dropdown next to the filter mode button ![](images/icons/filter-mode-button.png) to choose what types of objects to
filter in the Connections tree:

| Icon                                                   | Filter option                       | Description                                                     |
|--------------------------------------------------------|-------------------------------------|-----------------------------------------------------------------|
| ![](images/icons/filter-connections-button.png)           | **Filter connections**              | Filters connection nodes in the Connections tree.                 |
| ![](images/icons/filter-catalogs-and-schemas-button.png)  | **Filter catalogs and schemas**     | Filters catalogs and schemas.                                   |
| ![](images/icons/filter-tables-procedures-button.png)     | **Filter tables, procedures, etc.** | Filters leaf-level objects like tables, views, procedures, etc. |

![](images/ug/DB-filter-object-types.png)

Start typing in the field to filter by name within the selected object type.  
Results update instantly.

You can use:

- Exact names — for example, `order`
- Wildcards (`*`) — for example, `user*`
- Multiple values separated by `|`, `,`, or space — for example, `user*, order report|log`

![](images/ug/DB-multiple-filter.png)

> **Tip**: When filtering catalogs/schemas or tables/procedures, only expanded parts of the tree are included. Collapse
> unused sections to improve performance.

## Filter by connection status

Use the toolbar in the **Connections** to control which connections are shown:

| Icon                                           | Filter option            | Description                                  |
|------------------------------------------------|--------------------------|----------------------------------------------|
| ![](images/icons/show-all-connections-button.png) | **Show all connections** | Displays all saved connections.              |
| ![](images/icons/show-connected-only-button.png)  | **Show connected only**  | Displays only currently active connections.  |

You can switch between these modes by clicking the icon.

## Filter using the context menu

Right-click any object and use the **Filter** submenu:

| Filter option                    | Description                                                                                                                           |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| **Hide `[object name]`**         | Hides this object, shows all others.                                                                                                  |
| **Show only `[object name]`**    | Shows only this object, hides others.                                                                                                 |
| **Toggle filter**                | Inverts the current filter (hides visible, shows hidden).                                                                             |
| **Clear filter**                 | Removes the filter entirely.                                                                                                          |
| **Configure `[objects]` filter** | Available on folders like **Tables** or **Indexes**. Opens advanced filtering options. See [Configure Filters](Configure-Filters). |

## Filter multiple objects at once

1. Select several objects of the same type (use <kbd>Ctrl</kbd> or <kbd>Shift</kbd>).
2. Right-click -> **Filter** -> Choose an option:

| Filter option                  | Description                                  |
|--------------------------------|----------------------------------------------|
| **Hide N objects**             | Hides selected objects.                      |
| **Show only selected objects** | Shows only selected objects, hides the rest. |

To reset this filter, right-click the parent folder (with `(...)`), then click **Filter -> Clear filter**.