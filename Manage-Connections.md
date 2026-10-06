<!-- frontmatter client=Desktop title="Configure a connection" description="Manage saved connections, edit and test connection settings, and connect, disconnect, and reconnect database connections in DBeaver." keywords="dbeaver configure connection, manage connections, edit connection, reconnect database" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Edit a connection](#edit-a-connection)
- [Apply changed settings by reconnecting](#apply-changed-settings-by-reconnecting)
- [Control connections](#control-connections)
  - [Connect to a database](#connect-to-a-database)
  - [Disconnect from a database](#disconnect-from-a-database)
  - [Disconnect all connections](#disconnect-all-connections)
  - [Invalidate and reconnect a stale session](#invalidate-and-reconnect-a-stale-session)
- [Manage saved connections](#manage-saved-connections)
  - [Rename a connection](#rename-a-connection)
  - [Copy a connection](#copy-a-connection)
  - [Delete a connection](#delete-a-connection)
  - [Organize connections in folders](#organize-connections-in-folders)
<!-- END doctoc -->


This article describes how to update saved connection settings, manage connection state, and organize saved connections.

## Edit a connection

1. Right-click the connection in [**Connections**](Database-Navigator) and select **Edit connection**.

    ![](images/ug/edit-a-connection.png)

2. Update the required [connection settings](Create-Connection#connection-settings-reference).
3. Select **Test Connection** to verify the updated configuration.
4. Select **OK** to save the changes, or **Cancel** to discard them.

> **Note**: If an active connection's saved settings change, reconnect to apply the new settings to the active session.

<div></div>

> **Tip**: You can change the current database user's password. [Learn more](Change-current-user-password).

## Apply changed settings by reconnecting

Reconnect after saving changed settings for an active connection.

1. Edit an active connection and save the changed settings.
2. When DBeaver asks whether to reconnect, choose to reconnect and apply the new settings.

> **Note**: If the connection has an open transaction, choose whether to commit, roll it back, or cancel before
> reconnecting. For information on transaction handling, see [Auto and manual commit modes](Auto-and-Manual-Commit-Modes).

## Control connections

### Connect to a database

1. Select a connection in [**Connections**](Database-Navigator).
2. Choose **Connect** (![](images/ug/DB-icon-connect.png)) from the [toolbar](Application-Window-Overview#toolbar).
   
    Alternatively, choose **Connect** from the **Database** menu or the connection's context menu.

### Disconnect from a database

1. Select an active connection in [**Connections**](Database-Navigator).
2. Choose **Disconnect** (![](images/ug/DB-icon-disconnect.png)) from the [toolbar](Application-Window-Overview#toolbar).
   
    Alternatively, choose **Disconnect** from the **Database** menu or the connection's context menu.

> **Note**: If the connection has an active transaction, choose whether to commit, roll it back, or cancel the action. For
> information on transaction handling, see [Auto and manual commit modes](Auto-and-Manual-Commit-Modes).

### Disconnect all connections

1. Open the **Database** menu.
2. Select **Disconnect All**.

### Invalidate and reconnect a stale session

Use **Invalidate/Reconnect** to replace a stale session without changing the saved connection configuration. This action is
different from reconnecting after changing settings.

1. Select the active connection in [**Connections**](Database-Navigator).
2. Choose **Invalidate/Reconnect** (![](images/ug/Invalidate-Reconnect.png)) from the
   [toolbar](Application-Window-Overview#toolbar).
   
    Alternatively, choose **Invalidate/Reconnect** from the **Database** menu or the connection's context menu.

## Manage saved connections

### Rename a connection

1. In **Connections**, right-click the connection and choose **Rename**.
   Alternatively, select the connection and press <kbd>F2</kbd> on Windows/Linux or macOS.
2. Enter the new name and complete the dialog.

### Copy a connection

1. In **Connections**, right-click the connection and choose **Copy**.
2. Select the destination folder or node, right-click it, and choose **Paste**.

### Delete a connection

1. In **Connections**, right-click the connection and choose **Delete**.
2. Confirm the deletion by choosing **Yes**, or choose **Cancel** to keep the connection.

> For information on connection actions, see [Connections](Database-Navigator).

### Organize connections in folders

1. In **Connections**, right-click the location where you want the folder and choose **Create -> New Folder**.
   Alternatively, use <kbd>Alt+Insert</kbd> on Windows/Linux or <kbd>⌘+N</kbd> on macOS to open the creation choices, then select **New Folder**.
2. Drag connections into the folder.
3. To create a subfolder, right-click an existing folder and choose **Create -> New Folder**, then drag connections into the new subfolder.

> For information on organizing connections in folders, see [Connections](Database-Navigator#group-database-objects-in-folders).