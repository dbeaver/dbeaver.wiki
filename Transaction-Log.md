<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [View transaction log](#view-transaction-log)
- [Transaction states](#transaction-states)
<!-- END doctoc -->


Transaction Log shows all transactions executed during the current DBeaver session. It helps you track
data-changing queries, and review their execution status.

## View transaction log

To open the Transaction Log:

1. While working in the [SQL Editor](SQL-Editor) or [Data Editor](Data-Editor), click the **Transaction Log**
   button (![](images/icons/transaction-log-button.png)) in the [toolbar](Application-Window-Overview#toolbar), or click
   the statistics field to the left of it
2. The Transaction Log window opens and displays transactions executed in the current session.

    ![](images/ug/Transaction-Log.png)

## Transaction states

The Transaction Log uses color indicators:

- no color - in progress or pending  
- green - committed: ![](images/ug/Transaction-status-green.png)  
- soft yellow - rolled back: ![](images/ug/Transaction-status-yellow.png)  
- red - execution failed: ![](images/ug/Transaction-status-red.png)  

> To see all previous transactions during the current session, select the **Show previous transactions** checkbox.
> 
> To see all queries including non-transactional ones, select the **Show all queries** checkbox.