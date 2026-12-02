<!-- frontmatter client=Desktop description="Configure DBeaver after installation: choose the language, appearance, optional features, and usage statistics settings." keywords="DBeaver Easy Config, DBeaver initial configuration, DBeaver first launch" -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Complete the initial configuration](#complete-the-initial-configuration)
- [Change product configuration](#change-product-configuration)
- [Configure settings as an administrator](#configure-settings-as-an-administrator)
<!-- END doctoc -->


The Product Configuration wizard opens when you start DBeaver for the first time. Use it to choose the settings
you need to start working with DBeaver.

![](images/product-configuration.png)

## Complete the initial configuration

Review the following settings in the wizard:

- **Language**: Select the language for the DBeaver interface. Restart DBeaver to apply the change.
  For more information, see [Interface language](UI-Language).
- **Appearance**: Select a theme and choose how much database structure the Connections tree shows. **Simplified**
  shows schemas and tables. **Full** shows the complete database structure. Select **Custom** to choose the objects
  yourself. Restart DBeaver to apply a theme change. For more information, see [User interface themes](User-Interface-Themes)
  and [Simple and advanced view](Simple-and-Advanced-View).
- **Features**: Enable optional tools that you need for your work. Depending on your edition and installed extensions,
  the wizard can include the following features:

    - [AI integration](AI-Smart-Assistance).
    - [Cloud integration](Cloud-Explorer).
    - [Commercial drivers (CData)](CData-Drivers).
    - [Database dashboards](Dashboards).
    - [Git version control](Project-team-work).
    - [Procedure debugger](PGDebugger).
    - [Tableau integration](Tableau-integration-in-DBeaver).

- **Data collection**: Choose whether to share anonymous usage statistics. Shared statistics include information about
  your operating system, locale, features, interface actions, and database types. They do not include personal
  information, connection settings, query text, or database contents. For more information,
  see [Statistics collection](Statistics-Collection).
- **Final steps**: Select the optional actions available for your installation, such as creating
  the [sample database](Sample-Database) or showing the Tip of the day.

Select **Apply** to save the settings and start using DBeaver.

## Change product configuration

1. Open **Window -> Preferences -> General -> Product Configuration**.
2. Select or clear the feature checkboxes. Disabled features hide their actions and preference pages.
3. Select **Apply** to save feature changes, or **Cancel** to discard unapplied feature changes.

Feature changes take effect after restarting DBeaver. When you save changes that require a restart, DBeaver prompts you
to restart.

To change other setup settings, such as language and appearance, open the Product Configuration wizard by selecting
**Open Product Configuration...** on the preference page. Select **Apply** to save all wizard settings, or **Cancel**
to discard wizard changes.

> **Tip**: You can also open the Product Configuration wizard from **Help -> Show Product Configuration...**.

## Configure settings as an administrator

Administrators can set organization-wide defaults before users start DBeaver.

- Set shared preferences, such as the default navigator view, interface language, and SQL Editor behavior, in
  the [preference files](Admin-Manage-Preferences).
- Provide database connections in the workspace before deployment. For details,
  see [Manage predefined connections](Admin-Manage-Connections).
- Restrict actions such as data export, data editing, SQL execution, or saving credentials when required. For details,
  see [Admin preference restrictions](Admin-Preference-Restrictions).

> Use preference files and policy restrictions when a setting must be consistent for all users.