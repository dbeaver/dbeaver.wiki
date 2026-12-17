<!-- frontmatter client=Desktop description="How to install DBeaver: run the installer on Windows/macOS or use package managers on Linux. Includes OpenJDK—no Java license needed." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Windows and MacOS installer](#windows-and-macos-installer)
  - [Windows silent install](#windows-silent-install)
- [ZIP archive](#zip-archive)
- [Debian Package](#debian-package)
- [RPM Package](#rpm-package)
- [Snap package](#snap-package)
- [Eclipse plugin](#eclipse-plugin)
- [Update DBeaver](#update-dbeaver)
  - [Automatic updates](#automatic-updates)
  - [Manual updates](#manual-updates)
- [Activate license](#activate-license)
- [Initial configuration](#initial-configuration)
<!-- END doctoc -->



The installation process depends on the distribution type and your operating system.

DBeaver supports the following operating systems:

- **Microsoft Windows**: Windows 10 or later versions.
- **Windows Server**: Windows Server 2016 or later versions.
- **macOS**: macOS 11 or later versions.
- **Linux**: Most modern distributions.

> Download DBeaver from [dbeaver.com](https://dbeaver.com/download/).

## Windows and MacOS installer

The installer distribution is the recommended method for installing DBeaver on Windows and MacOS. It includes all
necessary dependencies. Additionally, the installer automatically upgrades DBeaver to the new version if a previous
version is already installed. To install DBeaver, run the installer executable and follow the on-screen instructions.

> **Note**:
> 
> - The installer can add Microsoft Defender Antivirus exclusions for the installation directory and the workspace plugin directory.
> - The included JDK is accessible only to DBeaver.
> - DBeaver includes OpenJDK, which is an open-source version of Java. This means you do not need to purchase a separate
    Java license to use DBeaver.

### Windows silent install

Silent mode installs DBeaver without any user interaction. It's useful when you need to deploy it on multiple machines
at once.

> For the full list of parameters and return codes, see [Windows silent install](Windows-Silent-Install).

## ZIP archive

To install DBeaver manually without using an installer:

1. Extract the contents of the archive.
   > **Note**:
   > 
   > - Do not unzip the archive over a previous version of DBeaver. If you already have any version of DBeaver extracted
       in the same location, remove it before unzipping the new version.
   > - All configurations, scripts, and other necessary data are stored in a separate location (usually in the user's
       home directory), so uninstalling the program does not affect them.

2. Run the **dbeaver** executable.

## Debian Package

To install DBeaver using a Debian package:

1. Run `sudo dpkg -i dbeaver-<version>.deb`.  
2. Execute `dbeaver &`.  

## RPM Package

To install DBeaver using an RPM package:

1. Run `sudo rpm -ivh dbeaver-<version>.rpm`.  
2. Execute `dbeaver &`.  

> **Note**: To upgrade DBeaver to a newer version, use the `-Uvh` parameter. For
> instance: `sudo rpm -Uvh dbeaver-<version>.rpm`.
<!-- PRO versions: [CE] start -->
## Snap package

To install the `dbeaver-ce` snap package:

```snap install dbeaver-ce --stable```

> For information on connecting snap interfaces and known issues, see [Snap installation](Snap-installation).
<!-- PRO versions: [CE] end -->

## Eclipse plugin

You can also install DBeaver as a plugin in Eclipse-based IDEs. For information on installation methods,
see [Install DBeaver as an Eclipse plugin](Install-DBeaver-as-an-Eclipse-Plugin).

## Update DBeaver

### Automatic updates

Periodically, DBeaver automatically checks for new versions. When a new version is available, the **Update**
widget appears in the main toolbar.

### Manual updates

To check for updates manually, select **Help -> Check For Update ...**. When a new version is available, the **Update**
widget appears in the main toolbar.

On Windows and macOS, select **Update** in the widget to download and install the new version. On Linux, select
**Update** to open the download page. To view the release notes before updating, open the widget menu and select
**Release notes**.

> **Note**: On Windows and macOS, DBeaver closes during the update to prevent data loss.

## Activate license

After installation, activate DBeaver to use commercial features:

- [Standard license](How-to-Import-License)
- [Microsoft Store](Microsoft-Store-License)

## Initial configuration

After installation and license activation, start DBeaver and complete the [initial configuration](Product-Configuration).
