<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Configuration files](#configuration-files)
- [dbeaver.ini](#dbeaver.ini)
  - [How to Locate the dbeaver ini](#how-to-locate-the-dbeaver-ini)
- [Other configuration files](#other-configuration-files)
  - [Location of the other configuration files](#location-of-the-other-configuration-files)
- [Driver files](#driver-files)
  - [Bundled drivers](#bundled-drivers)
  - [Maven-downloaded drivers](#maven-downloaded-drivers)
<!-- END doctoc -->


DBeaver utilizes several configuration files to tailor the application to user needs. These files include:

- `dbeaver.ini`
- `data-sources.json`
- `tasks.json`

## Configuration files

Each of the listed files serves a specific purpose, from storing data sources and tasks to overall application settings.


## dbeaver.ini

Through modifications to `dbeaver.ini`, you can apply licenses, manage drivers, enhance security, adjust user interface
settings, and more.

| Configuration                                                              | Description                                                                                        | 
|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [License Management](License-Administration)                            | Configure Enterprise Edition with a specific license.                                       |
| [Driver Management](Admin-Manage-Drivers)                               | Manage and automate the provisioning of database drivers.                                          |
| [Administrative Preference Restrictions](Admin-Preference-Restrictions) | Implement restrictions to enhance application security and control over available functionalities. |
| [AI-Smart Assistance](AI-Smart-Assistance)                              | Control the AI-Smart Assistance feature, including the option to disable it.                       |
| [Command-Line Parameters](Command-Line)                                 | Customize DBeaver startup and operational parameters through the command line.                     |
| [JDBC Tracing](JDBC-Tracing)                                            | Enable tracing for JDBC operations to diagnose and troubleshoot issues.                            |

> **Tip**: DBeaver also utilizes preference files to further customize and optimize the user experience. These
> preference files allow users to fine-tune the application settings and behaviors according to their specific
> needs.<br>
> For detailed information, refer to the [Admin manage preferences](Admin-Manage-Preferences) article.

### How to Locate the dbeaver ini

The `dbeaver.ini` file's location varies depending on the operating system and the method of installation. As a general
rule, you can find `dbeaver.ini` in the directory where DBeaver is installed. For macOS, specifically, it is located in
the `Contents/Eclipse` subfolder of the application.

Here are the common locations based on the operating system and installation method:

| Operating System | Location of `dbeaver.ini`                                                                         |
|------------------|---------------------------------------------------------------------------------------------------|
| **macOS**        | `./Applications/[DBeaver Edition].app/Contents/Eclipse/dbeaver.ini`                               |
| **Linux**        | `/usr/share/dbeaver-[edition]/dbeaver.ini` for installations via `.deb`, `.rpm`, or PPA packages. |
| **Windows**      | `C:\Program Files\[DBeaver Edition]\dbeaver.ini` for a default installation.                      |

> Replace `[DBeaver Edition]` with your specific installation, such as `Dbeaver` for Community
> Edition, `DBeaverLite` for Lite Edition, `DBeaverEE` for Enterprise Edition, and `DBeaverUltimate` for
> Ultimate Edition.

## Other configuration files

The `data-sources.json` and `tasks.json` configuration files in DBeaver serve crucial roles, particularly when it comes
to the portability of database connections and tasks configurations across different DBeaver installations.

| Configuration file  | Capabilities                                                                                                                                                                                                                                                                                                                                                             |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `data-sources.json` | The value of `data-sources.json` lies in its ability to facilitate the migration of database connections from one DBeaver installation to another. This is particularly useful when moving to a new workstation, setting up a team member with the same database connections, or ensuring consistency across different environments for testing or development purposes. |
| `tasks.json`        | This file stores the configuration for various tasks, such as SQL scripts execution, data transfer operations, and other automated tasks. Similar to `data-sources.json`, `tasks.json` allows for the easy migration of configured tasks from one DBeaver instance to another.                                                                                           |

### Location of the other configuration files

The location of `data-sources.json` and `tasks.json` files is consistent across all operating systems, relative to the
DBeaver workspace:

- **data-sources.json**: `./workspace6/General/.dbeaver/data-sources.json`
- **tasks.json**: `./workspace6/General/.dbeaver/tasks.json`

> **Tip**: Detailed instructions on finding your workspace are available in [Workspace Location](Workspace-Location)
> article.

## Driver files

DBeaver stores driver `.jar` files in two locations depending on how the driver was installed:

> **Tip**: To find the exact path for a specific driver, open **Database -> Driver Manager**, select the driver, click 
> **Edit -> Libraries tab**, then double-click the `.jar` file.

### Bundled drivers

| OS            | Path                                                            |
|---------------|-----------------------------------------------------------------|
| **Windows**   | `C:\Program Files\[DBeaver Edition]\drivers\`                   |
| **macOS**     | `/Applications/[DBeaver Edition].app/Contents/Eclipse/drivers/` |
| **Linux**     | `/usr/share/dbeaver-[edition]/drivers/`                         |

### Maven-downloaded drivers

| OS            | Path                                                      |
|---------------|-----------------------------------------------------------|
| **Windows**   | `%APPDATA%\DBeaverData\drivers\maven\maven-central\`      |
| **macOS**     | `~/Library/DBeaverData/drivers/maven/maven-central/`      |
| **Linux**     | `$XDG_DATA_HOME/DBeaverData/drivers/maven/maven-central/` |

> **Tip**: For information on workspace location, see [Workspace Location](Workspace-Location).
