<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Auto-Commit Mode](#auto-commit-mode)
- [Manual Commit Mode](#manual-commit-mode)
- [Smart Commit Mode](#smart-commit-mode)
- [Transaction Isolation Level](#transaction-isolation-level)
<!-- END doctoc -->


DBeaver supports two modes for committing changes to the database:

- **Auto-commit** transfers all changes that you make immediately to the database.
- **Manual commit** requires your confirmation before committing a change to the database or rolling it back.

Though available in many cases, the two modes are actionable only in [SQL Editor](SQL-Editor). See the next sections for details of using the modes.

To switch between the modes, use the mode selection button that appears in one of the two views: ![](images/ug/Auto-commit-button.png) or ![](images/ug/Manual-commit-button.png).

## Auto-Commit Mode
Auto-commit mode is the default one for the Development and Test connection types, see [Connection Types](Connection-Types). Auto-commit mode is on if you can see the auto-commit view of the mode selection button (![](images/ug/Auto-commit-button.png)) in the application toolbar. If you see the manual commit view (![](images/ug/Manual-commit-button.png)), then in order to switch to auto-commit mode, click the mode selection button – it changes to auto-commit. At the same time, this disables the two manual commit buttons in the toolbar: **Commit** and **Rollback** – these are available only in manual commit mode.

The statistics field next to the mode selection button always shows **Auto** in auto-commit mode: ![](images/ug/Auto-statements.png).

Clicking the statistics field opens the [Transaction Log](Transaction-Log).

## Manual Commit Mode
Manual commit is intended to protect your database from inadvertent changes and that is why it is the default mode for Production connection type, see [Connection Types](Connection-Types).

Manual commit mode is on if you can see the Manual commit view of the mode selection button (![](images/ug/Manual-commit-button.png)) in the application toolbar. If you see the auto-commit view (![](images/ug/Auto-commit-button.png)), then in order to switch to manual commit mode, click the auto-commit button – it changes to manual commit. At the same time, this enables the two manual commit buttons in the toolbar: **Commit** (![](images/ug/Commit-button.png)) and **Rollback** (![](images/ug/Rollback-button.png)).

In manual commit mode, when you execute SQL statements (<kbd>Ctrl+Enter</kbd>), the number of database modifying statements that pend commitment to the database appears in the statistics field next to the mode selection button: ![](images/ug/Pending-transactions-button.png).

If you hover your mouse over the field, you can see the statistics of your SQL statements:

![](images/ug/Statements-statistics.png)

To commit statements to the database, click the **Commit** button in the toolbar. To discard them, click **Rollback**.

If no modifying statements have been made, the statistics field shows **None**: ![](images/ug/None-statements.png)
 
Clicking the statistics field opens the [Transaction Log](Transaction-Log).

## Smart Commit Mode

When smart commit is enabled and you are in auto-commit mode, which allows DBeaver to monitor your activity.  
When you try to execute any data modifying query (UPDATE, INSERT, DELETE, UPSERT, MERGE, etc) DBeaver will switch to manual commit mode before executing your query. Also if you edit any table data and save your changes - DBeaver will also switch to manual mode before the actual data modification.

If the option "Return to auto-commit on transaction end" is on, then DBeaver will switch back to auto-commit mode once you have executed Commit or Rollback command (using the main toolbar or the main menu actions).

Smart commit mode is very useful if you work mostly in the read-only mode. It does not lock tables when you perform SELECT queries. The transaction will only be started when you start to modify your data.

## Transaction Isolation Level
For both, Auto and Manual commit modes, you can select the transaction isolation level. To do so, click the arrow next to the mode icon and then click the required option in the dropdown list:

![](images/ug/Transaction-isolation-level.png)