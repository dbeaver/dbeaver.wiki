<!-- frontmatter client=Desktop description="How to install DBeaver: run the installer on Windows/macOS or use package managers on Linux. Includes OpenJDK—no Java license needed." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Windows and MacOS installer](#windows-and-macos-installer)
- [ZIP archive](#zip-archive)
- [Debian Package](#debian-package)
- [RPM Package](#rpm-package)
- [Automatic updates](#automatic-updates)
<!-- END doctoc -->



The installation process depends on the distribution type and your operating system.

DBeaver supports the following operating systems:

- **Microsoft Windows**: Windows 10 or later versions.
- **Windows Server**: Windows Server 2016 or later versions.
- **macOS**: macOS 11 or later versions.
- **Linux**: Most modern distributions.

For downloading the product, please visit the appropriate links below:

- [DBeaver PRO Products](https://dbeaver.com/download/).
- [DBeaver Community Edition](https://dbeaver.io/download/#requirements).

> If you're using DBeaver Ultimate Edition for AWS, installation is handled through AWS Marketplace. For information on
> deployment, see [Ultimate Edition for AWS](Ultimate-Edition-for-AWS#installation-and-access).

<div></div>

> You can also install DBeaver as a plugin in Eclipse-based IDEs:
> 
> - With **Eclipse Marketplace** - open the Eclipse Marketplace, search for [DBeaver](https://marketplace.eclipse.org/content/dbeaver), then drag the
    Install button into your Eclipse IDE. Follow the installation wizard to accept licenses and restart Eclipse.
> - With the **Install New Software** wizard - from the Eclipse main menu, select **Help -> Install New Software**,
    paste `https://dbeaver.com/update/ee/latest/` into the **Work with** field, and press **Enter**.

## Windows and MacOS installer

The installer distribution is the recommended method for installing DBeaver on Windows and MacOS. It includes all
necessary dependencies. Additionally, the installer automatically upgrades DBeaver to the new version if a previous
version is already installed. To install DBeaver, run the installer executable and follow the on-screen instructions.

> **Note**:
> 
> - The installer does not modify any system settings or the Java installation.
> - The included JDK is accessible only to DBeaver.
> - DBeaver includes OpenJDK, which is an open-source version of Java. This means you do not need to purchase a separate
    Java license to use DBeaver.

## ZIP archive

To install DBeaver manually without using an installer:

1. Extract the contents of the archive.
   > **Note**:
   > 
   > * Do not unzip the archive over a previous version of DBeaver. If you already have any version of DBeaver extracted
       in the same location, remove it before unzipping the new version.
   > * All configurations, scripts, and other necessary data are stored in a separate location (usually in the user's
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
## Automatic updates

This feature is available only on Windows and macOS.

Periodically, DBeaver automatically checks for new versions. If the check is not disabled and a new version is
available, it will prompt you to decide whether to upgrade. If you choose to upgrade, the installer will be downloaded
and launched automatically upon completion. 

> **Note**: DBeaver itself will be gracefully closed to avoid data loss.

<!-- PRO versions: [LE, EE, UE] start -->
<!--

## Activate license

After installation, [activate](How-to-Import-License#activate-license) DBeaver to use commercial features.  


-->
<!-- PRO versions: [LE, EE, UE] end -->
