<!-- frontmatter client=Desktop search.boost=2 -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Control the transaction mode](#control-the-transaction-mode)
  - [Manual commit mode](#manual-commit-mode)
    - [Executing statements](#executing-statements)
    - [Apply or discard changes](#apply-or-discard-changes)
    - [Pending transactions](#pending-transactions)
    - [Transaction log](#transaction-log)
  - [Auto-commit mode](#auto-commit-mode)
    - [Executing statements](#executing-statements)
    - [Smart commit mode](#smart-commit-mode)
    - [Transaction isolation level](#transaction-isolation-level)
  - [Default transaction mode](#default-transaction-mode)
- [Configure default transaction behavior](#configure-default-transaction-behavior)
  - [DDL changes visibility](#ddl-changes-visibility)
<!-- END doctoc -->


Transaction modes define how DBeaver manages database changes while you work with SQL. They control when
transactions are finalized and when changes become visible to other users.

DBeaver supports two transaction modes: **Auto-commit** and **Manual commit**.

- In **Manual commit** mode, data-changing statements remain in an open transaction. You decide when to finish it. Click
  **Commit** to apply all pending changes or **Rollback** to discard them.
- In **Auto-commit** mode, each statement is committed immediately after execution. Changes are saved automatically and
  can’t be rolled back.

## Control the transaction mode

You can control the transaction mode in two ways:

- **Switch the transaction mode manually**
- **Select the default transaction mode for the connection**

> **Important**: By default, the transaction mode depends on the selected [Connection type](Connection-Types):
> 
> - **Production** connections use **Manual commit**
> - **Development** and **Test** connections use **Auto-commit**

### Manual commit mode

To enable manual commit while working in the [SQL Editor](SQL-Editor) or [Data Editor](Data-Editor), click the **Manual commit**
button (![](images/icons/switch-to-manual-commit-mode-button.png)) on the [toolbar](Application-Window-Overview#toolbar).

> Use **Manual commit** when you want full control over applying changes.

#### Executing statements

When you run SQL statements, DBeaver tracks all data-modifying operations inside the current transaction.

| Indicator state                                                 | Meaning                            |
|-----------------------------------------------------------------|------------------------------------|
| ![](images/ug/transaction-mode/Pending-transactions-button.png) | Pending modifying statements exist |
| ![](images/ug/transaction-mode/None-statements.png)             | No pending changes                 |

#### Apply or discard changes

Use action buttons to choose what happens with current transaction:

| Action        | Button                                              | What it does                 |
|---------------|-----------------------------------------------------|------------------------------|
| **Commit**    | ![](images/icons/commit-button.png)   | Applies all pending changes  |
| **Rollback**  | ![](images/icons/rollback-button.png) | Discards all pending changes |

To review all active transactions before applying or discarding them, use **Pending transactions**.

#### Pending transactions

This window shows all active transactions for the current session, including those from multiple connections.

To open the [Pending transactions](Pending-Transactions), click the arrow next to the **Transaction Log**
button (![](images/icons/transaction-log-button.png)) in the toolbar and choose **Pending transactions**.

![](images/ug/Pending-transactions-window.png)

#### Transaction log

Use the **Transaction log** to review operations executed in the current session.

To open the [Transaction log](Transaction-Log) and review executed operations, click the **Transaction log**
button (![](images/icons/transaction-log-button.png)) in the toolbar.

![](images/ug/Transaction-Log.png)

> Alternatively, hover over the transaction indicator to see detailed statistics for executed statements:
> 
> ![](images/ug/transaction-mode/Statements-statistics.png)

### Auto-commit mode

> **Important**: Changes committed in **Auto-commit** mode applied immediately and can’t be rolled back.

To enable **Auto-commit** while working in the SQL Editor or Data Editor, click the **Auto-commit**
button (![](images/icons/switch-to-auto-commit-mode-button.png)) on the [toolbar](Application-Window-Overview#toolbar).

#### Executing statements

DBeaver commits each SQL statement automatically.

| Indicator state                                      | Meaning                    |
|------------------------------------------------------|----------------------------|
| ![](images/ug/transaction-mode/Auto-statements.png)  | Auto-commit mode is active |

#### Smart commit mode

Use Smart commit for safer **Auto-commit** behavior. Smart commit reduces the risk of accidental data changes while keeping
**Auto-commit** enabled.

When Smart commit is enabled and **Auto-commit** mode is active:

- `SELECT` queries run without starting a transaction
- When you execute a data-modifying statement (`UPDATE`, `INSERT`, `DELETE`, `UPSERT`, `MERGE`, etc), DBeaver
  switches to **Manual commit** before execution
- The same applies when you edit table data and save changes

> **Tip**: If **Return to Auto-commit on transaction end** is enabled in [connection types preferences](Connection-Types#connection-types-preferences), DBeaver
> switches back to **Auto-commit** mode after **Commit** or **Rollback**.

#### Transaction isolation level

You can set the transaction [isolation level](https://en.wikipedia.org/wiki/Isolation_(database_systems)) for both
**Auto-commit** and **Manual commit** modes.

Use the arrow next to the Transaction mode icon to select the required isolation level:

![](images/ug/transaction-mode/Transaction-isolation-level.png)

| Setting              | Description                                                                                              |
|----------------------|----------------------------------------------------------------------------------------------------------|
| **Read uncommitted** | Allows a transaction to read data that has not yet been committed by other transactions.                 |
| **Read committed**   | Ensures a transaction only reads data that has been committed at the time the transaction began.         |
| **Repeatable read**  | Guarantees if a row is read twice in the same transaction, the result will be the same.                  |
| **Serializable**     | Ensures transactions occur in a completely isolated fashion, equivalent to serial transaction execution. |

### Default transaction mode

To configure the default transaction mode:

1. Select the required connection in the [Connections](Database-Navigator), then open its context menu and
   choose **Edit Connection**
2. Go to **Connection settings -> [Initialization](Configure-Connection-Initialization-Settings)**

    ![](images/ug/transaction-mode/default-transaction-mode.png)

3. On the **Initialization** page, choose how the transaction mode is applied:

    - **Default**
    - **Auto-commit**
    - **Manual commit**

    > The **Default** option follows the **Auto-commit by default** setting defined in the Connection type. To edit
    it, [edit the connection type](Connection-Types#edit-connection-type).

## Configure default transaction behavior

To configure default transaction behavior:

1. Select the required connection in the [Connections](Database-Navigator)
2. Right-click the connection and choose **Edit Connection**
3. Open **Connection settings -> Initialization -> Transactions**.

![](images/ug/transaction-mode/transactions-properties.png)

| Setting                                                | Description                                                                                                                                               |
|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Smart commit mode**                                  | Enables safer **Auto-commit** behavior. Before executing a data-modifying statement, DBeaver switches to **Manual commit** mode.                 |
| **Return to auto-commit on transaction end**           | Switches back to **Auto-commit** after a transaction ends with **Commit** or **Rollback**. Works only with Smart commit mode enabled.                     |
| **Automatically end long idle transactions (seconds)** | Closes transactions after the specified idle time. No user activity is required before the transaction ends.                                              |
| **DDL changes visibility**                             | Controls when DDL changes become visible to other connections and when Navigator metadata can be safely refreshed. [Learn more](#ddl-changes-visibility)  |
| **Show transaction end notification**                  | Shows a notification when a transaction ends with commit or rollback.                                                                                     |

> If you want different default behavior across multiple connections, configure it using [Connection Types](Connection-Types#connection-types-preferences).

### DDL changes visibility

Use **DDL changes visibility** to control when successful DDL changes become visible outside the SQL Editor connection:

| Option                          | Description                                                                                  |
|---------------------------------|----------------------------------------------------------------------------------------------|
| **Detect from JDBC metadata**   | Use the database driver's transaction metadata to determine when DDL changes become visible  |
| **Immediately after execution** | Make DDL changes visible immediately after successful execution and reload affected metadata |
| **After transaction commit**    | Wait for **Commit** before making DDL changes visible and reloading affected metadata        |
| **Ignored inside transactions** | Do not reload metadata for DDL statements inside transactions                                |

When DDL metadata is reloaded before the transaction ends, DBeaver coordinates the reload with the transaction
state. If you select **Commit**, it keeps the refreshed metadata. If you select **Rollback**, it reloads the affected
scope to restore the metadata state. A savepoint rollback triggers the same correction for metadata refreshed since that
savepoint. Overlapping navigator refreshes are queued to prevent conflicting reloads.