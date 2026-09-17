<!-- frontmatter client=Desktop te_description="Run SQL scripts in DBeaver Team Edition through the database's native client, including Oracle SQL Plus." description="Run SQL scripts in DBeaver through the database's native client, including PostgreSQL, MySQL, and Oracle SQL Plus." keywords="dbeaver execute script, run sql script, native client, local client, sql plus, oracle" -->
<!-- META products: [CE, EE, UE, TE] -->
> **Note**: This feature is available in Community, [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Run a script through the native client](#run-a-script-through-the-native-client)
- [Run a script with Oracle SQL Plus](#run-a-script-with-oracle-sql-plus)
<!-- END doctoc -->

DBeaver can run a SQL script file directly through the database's native client.

Make sure the local client is installed and configured. If DBeaver can't find it, see
[Local Client Configuration](Local-Client-Configuration).

## Run a script through the native client

![](images/ug/tools/backup-restore/postgresql-execute-script-command-window.png)

1. Right-click the target database in the [Database Navigator](Database-Navigator).
2. Choose **Tools -> Execute script**.
3. Point to your SQL file and click **Start**.

DBeaver runs the script against the database and shows the output in the task log.

<!-- PRO versions: [UE] start -->
<!--

> **Tip**: In the file field, you can pick a file from a local directory or use the **Browser remote file system**
> button ![](images/icons/browser-remote-file-system-button.png) to select one from a remote file system.

-->
<!-- PRO versions: [UE] end -->

## Run a script with Oracle SQL Plus

For Oracle, DBeaver runs scripts through **SQL Plus**. Make sure SQL Plus is installed and configured for your
[Oracle](Oracle) connection.

1. In the [Database Navigator](Database-Navigator), select a schema in your Oracle database.
2. Right-click and choose **Tools -> Execute in SQL Plus**.
3. In the wizard, select the path to your script and click **Start**.

DBeaver supports several [SQL Plus commands](Client-Side-Scripting#oracle) for Oracle compatibility.

> **Example**:
> ```
> ACCEPT salary NUMBER FORMAT '000.0' DEFAULT '000.99'
> PROMPT 'Enter weekly salary '
> ```

<div></div>

> For more on configuring SQL Plus, see
> the [official Oracle documentation](https://docs.oracle.com/database/121/SQPUG/pt_one.htm#sthref33).