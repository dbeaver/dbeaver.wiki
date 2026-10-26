<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Manage connection types](#manage-connection-types)
  - [Change connection type](#change-connection-type)
  - [Create connection type](#create-connection-type)
  - [Edit connection type](#edit-connection-type)
  - [Delete connection type](#delete-connection-type)
  - [Default connection types](#default-connection-types)
    - [Comparison of default types](#comparison-of-default-types)
  - [Connection types preferences](#connection-types-preferences)
<!-- END doctoc -->


Connection types control how DBeaver behaves when working with a database. They help define environment-specific behavior, such as:

- transaction commit mode
- SQL execution confirmation
- automatic cleanup of idle transactions and connections
- background color for easy environment recognition

You can assign a connection type when creating or editing a connection. You can also define your own types with custom
settings and colors. Connection type colors appear in the [Connections](Database-Navigator), all related
editors and tabs.

![](images/ug/Colored_connections.png)

> **Important**: Connection types define the **default behavior** for all connections that use them.  
> In particular, the transaction commit mode is inherited from the connection type unless you explicitly override it in
> [connection types preferences](#connection-types-preferences).

## Manage connection types

New connections use the **Development** type by default. You can switch to another default type, or create your own with
custom settings.

> Learn more about [default connection types](#default-connection-types).

### Change connection type

1. In the [Connections](Database-Navigator) or **Projects** view, select a connection
2. Open the connection properties by pressing <kbd>F4</kbd> or by right-clicking the connection and selecting **Edit
   connection** from the context menu
3. In the left pane, choose **General**
4. You'll find the **Connection type** field among the settings:

    ![](images/ug/Connection-Properties-General.png)

5. To confirm the change, click **OK**.

### Create connection type

1. Navigate to **Window -> Preferences -> Connections -> Connections types**

    ![](images/ug/Properties-for-connection-types_window.png)

2. Click the **New** button (![](images/icons/new-connection-type.png)) to add a connection type
3. Configure the [preferences](#connection-types-preferences) for the new type
4. Click **Apply** to save your changes, or **Apply and Close** to save and exit. Use **Restore Defaults** to undo all edits.

### Edit connection type

1. Open the **connection properties** (<kbd>F4</kbd> or right-click the connection and select **Edit connection**)
2. On the **General** page, click **Edit** next to the **Connection type** field
3. Select a connection type and update its [preferences](#connection-types-preferences)
4. Click **Apply** or **Apply and Close** to save changes. Use **Restore Defaults** to reset the type.

### Delete connection type

1. Open the **connection properties** (<kbd>F4</kbd> or right-click the connection and select **Edit connection**)
2. On the **General** page, click **Edit** next to the **Connection type** field
3. Select the connection type you want to remove, then click the **Delete** button (![](images/icons/delete-connection-type-button.png))
4. In the confirmation dialog, click **Yes** to delete or **No** to cancel
5. Click **Apply** or **Apply and Close** to save your changes.

### Default connection types

DBeaver includes three built-in connection types:

- **Development** – for local use
- **Test** – for staging environments
- **Production** – for live databases

You can change the type assigned to a connection or [create](#create-connection-type) new types,
and [edit](#edit-connection-type) or [delete](#delete-connection-type) existing ones.

> **Tip**: Use connection types to clearly separate environments and avoid mistakes in production.

#### Comparison of default types

| Setting                      | **Development**           | **Test**                 | **Production**           |
|------------------------------|---------------------------|--------------------------|--------------------------|
| **Autocommit**               | On                        | On                       | Off                      |
| **Confirm SQL execution**    | Off                       | Off                      | On                       |
| **Confirm data change**      | Off                       | On                       | On                       |
| **Smart commit mode**        | Off                       | Off                      | Off                      |
| **Return to auto-commit**    | On                        | On                       | Off                      |
| **Auto-close transactions**  | On                        | On                       | On                       |
| **Idle transaction timeout** | 1800 seconds (30 minutes) | 900 seconds (15 minutes) | 600 seconds (10 minutes) |
| **Auto-close connections**   | On                        | On                       | On                       |
| **Idle connection timeout**  | 14400 seconds (4 hours)   | 7200 seconds (2 hours)   | 3600 seconds (1 hour)    |
| **Background color**         | White                     | Olive green              | Brick red                |

> If **Confirm SQL execution** is enabled for a connection type, DBeaver will ask for confirmation before running
> transactional queries like `INSERT`, `UPDATE`, or `DELETE`.
> 
> ![](images/ug/Confirm-query-execution-dialog.png)

> For information on managing other connection confirmations, see [Configurable confirmations](Configure-Confirmations).

### Connection types preferences

To configure connection type preferences:

1. Navigate to **Window -> Preferences -> Connections -> Connections types**
2. Select a connection type from the list or [create a new one](#create-connection-type)
3. Adjust the settings as needed

| Setting                         | Description                                                                                                                    |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| **Identifier**                  | Unique ID for the type (used internally)                                                                                       |
| **Name**                        | Display name shown in the UI                                                                                                   |
| **Description**                 | Short explanation of what this connection type is for                                                                          |
| **Color**                       | Visual indicator used to highlight connections of this type                                                                    |
| **Confirm SQL execution**       | Show a confirmation dialog before running `INSERT`, `UPDATE`, or `DELETE` queries                                              |
| **Confirm data changes**        | Ask for confirmation before saving changes to the database                                                                     |
| **Auto-commit by default**      | Enable autocommit mode as the default behavior. [Learn more](Auto-and-Manual-Commit-Modes#auto-commit-mode)                 |
| **Smart commit mode**           | Start transactions automatically for data-changing statements. [Learn more](Auto-and-Manual-Commit-Modes#smart-commit-mode) |
| **Return to auto-commit**       | Re-enable autocommit after commit or rollback (only with smart commit)                                                         |
| **End idle transactions (sec)** | Roll back and close transactions after being idle for the specified time                                                       |
| **Close idle connection (sec)** | Disconnect after inactivity. Set to `0` to disable automatic disconnection                                                     |

> **Tip**: For embedded databases, **Close idle connection** is always ignored - they stay connected indefinitely.