<!-- frontmatter client=Desktop description="Automate DBeaver license management for enterprise environments. Import licenses via command line, config files, or predefined locations." keywords="dbeaver license" -->
<!-- META products: [LE, EE, UE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.
<!-- START doctoc -->
#### Table of contents
- [Place the license file in predefined locations](#place-the-license-file-in-predefined-locations)
- [Pass the license file via command line](#pass-the-license-file-via-command-line)
  - [Command line option](#command-line-option)
  - [Configuration file option](#configuration-file-option)
<!-- END doctoc -->

You can automate the license management process in DBeaver, which is especially useful in multi-user or
enterprise environments.

## Place the license file in predefined locations

1. [Install](Installation) DBeaver
2. Save your license text to a file named either `.dbeaver-%PRODUCT_PREFIX%-license.dat` or `.dbeaver-%PRODUCT_PREFIX%-license.txt`

    | Product name                                | Prefix |
    |---------------------------------------------|--------|
    | DBeaver [Lite](Lite-Edition)             | le     |
    | DBeaver [Enterprise](Enterprise-Edition) | ee     |
    | DBeaver [Ultimate](Ultimate-Edition)     | ue     |

3. Copy the license file to one of the following locations, depending on your operating system:

    - Windows:

        - `%HOMEPATH%\`
        - `%APPDATA%\DBeaverData\workspace6\.metadata\`

    - macOS:

        - `~/` (user home)
        - `~/Library/DBeaverData/workspace6/.metadata/`

    - Linux:

        - `~/` (user home)
        - `$XDG_DATA_HOME/DBeaverData/workspace6/.metadata/`

4. Launch DBeaver from the Start Menu or your preferred shortcut.

> **Tip**: Using predefined locations allows DBeaver to detect and import the license automatically on startup.

## Pass the license file via command line

You can pass the license path directly through the command line or the configuration file.

### Command line option

Add the parameter `-license <license-path>` to the DBeaver launch command or shortcut.  

>**Example**:
> 
> ```bash
> dbeaver -license "C:\licenses\dbeaver-ee-license.dat"
> ```

For a full list of available CLI parameters, see the [Command line](Command-Line) reference.

### Configuration file option

You can specify the path to the license file in your `dbeaver.ini`. Place `-license` before `-vmargs`, and keep the parameter
and path on separate lines:

```
-license
C:\licenses\DB-443MSZTO-FJIU.txt
```

> **Tip**: For details on locating `dbeaver.ini`, see
> [Configuration files in DBeaver](Configuration-files-in-DBeaver#how-to-locate-the-dbeaver-ini).