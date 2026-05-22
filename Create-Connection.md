<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Creating a new database connection](#creating-a-new-database-connection)
  - [Use the New Connection Wizard](#use-the-new-connection-wizard)
  - [Use the Menu Bar](#use-the-menu-bar)
  - [Use the Database Navigator](#use-the-database-navigator)
  - [Connection states overview](#connection-states-overview)
  - [Tips](#tips)
- [Connection management](#connection-management)
- [Configuring Connection Settings](#configuring-connection-settings)
  - [Additional Settings](#additional-settings)
  - [Testing and Finalizing the Connection](#testing-and-finalizing-the-connection)
- [Advanced Settings](#advanced-settings)
  - [Network Settings](#network-settings)
  - [Connection Details](#connection-details)
- [Driver Properties](#driver-properties)
<!-- END doctoc -->


## Creating a new database connection

DBeaver provides a wizard that guides you through the steps to create a connection. To create a connection, do
one of the following:

### Use the New Connection Wizard

- Click the **New Connection Wizard** button ![](images/ug/new-connection-wizard-button.png) in the [**Toolbar**](Application-Window-Overview#toolbar) or in
  the [**Database Navigator**](Database-Navigator) view toolbar.

![](images/ug/Wizard-select-connection.png)

> **Tip**: You can start creating a connection through AI with a short request in AI chat. See [View and editor actions](View-and-Editor-Actions) for supported commands.

To quickly find the needed driver for your database connection, you can:

- Type a hint in the text field above the list of drivers.
- Browse the database sections to find the required database.
- Search for a section using the **Search** field.
- Sort the options by **Title/Score**.

After selecting the required driver, click **Next**.

### Use the Menu Bar

- Click **Database** -> **New Database Connection** in the menu bar.
- Press <kbd>Ctrl+N</kbd> -> **DBeaver**. Then, in the wizard, click **Database connection** and then
  click **Next**.
- Click **File** -> **New** -> **DBeaver** and then, in the wizard, click **Database connection** and then
  click **Next**.

### Use the Database Navigator

- Right-click in the **Database Navigator** window area and select **Create** -> **Connection**.

### Connection states overview

Database connections in DBeaver might have the following states, each represented by a unique icon:

| Icon                                     | Description                                                                    |
|------------------------------------------|--------------------------------------------------------------------------------|
| ![](images/ug/PostgreSQL-icon.png)       | Indicates a non-active connection.                                             |
| ![](images/ug/DB-icon-not-connected.png) | Shows that network settings (like SSH tunnel) are specified but not connected. |
| ![](images/ug/DB-icon-connected.png)     | Marks a successfully established connection.                                   |
| ![](images/ug/Connection-error-icon.png) | Reflects a connection error.                                                   |

### Tips

* If you cannot find a driver for your database, then probably there is no suitable driver, and you need to create one.
Please see the [Driver manager](Driver-Manager) article.
* Within the **New Connection Wizard**, you can select the [project](Projects-View) where the database
will be saved.
* For additional details on handling multiple connections with MFA authentication,
see [Disable multiple connections opening for MFA authentication](Separate-Connections).
* DBeaver supports database connections over IPv6, leveraging its Java-based architecture. 
  * For insights into DBeaver's Java-based implementation, refer
    to the [Building from Sources](https://github.com/dbeaver/dbeaver/wiki/Build-from-sources) guide.
  * For more details on IPv6 support in Java, consult
    the [Java IPv6 Guide](https://docs.oracle.com/javase/8/docs/technotes/guides/net/ipv6_guide/).

> **Important**: DBeaver includes OpenJDK, which is an open-source version of Java. This means you do not need to
> purchase a separate Java license to use DBeaver.

## Connection management

In DBeaver, connections are managed within the **Database Navigator** and **Projects** views. Here, you can:

- **Edit Connections**: Refine connection details ([Editing Connections](Edit-Connection)).
- **Rename/Delete**: Manage connections via context menu ([Database Navigator](Database-Navigator)).
- **Connect/Disconnect**: Engage or disengage database connections ([Connect to Database](#creating-a-new-database-connection) | [Disconnect from Database](Disconnect-from-Database)).

## Configuring Connection Settings

In the Connection Settings screen, on the **Main** tab, you need to set all primary connection settings. Here's what you
typically need to configure:

![](images/database/postgresql/postgre-connection-main.png)

| Setting                   | Description                                                                                                                                                                                                                                                                                        |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Host**                  | The address of the database server.                                                                                                                                                                                                                                                                |
| **Port**                  | The port number for the connection.                                                                                                                                                                                                                                                                |
| **Database Name**         | The name of the specific database you want to connect to.                                                                                                                                                                                                                                          |
| **Username and Password** | The credentials required for authentication. This falls under the Authentication section, where different databases may use various types of authorizations. Common types include [username/password](Authentication-Database-Native) and [DBeaver Profile](Authentication-DBeaver-profile). |

However, the number and type of connection properties are very dependent on the driver. For example, embedded drivers 
(such as SQLite, Derby Embedded, HSQLDB, H2 Embedded), unlike remote ones, require only the path to the database. For
more detailed information about the settings specific to each driver, you can refer to the driver documentation articles
available in the DBeaver documentation.

### Additional Settings

If necessary, you can specify advanced settings. See the [Advanced Settings](#advanced-settings) section below for more details.

### Testing and Finalizing the Connection

- **Test the Connection**: Click **Test Connection** to verify if the connection works.
- **Finish**: Click **Finish**. The connection appears in the connections tree in the **Database Navigator**.

By following these instructions, you can configure and establish a connection to your desired database within DBeaver.

## Advanced Settings

The Advanced Settings tab in the connection configuration process provides additional options to fine-tune your
connection. Here's what you can configure:

### Network Settings

| Setting                          | Description                                                                                                          |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **SSH Tunnel**                   | Configure an [SSH tunnel](SSH-Configuration) if your database requires a secure connection.                       |
| **SOCKS Proxy**                  | [Set up a SOCKS proxy](Proxy-configuration) if you need to route the connection through a specific proxy server.  |
| **SSL Configuration**            | Enable and [configure SSL](SSL-Configuration) if your connection requires encryption.                             |
| **Kubernetes** ![](images/commercial.png 'Available only in PRO') | [Configure Kubernetes](Kubernetes-configuration) settings if your database is hosted within a Kubernetes cluster. |
| **AWS SSM** ![](images/commercial.png 'Available only in PRO')    | [Configure AWS SSM](AWS-SSM-Configuration).                                                                       |

<!-- PRO versions: [LE, EE, UE] start -->
<!--

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

-->
<!-- PRO versions: [LE, EE, UE] end -->

### Connection Details

![](images/ug/Connection-details.png)

| Setting                                | Description                                                                                                                                                                                                                                                                                                    |
|----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Connection name**                    | Assign a specific name to the connection for easier identification. You can use variables in [SQL Editor](SQL-Editor), all connection parameters and in the driver properties.                                                                                                                              |
| **Connection type**                    | Use [connection types](Connection-Types) to reflect environments like **Development**, **Test**, or **Production**. **Development** is the default type for new connections. You can also create your own with custom behavior and colors.                                                                  |
| **Descriptions**                       | Add descriptions for your connection for better understanding.                                                                                                                                                                                                                                                 |
| **Navigator view**                     | Customize the [navigator view settings](Database-Navigator#simple-and-advanced-view).                                                                                                                                                                                                                       |
| **Connection folder**                  | [Organize](Database-Navigator#group-database-objects-in-folders) your connections by placing them in specific folders.                                                                                                                                                                                      |
| **Security**                           | Control what the connection is allowed to do. You can make the connection read-only, restrict data edits, block structural changes, disable script execution, and prevent data imports. Useful for production and shared environments. [Learn more](Managing-security-restrictions-for-database-connection) |
| **Filters**                            | Limit which database objects are visible. You can include or exclude schemas, tables, views, or other objects using name patterns. Filters can be local to one object or global for all objects of the same type. [Learn more](Configure-Filters)                                                           |
| **Virtual Model Editor**               | Reset virtual model settings, including:<br/> - All virtual constraints and foreign keys.<br/> - All column transformers.<br/> - All table row colorings. [Learn more](Virtual-Keys)                                                                                                                        |
| **Connection initialization settings** | Define session-level behavior applied on every connect. You can set auto-commit mode, transaction isolation level, default database and schema, keep-alive and idle timeout values, and bootstrap SQL queries. [Learn more](Configure-Connection-Initialization-Settings)                                   |
| **Shell commands**                     | Automate external actions on connection events. You can run shell commands before or after connect or disconnect, configure execution timing, working directory, wait time, and process handling. [Learn more](Working-with-Shell-Commands-in-DBeaver)                                                      |

## Driver Properties

Each driver has its own set of additional properties. Refer to the driver documentation to get information about
available properties and their values. Understanding and configuring these properties can help you optimize the
connection according to the specific requirements and behavior of the database driver you are using.

![](images/ug/Driver-properties.png)
