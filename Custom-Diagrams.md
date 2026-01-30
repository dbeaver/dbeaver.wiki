<!-- frontmatter client=Desktop description="Create an ERD diagram in DBeaver's database diagram maker. Build custom schema diagrams with tables from multiple databases." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Create a custom diagram](#create-a-custom-diagram)
  - [From the Menu Bar](#from-the-menu-bar)
  - [From the Project Explorer](#from-the-project-explorer)
  - [Create Diagram wizard](#create-diagram-wizard)
- [Work with a custom diagram](#work-with-a-custom-diagram)
  - [Combine tables from different connections](#combine-tables-from-different-connections)
  - [Create custom relationships](#create-custom-relationships)
<!-- END doctoc -->


Custom diagrams let you work with database structure in a separate visual workspace. You can combine tables,
relationships, and notes in a single diagram without modifying the database schema. 

> **Important**: Even in custom diagrams, you can use only existing database objects.

![](images/erd/Custom-diagram.png)

## Create a custom diagram

You can create a custom diagram in two ways.

### From the Menu Bar

1. In the [Menu Bar](Application-Window-Overview#menu-bar), click **File -> New**.
2. In the wizard, select **DBeaver -> ER Diagram** and click **Next**.

### From the Project Explorer

1. In the [Project Explorer](Project-Explorer), right-click the **Diagrams** node.
2. Choose **Create New Diagram**.

### Create Diagram wizard

In both cases, the **Create Diagram** wizard opens. Specify the diagram name and optionally select initial tables to add
to the diagram.

## Work with a custom diagram

The diagram opens in a separate editor. You can drag and drop any number of tables into it, including tables from
different connections and database types, such as combining Oracle and MySQL tables in a single diagram.

In a custom diagram, you can:

- combine tables from different connections and database types
- add notes to document structure or decisions
- create custom relationships for analysis

    > **Note**: Relationships created in custom diagrams are stored as [virtual foreign keys](Virtual-Keys).

All changes affect only the diagram and don’t modify the database. To create, modify, or delete database objects,
use [Edit mode](Edit-mode).

> For details on working with diagram elements, layout, styles, notation, and export options,
> see [How to use Diagrams](How-to-use-Diagrams).

### Combine tables from different connections

To add tables to a custom diagram, drag database objects from the [Database Navigator](Database-Navigator) and drop
them onto the diagram canvas.

You can add tables from different connections and even from different database types, for example, combine Oracle and
MySQL tables in a single diagram.

### Create custom relationships

Custom relationships are used for analysis and documentation purposes. To create a relationship:

1. Select **Connection** from the **Palette** panel.
2. Click the source table, then the target table.

    ![](images/erd/erd-custom-relationships.png)

3. Select the columns to define the relationship.

    ![](images/erd/erd-virtual-foreign-key.png)

     > **Note**: Relationships created in custom diagrams are stored as [virtual foreign keys](Virtual-Keys) and don’t affect the
     database.