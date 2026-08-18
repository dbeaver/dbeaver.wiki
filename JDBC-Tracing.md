<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->

In some cases, custom JDBC drivers work incorrectly in DBeaver - they show the wrong metadata like table columns, constraints or foreign keys.  
It usually happens because the driver is not compliant with the JDBC API specification and DBeaver cannot correctly interpret the metadata provided by the driver.

To understand what is going on inside the driver, you can enable JDBC tracing:

1. Find `dbeaver.ini` file.

   > **Tip**: Detailed instructions on finding `dbeaver.ini` are available
   > in [our article](Configuration-files-in-DBeaver#how-to-locate-the-dbeaver-ini).

2. Add line `-Ddbeaver.jdbc.trace=true` in the end of `dbeaver.ini`.
3. Restart DBeaver.
4. Connect to your database and browse the metadata in the Connections/object editors.
5. In DBeaver [Workspace](Workspace-Location) go to `.metadata` folder.
6. File `jdbc-api-trace.log` contains all JDBC API invocations and all queries with results.

Analyzing contents of `jdbc-api-trace.log` you can understand what is wrong with the metadata. Attach the piece of the trace file in the GitHub ticket if you think that something is wrong on DBeaver's side.

WARNING: disable JDBC tracing in your regular work. Enable it only for debugging. The trace generation decreases application performance and may produce huge log files.