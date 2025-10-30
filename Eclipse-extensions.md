<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Install process](#install-process)
- [Extensions](#extensions)
<!-- END doctoc -->


Built on Eclipse, DBeaver lets you install additional extensions (plugins), including those developed specifically for
DBeaver.

## Install process

> **Tip**: You can also install Eclipse extensions from the command line using the built-in p2 Director Application.  
> For details, see [Install Eclipse extensions from the command line](Command-Line#install-eclipse-extensions).

1. Open `Help -> Install New Software`
2. Choose the extension from the dropdown or paste the extension P2 repository URL into the **Work with** field and
   press <kbd>Enter</kbd>

    ![](images/choose-the-extension.png)

3. Select the extensions you want to install

    ![](images/darkest-dark-extension.png)

4. Click **Next -> Finish**, then restart DBeaver

> **Important**: Installation may fail if DBeaver is in a write-protected folder (like `Program Files`, `/Applications`,
> or `/usr/`). Run DBeaver from a writable folder or as Administrator/root.

## Extensions

You can extend DBeaver with official and third-party Eclipse plugins. Some popular options:

| Extension                   | Description                                                                                                     | Download link                                                                             |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| **Office integration**      | Export data in Office formats (`XLS`/`XLSX`). Works with MS Office, LibreOffice, OpenOffice, and macOS Numbers. | [Office](https://marketplace.eclipse.org/content/dbeaver-office-integration)              |
| **SQL debugger**            | Adds SQL debugging support for PostgreSQL. [Learn more](PGDebugger)                                          | [PGDebugger](https://marketplace.eclipse.org/content/dbeaver-sql-debugger)                |
| **Git integration**         | Adds Git version control integration. [Learn more](Project-team-work)                                        | [GIT support](https://marketplace.eclipse.org/content/dbeaver-git-support)                |
| **Darkest Dark theme**      | Popular dark theme for Eclipse/DBeaver.                                                                         | [Darkest Dark theme](https://marketplace.eclipse.org/content/darkest-dark-theme-devstyle) |
| **Eclipse Color Theme**     | Alternative theme set.                                                                                          | [Eclipse Color Theme](https://marketplace.eclipse.org/content/eclipse-color-theme)        |
| **Subversion (SVN)**        | Version control integration.                                                                                    | [Subclipse](https://marketplace.eclipse.org/content/subclipse)                            |
| **Embedded Shell**          | Run shell commands directly from DBeaver.                                                                       | [EasyShell](https://marketplace.eclipse.org/content/easyshell)                            |
| **Editor vertical indents** | Adds vertical indent lines in editors.                                                                          | [Indent Guide](https://marketplace.eclipse.org/content/indent-guide)                      |
| **CodeTogether**            | Collaborative coding and IDE sharing.                                                                           | [CodeTogether](https://marketplace.eclipse.org/content/codetogether-cloud)                |