<!-- frontmatter client=Desktop title="Change the current user password" description="Change the current database user's password and update the saved connection credentials." keywords="dbeaver change password, database user password, expired password" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported databases](#supported-databases)
- [Change the password](#change-the-password)
- [Change an expired password](#change-an-expired-password)
<!-- END doctoc -->


Change the password for the database user associated with an active connection. DBeaver sends the change to the
database and can then update the password stored in the connection settings.

> **Note**: The command is available when you have permission to edit the project data source, the driver supports password changes,
> and a username is set for the connection.

## Supported databases

- CockroachDB
- Exasol
- [Greenplum](Database-driver-Greenplum)
- [MySQL](Database-driver-MySQL)
- [Netezza](Database-driver-Netezza) ![](images/commercial.png 'Available only in PRO')
- [Oracle](Oracle)
- [PostgreSQL](Database-driver-PostgreSQL)
- [Redshift](Database-driver-Amazon-Redshift) ![](images/commercial.png 'Available only in PRO')
- SAP HANA
- [Snowflake](Snowflake) ![](images/commercial.png 'Available only in PRO')
- [SQL Server](Database-driver-Microsoft-SQL-Server)
- Vertica

## Change the password

1. Connect to the database.
2. In [**Connections**](Database-Navigator), right-click the connection and select **Security** -> **Change user password**.

    ![](images/ug/Connection-Security-Change.png)

3. Enter the new password in **New Password**, and enter it again in **Verify Password**.

    ![](images/ug/Change-User-Password-Dialog.png)

4. Select **OK**. The database validates and changes the password.
5. When DBeaver asks whether to change the password in the connection settings, select **Yes** to save the new
   password with the connection. Select **No** to leave the saved connection credentials unchanged.

## Change an expired password

DBeaver can prompt you to replace an expired password while connecting to these databases:

- [DB2](Database-driver-IBM-Db2)
- [MySQL](Database-driver-MySQL)
- [Oracle](Oracle)
- SAP HANA

Enter and verify the new password when the password change dialog opens. After the database accepts it, DBeaver
updates the connection credentials and continues connecting.