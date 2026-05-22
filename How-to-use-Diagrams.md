<!-- frontmatter client=Desktop te_description="View database schema diagrams in Team Edition. Visualize Diagrams with table relationships, multiple notations, and export options." description="Learn how to view a database schema in the standard ERD (Entity-Relationship Diagram) form and relations between tables inside the schema." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Work with diagram elements](#work-with-diagram-elements)
- [Explore and adjust diagram structure](#explore-and-adjust-diagram-structure)
  - [Diagram notation and routing](#diagram-notation-and-routing)
    - [Notations](#notations)
    - [Routing types](#routing-types)
    - [Setting Notation and Routing type](#setting-notation-and-routing-type)
  - [Control visibility and appearance](#control-visibility-and-appearance)
    - [Attribute styles](#attribute-styles)
    - [Attribute visibility](#attribute-visibility)
    - [Use color for structure](#use-color-for-structure)
    - [Change element stacking order](#change-element-stacking-order)
    - [Adjust layout behavior](#adjust-layout-behavior)
    - [Use notes](#use-notes)
  - [Generate SQL](#generate-sql)
  - [Print diagram](#print-diagram)
  - [Search tables and columns](#search-tables-and-columns)
  - [Save diagram as](#save-diagram-as)
- [Shortcuts](#shortcuts)
<!-- END doctoc -->


Diagrams help you understand database structure through a visual representation. You use them to inspect tables,
relationships, and metadata, reduce complexity in large schemas, and prepare changes before working with SQL.

You can rearrange layouts, adjust visibility, switch notations and routing, search within diagrams,
generate SQL, and export or print results.


## Work with diagram elements

Start by selecting objects you want to analyze. Selection defines what the diagram highlights, which actions become
available, and which related objects are brought into focus. Use the **Select** tool from
the [Palette panel](ER-Diagrams#palette-panel).

> **Tip**: Diagrams are accessible from the keyboard and can be used without a mouse. For details, see
> the [Accessibility guide](Accessibility-Guide).

You can select elements in several ways:

- click a diagram object to select it
- hold <kbd>Shift</kbd> and click additional elements to extend the selection
- drag the mouse on the canvas to select multiple elements at once

![](images/erd/erd-select-elements.png)

> **Tip**: For a selected table, right-click to open the [context menu](ER-Diagrams#context-menu) and
> access specific actions.

When you select an element, the diagram reacts automatically:

- selecting **multiple tables** by dragging on the canvas highlights connections between them
- selecting a **column** highlights related keys and connections
- selecting a **connection** highlights the linked tables and key columns

![](images/erd/erd-selected-elements.png)

This visual feedback helps you quickly understand how objects are connected without opening properties or reading SQL.
Selected elements become the active context for the diagram.

## Explore and adjust diagram structure

Diagrams are primarily a tool for exploration. After selecting tables or connections, you can:

- move tables manually to clarify relationships
- auto-arrange tables into a compact layout
- change how relationships are displayed using different notations and routing types
- control column visibility and presentation
- apply colors to group or highlight related objects
- add notes to document structure and decisions

> - Use [Custom diagrams](Custom-Diagrams) to group tables or combine objects from different connections.
> - Use [Edit mode](Edit-mode) to apply schema changes to the database.

### Diagram notation and routing

To make complex schemas easier to read, you can control how relationships are drawn and interpreted.

#### Notations

- **IDEF1X** (default): Highly recommended for designing relational databases. It places a strong emphasis on detailing
  entity relationships and constraints. For more information,
  see [IDEF1X Notation](https://www.softwaregems.com.au/Documents/Documentary%20Examples/IDEF1X%20Notation.pdf).

    ![](images/ug/1DEF1X-notation-sample.png)

- **Bachman**: A notation that is particularly useful for data processing diagrams and reflects the data structure of
  the designed system from the data management perspective. For a more detailed understanding, refer
  to [Bachman Notation](https://www.conceptdraw.com/examples/bachman-notation).

    ![](images/ug/Bachman-notation-sample.png)

    > **Note**: Bachman notation is available in [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and
    <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

- **Crow's Foot**: This notation is widely used and is particularly intuitive for representing cardinality and
  relationships between entities. More information is available
  on [Crow's Foot Notation](https://miro.com/diagramming/crows-foot-notation-in-er-diagrams/).

    ![](images/ug/Crows-foot-notation-sample.png)

#### Routing types

- **Shortest paths** (default): Calculate and display the shortest possible lines connecting entities, ensuring a
  compact and efficient diagram representation.

    ![](images/ug/Shortest-paths-router-sample.png)

  > **Tip**: Click on a connection to view detailed relationships.

- **Orthogonal paths**: Uses right-angled lines for clear, structured layouts; Showing direct relationships between
  tables and columns.

    ![](images/ug/Orthogonal-paths-router-sample.png)

    > **Note**: Orthogonal paths are available in [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and
    <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

#### Setting Notation and Routing type

To set notation or routing type in Diagram:

1. Right-click on an empty space within the Diagram area.
2. From the context menu, hover over **Notation** or **Routing** for the respective settings.
3. Select your preferred option from the submenu.

Alternatively, adjust these settings through the Diagram toolbar:

1. Click the **Settings** button ![](images/ug/Configure-columns-visibility-icon.png).
2. In the **Advanced** section, find the **Notation type** or **Routing type** dropdown menu.
3. Choose your preferred setting.

### Control visibility and appearance

Once the structure is clear, adjust visibility and styles to reduce noise and focus on what matters.

#### Attribute styles

Control how columns are rendered inside tables. Right-click the diagram canvas and choose **View Styles**.

| Option                          | Description                                          |
|---------------------------------|------------------------------------------------------|
| **Show icons**                  | Displays icons that indicate column types and roles. |
| **Show data types**             | Displays column data types next to column names.     |
| **Show nullability**            | Shows `NULL` or `NOT NULL` markers for columns.      |
| **Show comments**               | Displays column comments, if available.              |
| **Show fully qualified names**  | Displays schema-qualified table names.               |
| **Sort columns alphabetically** | Sorts columns in tables alphabetically by name.      |

> Style settings affect the visual representation only and don’t change the database schema.

#### Attribute visibility

Control how many columns are shown in tables on the diagram. Right-click the diagram canvas and choose **Show Attributes**.

| Option          | Description                                  |
|-----------------|----------------------------------------------|
| **All**         | Shows all columns for tables in the diagram. |
| **Any keys**    | Shows primary and foreign key columns only.  |
| **Primary key** | Shows primary key columns only.              |
| **None**        | Hides all columns.                           |

> **Tip**: You can apply visibility settings either to all tables or only to the selected table.

#### Use color for structure

You can assign custom colors to highlight important areas or group related objects. Right-click a
diagram object and choose **Set color**.

#### Change element stacking order

Control how elements are layered on the diagram. Right-click a diagram object and choose **Bring to front** or **Send to
back**.

#### Adjust layout behavior

Control how objects are positioned on the diagram. Use layout actions from the [toolbar](ER-Diagrams#toolbar) or
[context menu](ER-Diagrams#context-menu) to auto-arrange tables, keep the current layout,
toggle the grid, and snap elements to the grid.

#### Use notes

Add notes to annotate the diagram. Choose **Note** from [Palette](ER-Diagrams#palette-panel), and place it on the
diagram canvas. Double-click the note to edit its text.

![](images/erd/ERD-Notes.png)

### Generate SQL

Generate SQL statements from selected tables using the diagram context menu.

> For details, see [SQL Generation](SQL-Generation#generate-sql-in-the-diagrams).

### Print diagram

Print the current diagram using the print action on the diagram [toolbar](ER-Diagrams#toolbar).

### Search tables and columns

Open the search field from the [toolbar](ER-Diagrams#toolbar) or press <kbd>Ctrl+F</kbd> to highlight matching tables
and columns on the canvas.

### Save diagram as

Save the current diagram using **Save diagram as…** on the diagram [toolbar](ER-Diagrams#toolbar) to export it as
`SVG`  ![](images/commercial.png 'Available only in PRO'), `PNG`, `GIF`, `BMP`, or `GraphML`.

## Shortcuts

Use keyboard shortcuts to work with diagrams faster. Shortcuts let you navigate between tables, select elements, and
move or resize them.

> For the full shortcut reference, see [Diagram shortcuts](Shortcuts#diagrams).