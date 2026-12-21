<!-- frontmatter client=Desktop -->
<!-- META products: [EE, UE, TE] -->
> **Note**: This feature is available in [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Liquibase Changelog process](#liquibase-changelog-process)
  - [Select containers or objects](#select-containers-or-objects)
  - [Specify objects for changelog](#specify-objects-for-changelog)
  - [Changelog settings](#changelog-settings)
  - [Results view](#results-view)
    - [Save operation as a task](#save-operation-as-a-task)
<!-- END doctoc -->

DBeaver lets you generate a Liquibase Changelog from any schema, database, or container. It captures your
current structure as creation statements, so you can recreate it later, store it in version control, or plug it into
migration workflows. Under the hood, DBeaver uses Liquibase snapshots to read your metadata and convert it into
a changelog format. A changelog contains only structural metadata - tables, views, keys, sequences, and other supported
objects. It doesn’t include table data.

> Changelog generation works with most major [databases](Structure-and-Data-Compare#supported-databases) and
> structural [objects](Structure-and-Data-Compare#objects-included-in-comparison) supported by your database.

## Liquibase Changelog process

### Select containers or objects

1. In the **Connections**, select one or more containers you want to use
2. Open the context menu
3. Choose **Compare/Migrate -> Liquibase Changelog**

    ![](images/ug/tools/schema_compare/schema-compare-navigator.png)

### Specify objects for changelog

1. Make sure you selected the correct containers or objects

    ![](images/ug/tools/schema_compare/schema-changelog-input.png)

2. If everything looks right, click **Next**

### Changelog settings

1. Review and adjust the settings you want to use

     ![](images/ug/tools/schema_compare/schema-changelog-settings.png)

    | Setting                       | Description                                                                                                                                                                                                                     |
    |-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Export result to the file** | Saves the generated diff to a file instead of showing it in the viewer.                                                                                                                                                         |
    | **Output folder**             | Folder where the generated file will be saved. Enabled only when **Export result to the file** is turned on.                                                                                                                    |
    | **Output file pattern**       | Lets you use variables such as database name or timestamp to build the file name. Enabled only when **Export result to the file** is turned on. See more details about [Pre-configured variables](Pre-configured-Variables). |
    | **Report Engine**             | Selects the output format: **DDL**, **Change Log**, **JSON**, **YAML**, or **Plain text**. Enabled only when **Export result to the file** is turned on.                                                                        |
    | **Object types**              | Chooses which structural objects to include in comparison (tables, columns, keys, views, etc.). With Liquibase PRO, you can work with extended metadata. For details, see the [Liquibase PRO guide](Liquibase-PRO).          |

    > Liquibase Changelog generation uses the same global settings as Schema Compare. To adjust quoting, case handling, or
    logging, use the [Schema Compare preferences](Schema-compare#schema-compare-global-preferences).

    > For database-specific Liquibase extensions, see [Configure Liquibase extension libraries](Schema-compare#configure-liquibase-extension-libraries).

2. Click **Proceed** to generate the changelog

<!-- PRO versions: [UE] -->
> **Tip**: You can export the results of a Schema Compare operation to a remote file system
> via [Cloud Storage](Cloud-Storage) using the **Browser remote file system**
> button ![](images/icons/browser-remote-file-system-button.png).

### Results view

By default, you get a **DDL** view of the generated changelog. It shows the structural statements produced from your
containers or objects and lets you review the result before saving or exporting it.

![](images/ug/tools/schema_compare/changelog-result.png)

Use the action panel to manage the results:

| Button/Option      | Description                                                                                                                               |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **All**            | Enables all changes in the changes tree.                                                                                                  |
| **None**           | Disables all changes in the changes tree.                                                                                                 |
| **Refresh Report** | Updates the comparison report to reflect any changes made to the selection or schema.                                                     |
| **Show log**       | Opens the Schema Compare log. You can control the log detail level in [Preferences](Schema-compare#schema-compare-global-preferences). |
| **Export**         | Exports the current changelog report to a `.txt` file.                                                                                    |
| **Save**           | Saves the current state of the report.                                                                                                    |
| **Copy**           | Copies the generated SQL or report text to the clipboard.                                                                                 |
| **Open in Editor** | Opens the current changelog report in the [SQL Editor](SQL-Editor).                                                                    |

#### Save operation as a task

If you generate changelogs regularly, save the operation as a task. You can run it anytime or add it to
a [schedule](Task-Scheduler).

You can also include Changelog generation in a [composite task](Composite-Tasks). For example, if you export the
result as a script, the next step in the composite task can run that script automatically.