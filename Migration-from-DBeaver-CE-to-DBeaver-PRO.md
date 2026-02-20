<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Migration process](#migration-process)
  - [Data and settings migration](#data-and-settings-migration)
    - [Workspace migration](#workspace-migration)
    - [Specific data migration](#specific-data-migration)
<!-- END doctoc -->


Migration does not require manual data conversion. Commercial editions reuse the existing workspace, connections, and
user configuration. License activation is the only required additional step.

## Migration process

> **Important**: Do not uninstall Community Edition before installing the commercial edition.
> Uninstalling may remove the existing workspace.
>
> If you need to remove Community Edition, [copy the workspace](#workspace-migration) to a safe location first.

1. Obtain a commercial license. You can purchase a license or request a trial on the DBeaver website.
2. Download the commercial edition that matches your license from [https://dbeaver.com/download/](https://dbeaver.com/download/)
3. [Install](Installation) DBeaver

    > To reuse your existing workspace automatically, start the commercial edition with the
    > same [workspace location](Workspace-Location) as Community Edition. If you used the default workspace location,
    no additional steps are required. If you used a custom workspace, select the same folder on startup.

4. [Activate](How-to-Import-License#first-time-activation-on-startup) a valid license.

### Data and settings migration

DBeaver commercial editions automatically reuse the existing workspace. All migration operations described
below are optional and apply only if you want to move data between installations or machines.

#### Workspace migration

To migrate everything at once, including preferences, projects, scripts, diagrams, and other workspace data, copy the
entire workspace folder and place it in the corresponding location on the target machine.

> For details, see the [Workspace migration](Workspace-Location#migrating-workspace).

#### Specific data migration

If you don’t need to move the entire workspace, you can migrate individual data types instead:

- [Projects](Projects#exporting-and-importing-projects)
- [Scripts](Script-Management#exporting-and-importing-scripts)
- [Preferences](Admin-Manage-Preferences#exporting-and-importing-preferences)