<!-- frontmatter client=Desktop description="Liquibase support in DBeaver: create and manage changelogs, use Schema Compare to track, manage, and apply database changes." -->
<!-- META products: [EE, UE, TE] -->
> **Note**: This feature is available in [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Supported Databases](#supported-databases)
- [Steps to add a Liquibase Pro key](#steps-to-add-a-liquibase-pro-key)
- [Add Liquibase Pro key via the UI](#add-liquibase-pro-key-via-the-ui)
- [Enable PRO objects in schema compare](#enable-pro-objects-in-schema-compare)
- [Object types being compared by LiquibasePRO](#object-types-being-compared-by-liquibasepro)
- [Additional Resources](#additional-resources)
<!-- END doctoc -->

DBeaver integrates with Liquibase, an open-source tool that helps you track, manage, and apply database changes.

With DBeaver's Liquibase support, you can efficiently manage your database changes. You can create and manage Liquibase
[changelogs](Schema-compare#liquibase-changelog-generation) directly in DBeaver, making tracking and applying database changes easier. With the [Liquibase PRO key](Schema-compare#using-schema-compare-with-liquibase-pro-key), you can also
use DBeaver's [Schema Compare](Schema-compare) feature for an enhanced comparison of database schemas.

## Supported Databases

Liquibase works with a variety of databases. The specific databases that DBeaver supports are listed in
the [Schema Compare](Schema-compare#databases-supporting-schema-comparison) article.

## Steps to add a Liquibase Pro key

1. Locate your `dbeaver.ini` file. For help finding `dbeaver.ini`,
   see [our article](Configuration-files-in-DBeaver#how-to-locate-the-dbeaver-ini).

2. Edit the file:
    - Find the `-vmargs` command.
    - Add a new line after it:
      ```  
      -Dliquibase.license.key=yourKey  
      ```  
      Example: `-Dliquibase.license.key=ABwwGgQU...`

3. Restart DBeaver.

4. Open DBeaver, then open the **Schema Compare** tool. The key will be verified automatically.

> **Note**: If you add the key in both `dbeaver.ini` and through the Import Key dialog, the `.ini` file key takes
> priority.

## Add Liquibase Pro key via the UI

You can also add the key directly in the UI:

1. Go to **Preferences** > **Editors** > **Schema Compare**.
2. Use the **Import Liquibase Pro Key** button to open the import key dialog.

![Schema compare import button](images/ug/tools/schema_compare/schema_compare_import_LB_key_button.png)

- **Paste** the key manually in the **Liquibase Key** field.
- Use **Load** to import the key from a file.
- Click **Check Key State** to verify the key. Results appear in the **Messages** field.

![Invalid key state](images/ug/tools/schema_compare/schema_compare_import_LB_dialog_invalid_state.png)  
![Valid key state](images/ug/tools/schema_compare/schema_compare_import_LB_dialog_valid_state.png)

## Enable PRO objects in schema compare

If the license key is valid, the **Object types** dialog includes Pro objects.

> **Tip**: If Pro objects don’t appear in the changelog, check the logs. The key might be invalid or expired.

![](images/ug/tools/schema_compare/schema_compare_settings_PRO_types.png)

## Object types being compared by LiquibasePRO

- Check Constraints
- Procedures
- Functions
- Triggers
- Synonyms (Oracle)
- Package with the body (Oracle)

## Additional Resources

For more information on Liquibase, refer to these resources:

- [How Liquibase Works](https://www.liquibase.com/how-liquibase-works)
- [Fundamentals of Liquibase](https://medium.com/@sahanats11/fundamentals-of-liquibase-9be58bc124a6)
- [Core Liquibase Usage Concepts](https://www.liquibase.org/get-started/core-usage)
- [Liquibase Quickstart](https://www.liquibase.org/get-started/quickstart)
- [Evolving Your Database Schema Safely with Liquibase](https://www.baeldung.com/liquibase-refactor-schema-of-java-app)