<!-- frontmatter client=Desktop description="How to reset your password for your database." keywords="dbeaver change password, dbeaver reset password" headline="DBeaver Documentation |  Change Your Password" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
  - [How to change the user password](#how-to-change-the-user-password)
- [Changing expired user password](#changing-expired-user-password)
<!-- END doctoc -->


DBeaver can change credentials for the current database user. 

## Supported databases

- Cockroach
- Exasol
- [Greenplum](Database-driver-Greenplum)  
- [MySQL](Database-driver-MySQL)
- [Netezza](Database-driver-Netezza) ![](images/commercial.png 'Available only in PRO')
- [Oracle](Oracle)
- [PostgreSQL](Database-driver-PostgreSQL)
- [Redshift](Database-driver-Amazon-Redshift) ![](images/commercial.png 'Available only in PRO')
- [Snowflake](Snowflake) ![](images/commercial.png 'Available only in PRO')
- [SQL Server](Database-driver-Microsoft-SQL-Server)
- Vertica

### How to change the user password

You can change the current user password in the Navigation Tree according to the instructions below:

1. Connect to the database.
2. Open the context menu by right-clicking on the connection in the Navigation tree.
3. Select a "Security" point and click on a "Change user password" point in a sub-menu.

    ![](images/ug/Connection-Security-Change.png)

4. When a new password input dialog opens, enter and confirm the new password.

    ![](images/ug/Change-User-Password-Dialog.png)

5. Confirm the password changes. (This dialog will not appear if the entered password is incorrect).

    ![](images/ug/Change-User-Password-Save-Settings.png)

## Changing expired user password

In DBeaver, you can change an expired password for the following databases:

- [DB2](Database-driver-IBM-Db2).
- [Netezza](Database-driver-Netezza)
- [Oracle](Oracle)
- [PostgreSQL](Database-driver-PostgreSQL)