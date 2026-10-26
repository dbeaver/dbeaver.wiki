<!-- frontmatter client=Desktop title="Create a connection" description="Create and test a database connection in DBeaver." keywords="dbeaver create connection, database connection" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Create a connection](#create-a-connection)
  - [Preconfigure connections](#preconfigure-connections)
- [Connection settings reference](#connection-settings-reference)
  - [Main settings](#main-settings)
  - [Network settings](#network-settings)
  - [Connection details](#connection-details)
  - [Driver properties](#driver-properties)
<!-- END doctoc -->


Create a database connection from the **Connections** view.

A database connection in DBeaver is a saved configuration that links the application to a database. It includes
a driver, main connection fields such as the host, port, and database name, authentication settings, and optional network
configuration.

> For information on configuring and managing an existing connection, see [Configure connection](Manage-Connections).

## Create a connection

1. Select the **New Connection Wizard** button ![](images/icons/new-connection-icon.png) in the [toolbar](Application-Window-Overview#toolbar) or the [Connections](Database-Navigator) view toolbar.

    Alternatively, on Windows/Linux or macOS, press <kbd>Ctrl+Shift+N</kbd>.

2. Select a driver.

    Browse the database sections or use **Search** to find a database or driver. Search also finds specific drivers nested
    under a database entry. You can also sort the list by **Title** or **Score**. Select **Next**.

    ![](images/ug/Wizard-select-connection.png)

    > For information on managing drivers, see [Driver manager](Driver-Manager).
   
3. (Optional) If an additional driver-selection page opens, select the appropriate driver, and
   then select **Next**.

    ![](images/ug/Wizard-select-driver.png)

4. On the connection configuration page, enter the main connection and authentication
   [settings](#connection-settings-reference).
5. Optionally configure advanced settings.
6. If needed, select the target project for the connection.
7. Select **Test Connection**, and then select **Finish**.

After you save the connection, it appears in the **Connections** tree.

<!-- PRO versions: [LE, EE, UE] start -->
<!--

### Create a connection with AI

1. Enable [Tools and MCP](AI-Tools-and-MCP#enable-ai-tools-and-mcp)
2. Open [AI Chat](AI-chat).
3. Enter a request in natural language, such as `connect to a PostgreSQL database at host 1213, database name stage`.
   The AI assistant opens the **New Connection** wizard and pre-fills the driver, host, port, and database settings.
4. Review the pre-filled settings, test the connection and save it.


-->
<!-- PRO versions: [LE, EE, UE] end -->

### Preconfigure connections

Define connection settings in `data-sources.json` to preconfigure connections instead of creating each one manually.

> For information on configuring connections in `data-sources.json`, see [Data sources JSON reference](Data-Sources-Json-Reference).

## Connection settings reference

Use the connection dialog to configure the fields and options for new and saved connections. The available settings
depend on the selected driver.

### Main settings

The **Main** tab contains the primary connection and authentication fields.

![](images/ug/create-connection-main.png)

| Field                     | Description                         |
|---------------------------|-------------------------------------|
| **Host**                  | Address of the database server      |
| **Port**                  | Port used by the connection         |
| **Database name**         | Database to connect to              |
| **Username and password** | Credentials used for authentication |

> Embedded drivers can use a database path instead of host and port fields. Authentication options depend on the driver.

> For information on authentication methods, see:
> 
> - [Database username/password](Authentication-Database-Native)
> - [Password from shell command](Password-from-Shell-Command)
> - [DBeaver profile](Authentication-DBeaver-profile)
> - [Microsoft Entra ID](Authentication-Microsoft-Entra-ID)
> - [Kerberos](Kerberos-Authentication)

### Network settings

Configure network options in the connection dialog.

![](images/ug/network/ssh/ssh-configuration-select-ssh.png)

> For information on network settings, see [Network configuration](Network-configuration).

<!-- PRO versions: [LE, EE, UE] start -->
<!--

#### Secret providers

External secret managers provide connection credentials at runtime. For information, see [Secret providers](Secret-Providers).


-->
<!-- PRO versions: [LE, EE, UE] end -->

### Connection details

Click the **Connection details** button to open the **General** settings, which contain connection details and links to
additional configuration options.

![](images/ug/Connection-details.png)

| Setting                                | Description                                                                                                                                                                                                                                         |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Connection name**                    | Identifies the connection. You can use variables in the SQL Editor, connection parameters, and driver properties. For information on variables, see [SQL Editor](SQL-Editor)                                                                     |
| **Connection type**                    | Classifies the connection as **Development**, **Test**, or **Production**. **Development** is selected by default. For information on connection types, see [Connection types](Connection-Types)                                                 |
| **Description**                        | Stores a description for the connection                                                                                                                                                                                                             |
| **Connections view**                   | Selects the simple or advanced view in **Connections**. For information, see [Simple and advanced view](Database-Navigator#simple-and-advanced-view)                                                                                             |
| **Connection folder**                  | Places the connection in a folder. For information, see [Group database objects in folders](Database-Navigator#group-database-objects-in-folders)                                                                                                |
| **Security**                           | Restricts read-only access, data editing, structural changes, script execution, and imports. For information, see [Managing security restrictions for a database connection](Managing-security-restrictions-for-database-connection)             |
| **Filters**                            | Includes or excludes visible objects by name patterns. Filters can have a local or global scope. For information, see [Configure filters](Configure-Filters)                                                                                     |
| **Virtual model**                      | Defines virtual constraints and foreign keys, column transformers, and row colorings. For information, see [Virtual keys](Virtual-Keys)                                                                                                          |
| **Connection initialization settings** | Configures auto-commit, transaction isolation, the default database or schema, keep-alive and idle timeout, and bootstrap SQL. For information, see [Configure connection initialization settings](Configure-Connection-Initialization-Settings) |
| **Shell commands**                     | Runs commands before or after connecting or disconnecting. You can configure timing, the working directory, and wait or process handling. For information, see [Working with shell commands in DBeaver](Working-with-Shell-Commands-in-DBeaver)  |

> **Tip**: You can configure separate connections for metadata reads and SQL editors. For information,
> see [Separate connections](Separate-Connections).

### Driver properties

Each driver provides additional properties. Use driver properties to configure driver-specific settings.

![](images/ug/create-connection-driver-properties.png)

> For information on driver-specific settings, see [Database drivers](Database-drivers).