<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [How to import connections](#how-to-import-connections)
  - [DataGrip and JetBrains IDE](#datagrip-and-jetbrains-ide)
  - [Custom connections format](#custom-connections-format)
<!-- END doctoc -->


DBeaver provides the capability to import your connection settings from several commercial tools, making it easy to
switch whether you are working simultaneously with multiple tools or planning a full move to DBeaver.

This feature allows you to migrate all necessary database connections, saving time and eliminating the need to manually
recreate each connection.

> **Note**: Secure data, such as SSH keys and passwords, are not imported automatically for security reasons. You
> will need to enter this information manually in DBeaver after the import process.

You can import connection settings from the following tools:

- DBVisualizer
- MySQL Workbench
- DataGrip and JetBrains IDE
- Navicat
- Oracle SQL Developer
- pgAdmin 4
- SQL Squirrel
- Toad

> **Note**: Import functionality from DBVisualizer is supported only for versions up to version 7. Versions newer are
> not currently supported for import.

## How to import connections

To import your database connections from the tools above into DBeaver, follow these steps:

1. Go to **File -> Import**.
2. Select the **Third Party Configuration** tab.
3. Choose the tool from which you want to import your connections.
4. Follow the specific steps provided for each tool to complete the import process.

![](images/import-connections-wizard.png)

### DataGrip and JetBrains IDE

When importing from DataGrip or a JetBrains IDE, DBeaver offers two input modes:

- **Project folder** - select a JetBrains project folder and DBeaver reads the connection settings from it.
- **Paste configuration** - paste connection content copied from DataGrip or IntelliJ IDEA directly. DBeaver detects the
  connections and lets you import them without locating any files. For more information,
  see [Where are the data source connection details stored](https://youtrack.jetbrains.com/projects/IDEA/issues/IDEA-386572/Where-are-the-Data-Source-connection-details-stored).

    > **Example**:
    > 
    > ```xml
    > #DataSourceSettings#
    > #LocalDataSource: example@127.0.0.1
    > #BEGIN#
    > <data-source source="LOCAL" name="example@127.0.0.1" uuid="...">
    >   <database-info dbms="MYSQL" version="8.2.0"/>
    >   <driver-ref>mysql.8</driver-ref>
    >   <jdbc-url>jdbc:mysql://127.0.0.1:3306</jdbc-url>
    >   <user-name>example</user-name>
    > </data-source>
    > #END#
    > ```

    You can paste multiple `<data-source>` blocks at once - DBeaver will detect all of them and let you select which ones to import.

### Custom connections format

If you need to import connections from `CSV`/`XML` format, follow these steps:

1. In the list of tools, select **Custom**.
2. A window will open where you can select the required database driver.
3. In the following window, choose the input type (`XML`/`CSV`), specify the path to the file, and select the encoding
   from the dropdown menu.
4. Click the **Finish** button to complete the import process.