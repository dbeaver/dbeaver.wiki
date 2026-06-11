<!-- frontmatter client=Desktop description="Learn how to manage scripts, including how to save, load, and rename them. " keywords="dbeaver script location, where does dbeaver save scripts, dbeaver where are scripts stored, dbeaver scripts folder" headline="DBeaver Documentation | Script Management" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Saving Scripts](#saving-scripts)
- [Loading Scripts](#loading-scripts)
- [Renaming Scripts](#renaming-scripts)
- [Reverting Changes](#reverting-changes)
- [Changing default scripts directory](#changing-default-scripts-directory)
- [Adding external directory](#adding-external-directory)
- [SQL Console](#sql-console)
  - [Read data in SQL console](#read-data-in-sql-console)
  - [Save your scripts](#save-your-scripts)
- [Exporting and importing scripts](#exporting-and-importing-scripts)
<!-- END doctoc -->


## Saving Scripts
You can save scripts to a predefined space in the currently active project or somewhere in the file system.

To save a script to the current project space, just press <kbd>Ctrl+S</kbd> or right-click the script and click **Save** on the context menu:

![](images/ug/Save-Script.png)

You can find the script saved this way in the [Project Explorer](Project-Explorer) view in the **Scripts** folder.

To save a script to the file system, right-click the script, click **File -> Export SQL script** on the context menu and then select the folder in the file system.
You can also click **SQL Editor -> Export SQL script** on the main menu:

![](images/ug/Save-script-to-file.png)

Unsaved data is highlighted in color on the left side of the editor, in addition to having an asterisk in the name of the script.

![](images/ug/Script-changes.png)

## Loading Scripts
To load a script stored in the file system to the SQL Editor, press <kbd>CTRL+SHIFT+O</kbd>, or click **SQL Editor -> Import SQL script** on the main menu, or right-click the script panel and click **File -> Import SQL script** on the context menu:

![](images/ug/Load-script.png)

## Renaming Scripts
To rename a script, right-click anywhere in the script panel, click **File -> Rename SQL Script** on the context menu or press <kbd>CTRL+F2</kbd>:

![](images/ug/Rename-script.png)

Then enter the new name in the Rename SQL script dialog box and click **OK**:

![](images/ug/Rename-script-dialog.png)

## Reverting Changes
If you want to revert all changes made to the current SQL script and return it to its initial state (reload from disk), right-click anywhere in the script panel and click **File -> Revert** on the context menu. 

## Changing default scripts directory
By default all of the scripts are saved to a "Scripts" folder located in your project inside the workspace directory. This can be changed by clicking the **Configure** button in [Project Explorer](Project-Explorer) view. There you can click on a folder's name an pick any other folder inside the Project.  
  
 
![](images/ug/Configure-button-in-project-explorer.png)
  
![scripts](https://user-images.githubusercontent.com/49681450/234314001-d3965c2c-30c1-4e0d-a3d1-763242273f9c.png)

## Adding external directory
You can also link an external directory to your project to either save your scripts into it, or to access scripts that were created outside of DBeaver.  
To link an External directory right-click anywhere in the Project Explorer and pick **Create -> Link Folder**. There you can link any directory on your drive to a project. This will allow you to open any externally created scripts through Project explorer and to set this folder as default to save new scripts into.

## SQL Console

SQL console lets you run queries without creating a script. It has no associated `.sql` file, so closing the console
discards its contents.

### Read data in SQL console

To open a SQL console, use **Read data in SQL console** in the [Database Navigator](Database-Navigator). It generates
and runs a `SELECT` statement for the selected object automatically.

![](images/ug/Read-data-in-SQL-Console.png)

1. In the **Database Navigator**, right-click the database object you want to query.
2. Select **Read data in SQL console**.
3. A **SQL console** opens and runs the query.

### Save your scripts

- Right-click the editor and select **Save**.
- Use the toolbar: **File -> Save** / **File -> Save As**.
- Press <kbd>Ctrl+S</kbd>.

> Saving converts the **SQL console** into a **SQL editor**.

## Exporting and importing scripts

Transfer scripts between environments using the built-in import and export tools.

1. Go to **File** -> **Import** (to import) or **Export** (to export)
2. In the opened window, select **DBeaver**, then choose **Scripts**
3. In the next step:

    - for importing, select the location that contains the exported scripts, then click **Finish**
    - for exporting, choose where to save the scripts, then click **Finish**

4. If prompted, restart DBeaver to apply the imported scripts.

> **Tip**: Exporting and importing items is helpful for sharing or backing up configurations without [migrating the
> entire workspace](Workspace-Location#migrating-workspace).