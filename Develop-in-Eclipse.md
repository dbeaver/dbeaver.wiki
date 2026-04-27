<!-- frontmatter client=Desktop -->
<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Opening workspace in Eclipse](#opening-workspace-in-eclipse)
- [Running and Debugging in Eclipse](#running-and-debugging-in-eclipse)
- [Sources structure](#sources-structure)
- [Notes](#notes)
  - [Include Plugins in the Debug Info](#include-plugins-in-the-debug-info)
<!-- END doctoc -->


DBeaver is an [Eclipse RCP](https://wiki.eclipse.org/Rich_Client_Platform) application. It consists of a set of Eclipse plugins, features, and products.

## Opening workspace in Eclipse

You will need to set up Eclipse IDE for RCP and RAP Developers. The current default Eclipse version is `2025-06` (Actual version is specified in Maven property `eclipse-version` in the dbeaver-common repository). As the
build may fail on older and newer versions, you will need to install a few additional Eclipse plugins which DBeaver
depends on (and which are not included in the standard Eclipse distribution):

1. Install third-party dependencies from DBeaver P2 repository:
  - Open the menu **Help -> Install New Software**.
  - Copy `https://repo.dbeaver.net/p2/ce/latest` into the "Work with" field and press Enter.
  - Check all plugins and finish the installation process
2. Restart Eclipse.
3. Clone repositories:
  - `git clone https://github.com/dbeaver/dbeaver.git`.
  - `git clone https://github.com/dbeaver/dbeaver-common.git`.
  - `git clone https://github.com/dbeaver/dbeaver-jdbc-libsql`.
4. Open project in cloned `dbeaver` repo with **File -> Open Project from File System**
5. You may need to execute **Maven -> Update project** from context menu to sync all dependencies

## Running and Debugging in Eclipse

1. Locate file `product/community/DBeaver.product` and open it (double-click)
2. Click `Launch an Eclipse application in Debug mode`.

## Sources structure
- `docs` - some documentations (mostly outdated)
- `features` - feature descriptors. Does not contain any source code. Used to structurize the product plugins/dependencies.
- `bundles` - very base plugins (like utils)
- `plugins` - main sources location
  - `org.jkiss.dbeaver.model` - model API and base classes. Does not contain any UI dependencies, just a pure data model.
  - `org.jkiss.dbeaver.core` - main DBeaver module. Most of the base UI classes are here.
  - `org.jkiss.dbeaver.ui.app.standalone` - a relatively small module which configures standalone DBeaver application.
  - `org.jkiss.dbeaver.ui.app.eclipse` - the main Eclipse plugin. Adds some extra menus/views to the standard Eclipse IDE.
  - `org.jkiss.dbeaver.ext.*` - DBeaver extensions
- `product` - the final products (standalone and Eclipse plugin) configuration.

## Notes

The instructions above cover the Community Edition version.

### Include Plugins in the Debug Info

Sometimes, your plugins may depend on other plugins that are not included in the `DBeaver.product.launch` file. You can
verify this in **Debug Configurations -> Plug-ins** tab by clicking the **Validate Plug-ins** button. If dependency problems
appear in the dialogue, you can use the **Select Required** button. This action sometimes resolves all dependency issues.

![](images/development/eclipse/debug-plugins-resolve.png)

Alternatively, you can manually add the necessary dependencies. A small tip: If you have added a new plugin and are
confident it should work, but do not see the changes after the project build, it might be because the plugin is not
marked in the `Plug-ins` tab.

![](images/development/eclipse/debug-plugins-add.png)