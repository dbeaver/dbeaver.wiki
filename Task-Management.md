<!-- frontmatter client=Desktop -->
<!-- META products: [CE, EE, UE, TE] -->
> **Note**: This feature is available in Community, [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Database Tasks view](#database-tasks-view)
  - [Toolbar actions](#toolbar-actions)
  - [Context menu actions](#context-menu-actions)
- [Create tasks](#create-tasks)
  - [Task setup](#task-setup)
  - [Available tasks](#available-tasks)
- [Manage tasks](#manage-tasks)
  - [Add, edit, or delete tasks](#add-edit-or-delete-tasks)
  - [Run a task](#run-a-task)
    - [Run tasks from the command line](#run-tasks-from-the-command-line)
  - [Adjusting task configurations](#adjusting-task-configurations)
  - [Scheduling tasks](#scheduling-tasks)
  - [Set task timeout](#set-task-timeout)
- [Customize the Database Tasks view](#customize-the-database-tasks-view)
  - [Group tasks](#group-tasks)
  - [Configure columns](#configure-columns)
  - [Folders](#folders)
    - [Move tasks between folders](#move-tasks-between-folders)
    - [Delete a folder](#delete-a-folder)
<!-- END doctoc -->

Use tasks to save and reuse configurations for database tools like data transfer or import/export. Tasks help you
automate routine actions and run them with one click. You can create tasks from tool wizards or from the main menu,
group them in folders, and manage them in a dedicated view.


## Database Tasks view

All your tasks are stored in the **Database Tasks** view. Use it to review, organize, and run tasks when you need them.

From this view, you can:

- Add, edit, or delete tasks.
- See task information.
- Run tasks manually.
- Schedule tasks.

![](images/ug/tools/task_manager/task-view.png)

To open it:

- Go to **Database -> Tasks -> Database Tasks**,
- Or click **Open Tasks view** (![](images/ug/tools/task_manager/open-database-tasks-button.png)) from the task creation wizard.

### Toolbar actions

The toolbar includes quick-access buttons:

| Icon                                                          | Name                  | Description                                                       |
|---------------------------------------------------------------|-----------------------|-------------------------------------------------------------------|
| ![](images/ug/tools/task_manager/schedule-task-button.png)    | **Open scheduler**    | Configure time-based task runs.                                   |
| ![](images/ug/Refresh-button.png)                             | **Refresh**           | Reload the task list.                                             |
| ![](images/ug/tools/task_manager/group-tasks-by-category.png) | **Group by category** | Toggle grouping by category (Common/Database-specific).           |
| ![](images/ug/tools/task_manager/group-tasks-by-type.png)     | **Group by type**     | Toggle grouping by type (Export, Import, etc.).                   |
| ![](images/ug/tools/task_manager/run-task-button.png)         | **Run task**          | Start the selected task manually.                                 |
| ![](images/ug/tools/task_manager/view-menu-button.png)        | **View menu**         | Open options to create a new task, add a folder, or delete items. |

> **Tip**: You can also right-click a task in the list to access these actions.

### Context menu actions

Right-click any task in the **Database Tasks** view to access task actions:

| Action                      | Description                                  |
|-----------------------------|----------------------------------------------|
| **Run task**                | Execute the selected task immediately.       |
| **Edit task**               | Open the task editor.                        |
| **Create new task...**      | Open the task creation wizard.               |
| **Copy**                    | Copy task name to clipboard.                 |
| **Delete**                  | Remove the selected task.                    |
| **Create new task folder**  | Create a folder to organize tasks.           |
| **Rename folder**           | Rename a selected folder.                    |
| **Scheduler**               | Access task scheduling settings.             |
| **Group tasks by category** | Enable grouping by user-defined categories.  |
| **Group tasks by type**     | Enable grouping by task type.                |
| **Copy**                    | Copy task info to clipboard.                 |
| **Configure columns**       | Choose which columns to display in the view. |
| **Auto-size columns**       | Adjust column widths to fit content.         |

## Create tasks

You can create a new task from:

- [Database Tasks](#database-tasks-view) view: Go to **Database -> Tasks -> Database Tasks**
- [Menu bar](Application-Window-Overview#menu-bar): Go to **Database -> Tasks -> Create New Task**
- [Toolbar](Application-Window-Overview#toolbar): click arrow next to **Open Tasks view** (![](images/ug/tools/task_manager/open-database-tasks-button.png)) and choose **Create new task**.

    > **Note**: The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

- [Database Navigator](Database-Navigator): Right-click a database object, then select **Tools -> Create new task**
- [Properties editor](Properties-Editor): Right-click a database object, then choose **Tools -> Create new task**

Alternatively, you can save tasks directly from tools
like [Data Transfer](Data-transfer), [Data Compare](Data-compare), [Back up and Restore](Backup-Restore), [Mock Data generator](Mock-Data-Generation-in-DBeaver).
Just configure the tool, click **Save task**, fill in the task details, and save.

### Task setup

1. Open the task creation wizard.

    ![](images/ug/tools/task_manager/task-creation-wizard.png)

2. Fill in the task properties and choose the tool you want to automate:
    
    | Field                               | Description                                                                                       |
    |-------------------------------------|---------------------------------------------------------------------------------------------------|
    | **Name**                            | Enter a unique name for the task.                                                                 |
    | **Description**                     | (Optional) Add a short description to help identify the task later.                               |
    | **Task folder**                     | (Optional) Select a [folder](#folders) to organize tasks.                                         |
    | **Task type**                       | Choose the tool you want to automate. Select from the [list of task types](#available-tasks):<br> |
    |                                     | **Common**: Available for any database type.                                                      |
    |                                     | **Database-specific**: Available only for supported database types.                               |

     > **Note**: The list of available task types depends on the databases listed in **Database Navigator**.

3. Click **Next**.
4. Complete the task-specific configuration wizard.
5. Save the task when you're done.

### Available tasks

Some databases provide their own task sets. For example, MySQL, Oracle, or Exasol add tools like table maintenance,
statistics collection, or trigger control. These tasks appear under the corresponding database node and are available
only for that database type.

> **Note**: Database-specific tasks appear only if at least one connection of that database type exists.

Alongside that, DBeaver provides **Common** tasks. They work with any supported database and cover typical
cross-database workflows:

| Task                 | Description                                             | Reference                                                       |
|----------------------|---------------------------------------------------------|-----------------------------------------------------------------|
| **Composite task**   | Run multiple tasks as a single workflow.                | [Composite tasks](Composite-Tasks)                           |
| **Data compare**     | Compare data between sources and review differences.    | [Data compare](Data-compare)                                 |
| **Data export**      | Export data to files or external targets.               | [Data export](Data-export)                                   |
| **Data import**      | Import data from files.                                 | [Data import](Data-import)                                   |
| **Mock data**        | Generate test data.                                     | [Mock data generation](Mock-Data-Generation-in-DBeaver)      |
| **SQL Script**       | Execute one or more SQL scripts automatically.          | [SQL Script task](SQL-Script-Task)                           |
| **Schema changelog** | Create a changelog for selected data containers.        | [Schema changelog](Liquibase-Changelog)                      |
| **Schema compare**   | Compare database metadata between schemas or databases. | [Schema compare](Schema-compare)                             |
| **Shell command**    | Run a shell command as part of a task.                  | [Shell command task](Working-with-Shell-Commands-in-DBeaver) |

## Manage tasks

To manage tasks open the [Database Tasks](#database-tasks-view) view.

![](images/ug/tools/task_manager/task-view.png)

### Add, edit, or delete tasks

You can manage tasks using the toolbar or by right-clicking a task in the **Database Tasks** view.

Available actions:

| Action     | How to use it                                                                                                                                                                                                              |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Add**    | Click the **View Menu** button (![](images/ug/tools/task_manager/view-menu-button.png)) in the view's toolbar and select **Create new task...**, or right-click to open the context menu and choose **Create new task...** |
| **Edit**   | Select a task, then right-click and choose **Edit task**                                                                                                                                                                   |
| **Delete** | Select a task, then right-click and choose **Delete**                                                                                                                                                                      |

> **Warning**: Deleted tasks can’t be restored.


### Run a task

1. Select a task in the **Database Tasks** view.
2. Right-click it to open the context menu.
3. Click **Run task**.
    - Alternatively, use **Run task** button (![](images/ug/tools/task_manager/run-task-button.png)) on the view’s toolbar.

#### Run tasks from the command line

You can run saved tasks using the DBeaver [command line](Command-Line) interface. Use the `-runTask`
parameter like this: 

```
-runTask "@projectName:taskName"
```

Tasks run in the background without keeping the client open.

If your workspace has only one project, you can omit the `@projectName:` part.

On Windows, use the `dbeaverc` executable (or the legacy name `dbeaver-cli`) to run tasks.

> **Tip**: Add the `-nosplash` [parameter](Command-Line#system-parameters) to skip the splash screen.

### Adjusting task configurations

The process of editing a task is similar to the process of creating a task.

By double-clicking on a task or right-click and choose **Edit task**, the task edit wizard will be opened. In this wizard, you can:

- Change the task properties.
- Change the file format, either output for an export task or input for an import task.
- Alter the set of objects for data transfer.
- Adjust any export/import configuration.

After modifying the task settings, click the **Save task** button. This button is located on the left side of the task
configuration wizard.

### Scheduling tasks

> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

You can schedule tasks for later/regular execution. See the [Task Scheduler](Task-Scheduler) article.

### Set task timeout

You can set how long a task can run before it stops automatically. This helps avoid cases where one long or stuck task prevents the next ones from running.

To configure it:

1. In the [Database Tasks](#database-tasks-view) view, select or create a task.
2. Click the **Timeout** button (![](images/ug/tools/task_manager/timeout-button.png)).

    > **Note**: The **Timeout** button is enabled after you finish setting up the task.

3. Choose a preset duration (1 min, 5 min, 30 min, 1 hour) or set a custom time.

## Customize the Database Tasks view

You can personalize how tasks are displayed in the **Database Tasks** view. Group them by type or category, and choose
which columns are visible.

### Group tasks

To organize your task list:

1. Right-click anywhere in the task list
2. Select **Group tasks by category** or **Group tasks by type** from the context menu

> **Tip**: You can enable both grouping options at the same time.

### Configure columns

To show or hide columns:

1. Right-click anywhere in the task list
2. Click **Configure columns**
3. Select the columns to show or hide

    ![](images/ug/tools/task_manager/task-view-configure-dialog.png)

### Folders

You can organize tasks into folders. To create one: 

1. Right-click in the **Database Tasks** view and select **Create new task folder**.
2. Enter a unique name and choose a project.

#### Move tasks between folders

You can:

- Open a task for editing, click **Back**, and change the folder.
- Drag and drop tasks between folders directly in the view.

#### Delete a folder

To remove a folder, right-click it and select **Delete**.

> **Warning**: All tasks inside will also be deleted. Deleted tasks can’t be restored.