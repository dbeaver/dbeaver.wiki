<!-- frontmatter client=Desktop description="Learn how to use DBeaver Projects to manage your database projects. Group connections, scripts, and files for efficient database development." keywords="dbeaver projects, database projects" headline="DBeaver Docs | Projects View – Organize Database Projects" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Project Structure](#project-structure)
- [Toolbar and View Menu](#toolbar-and-view-menu)
  - [View Menu items](#view-menu-items)
  - [Context Menu](#context-menu)
    - [Special Actions](#special-actions)
<!-- END doctoc -->


You might need to classify and group database connections into projects. Projects store objects related not to a
particular database but to all database connections. These are usually files stored on the file system.

The Projects view displays all projects created in the system and provides tools to manage them. To open the Projects
view, on the **Window** menu, click **Projects**.

![](images/ug/Projects-view.png)

For information on how to change the view layout, please see
the [Application Window Overview](Application-Window-Overview) article.

## Project Structure

Projects in the system are displayed in a tree format and all have the same high-level structure:

| Section         | Description                                                                                                                                    |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Connections** | Repeat the content of the Connections view for this project. Perform the same actions over the objects of the databases as in the Connections. |
| **Bookmarks**   | Contains [bookmarks](Bookmarks) – shortcuts to database objects.                                                                            |
| **Diagrams**    | Contains [Diagrams](ER-Diagrams) that you can drag-and-drop here from other folders.                                                        |
| **Scripts**     | Contains [scripts](SQL-Editor) that you can drag-and-drop here from other folders.                                                          |

## Toolbar and View Menu

The toolbar is integrated into the title bar at the top of the window and contains buttons that mirror items in the view
menu.

If DataDam project sharing is available and encryption keys are imported, the toolbar offers **Sync all DataDam projects**
![](images/icons/datadam-sync-all-projects.png) and, when automatic sync is off, **Import from DataDam**
![](images/icons/datadam-import-project.png). For steps, see [Shared projects](Shared-Projects).

### View Menu items

To open the view menu, click the **View Menu** button ![View Menu Icon](images/icons/view-menu-button.png) located in the
upper-right corner of the window. The view menu contains the following items:

| Icon                                            | Item                    | Description                                                                                                                                     |
|-------------------------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/icons/create-project-icon.png)          | Create Project          | Opens the Project Create wizard.                                                                                                                |
| ![](images/icons/create-project-from-git-button.png) | Create Project from Git | Opens the Import Projects from Git wizard. Learn more about Git Team work in our [article](Project-team-work)                                |
| ![](images/icons/refresh.png)        | Refresh Projects        | Refreshes the projects tree to display changes caused by creating, modifying or deleting projects.                                               |
| ![](images/icons/collapse-all-icon.png)            | Collapse All            | Collapses the tree to the root level.                                                                                                           |
| ![](images/icons/link-with-editor-icon.png)        | Link with editor        | Highlights the object in the tree that has its editor open <br/> **Note**: Button enabled when at least one editor is open, otherwise disabled. |
| ![](images/icons/configure-icon.png)             | Preferences             | Opens the Preferences window, allowing you to adjust resource locations settings specific to the Projects view.                                 |

### Context Menu

Right-click an object in the tree to access its context menu. For objects under the **Connections** node, see
the [Connections](Database-Navigator) documentation. Context menus for other nodes offer basic functionalities
such as copy-pasting, renaming, and deleting objects, as well as property management and folder creation.

#### Special Actions

* **Set Active Project**: Makes the selected project root node active and visible in the Connections.
* **Link File** and **Link Folder**: Create links to files and folders within the file system.
* **Show Resource in Explorer**: Opens the project's directory in the user's file system.
* **Restore from Local History...**: Opens the **Restore from Local History** window where you can select a file and its
  version (if multiple versions exist) for restoration.

For more details on project management, consult the [Projects](Projects) article.