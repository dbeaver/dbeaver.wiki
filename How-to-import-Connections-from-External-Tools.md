<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [How to import connections](#how-to-import-connections)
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

### Custom connections format

If you need to import connections from `CSV`/`XML` format, follow these steps:

1. In the list of tools, select **Custom**.
2. A window will open where you can select the required database driver.
3. In the following window, choose the input type (`XML`/`CSV`), specify the path to the file, and select the encoding
   from the dropdown menu.
4. Click the **Finish** button to complete the import process.