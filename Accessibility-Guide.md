<!-- frontmatter client=Desktop description="A guide to using DBeaver features with a keyboard and screen reader, and without a mouse." keywords="dbeaver accessibilitity, dbeaver screen reader, dbeaver change font size" headline="DBeaver Documentation | Accessibility Guide" -->
<!-- META products: [CE, LE, EE, UE, TE] -->

DBeaver offers you the ability to use most of its features with a keyboard and screen readers. Here you will find a guidelines on how to use DBeaver without a mouse in some common cases.

> **Note**: DBeaver is tested primarily with standard Windows keyboard shortcuts for accessibility.

<!-- START doctoc -->
#### Table of contents
- [General](#general)
  - [Screen readers support](#screen-readers-support)
  - [Structure and navigation](#structure-and-navigation)
  - [Shortcuts](#shortcuts)
  - [Colors and fonts](#colors-and-fonts)
    - [Themes](#themes)
    - [Fonts](#fonts)
    - [Data Colorization](#data-colorization)
- [DBeaver Views and Wizards](#dbeaver-views-and-wizards)
  - [Connections](#connections)
  - [New Connection](#new-connection)
  - [Object Properties](#object-properties)
  - [SQL Editor](#sql-editor)
  - [Result Set](#result-set)
  - [Diagrams](#diagrams)
<!-- END doctoc -->

## General

### Screen readers support

DBeaver provides support for various screen readers:

- **NVDA**. Find more details in the [NVDA User Guide](https://www.nvaccess.org/files/nvda/documentation/userGuide.html).
- **JAWS**. Access comprehensive information through the [JAWS Documentation](https://support.freedomscientific.com/Content/Documents/Manuals/JAWS/JAWS-Quick-Start-Guide.pdf).
- **Narrator**. More information available at the [Narrator User Guide](https://support.microsoft.com/en-us/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1).

To change the screen reader in DBeaver, navigate to **Window -> Preferences -> User Interface -> Accessibility**.

### Structure and navigation

DBeaver is an application consisting of many parts, so-called Views, such as [**Connections**](Database-Navigator), [**SQL Editor**](SQL-Editor), [**Data Editor**](Data-Editor), etc.
A [**Toolbar**](Application-Window-Overview#toolbar) with many buttons inside each [**View**](Application-Window-Overview#main-area) and horizontal and vertical tabs allows you to switch between **Views** and inside them.

**Main navigation shortcuts**
- You can switch Views by using <kbd>Ctrl</kbd>+<kbd>F7</kbd> | <kbd>⌘F7</kbd>.
- You can switch between buttons on the toolbars and menus using **Tab** and the **arrows**.

**How to switch tabs**
 - You can switch horizontal tabs by using <kbd>Ctrl</kbd>+<kbd>PageUp</kbd>/<kbd>PageDown</kbd>.
 - Sub-tabs can be switched by using <kbd>Alt</kbd>+<kbd>PageUp</kbd>/<kbd>PageDown</kbd>.
 - If there are vertical tabs inside the view, you can switch them by using <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>PageUp</kbd>/<kbd>PageDown</kbd> or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>PageUp</kbd>/<kbd>PageDown</kbd>.

When you focus on any interface object, such as a table, column, tab, or cell, you can open the **Context menu** to see all the actions available for that object.

To open the Context menu, use <kbd>Shift</kbd> + <kbd>F10</kbd> | <kbd>⇧F10</kbd>.

### Shortcuts

Most of DBeaver's functions are accessible through special shortcuts. You can find them in **Window -> Preferences –> User Interface –> Keys**. If you mostly use the keyboard, you can switch to the **DBeaver Keyboard Only** scheme, which has additional shortcuts.

[Learn more about DBeaver shortcuts](Shortcuts)

### Colors and fonts

#### Themes

DBeaver supports theme customization to enhance your user experience. Among the available options,
DBeaver provides integration for the High-Contrast theme native to Windows systems. 

> For more details on this and other themes, see our comprehensive [theme guide](User-Interface-Themes).

#### Fonts

To change the interface fonts:

1. Open **Window -> Preferences -> User Interface**.
2. Select the edit icon next to **Main font** or **Monospace font**.
3. Choose a font in the dialog.

To increase the application font size, select the edit icon next to **Main font**, choose a larger size in the font
dialog, and select **OK** in **Preferences**.

To open the [Colors and Fonts](#colors-and-fonts) settings, select **Colors and Fonts** on the same page.

#### Data Colorization

You can [color rows in the **Data Grid**](Data-View-and-Format#coloring-rows-by-data-types) by following some rules
or even by [selecting colors for particular data types](Data-View-and-Format#coloring-rows-by-data-types).

## DBeaver Views and Wizards

Let's see some comments on using the most popular **Views** in DBeaver with the keyboard and screen reader.

### Connections

In the **Connections**, you can view and open all the database connections and objects inside them. You can move between database objects and open nodes using arrows.

 - To view object properties, use <kbd>F4</kbd>.
 - To open **SQL Editor** associated with the selected object, use <kbd>F3</kbd>.

[See all **Connections** shortcuts](Shortcuts#connections)

### New Connection

To [create a new connection](Create-Connection), open the **Wizard window** using <kbd>Ctrl+N</kbd> | <kbd>⌘N</kbd>, then type **connect** and select **Database connection**.

[See **Connection** shortcuts](Shortcuts#connection)


### Object Properties

The [**Properties Editor**](Properties-Editor) is used to see all the information about database objects. When you focus on the first row of the table, NVDA reads the contents of the row with the corresponding column names.

 - You can open object properties with <kbd>F4</kbd>.
 - To switch between left-side tabs, use <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Up</kbd> | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Down</kbd>.  

[See **Properties Editor** shortcuts](Shortcuts#properties-entity-editor)

### SQL Editor

The [**SQL Editor**](SQL-Editor) allows you to create and execute SQL scripts associated with a database connection. To open the **SQL Editor**, focus on the connection or table in the **Connections** and press <kbd>F3</kbd>. To execute the SQL script under the cursor, press <kbd>Ctrl</kbd>+<kbd>Enter</kbd>.

- [See **SQL Editor** shortcuts](Shortcuts#sql-editor)


### Result Set

When you place your focus on the first cell in the data table, the NVDA screen reader says the table name and the name of a column consisting of this cell. If you move from one cell to another, the screen reader announces the column names when you change focus.

If you need to work with columns using the keyboard, you can select an entire column, copy the column name, and resize the column using special keyboard shortcuts. Some of them are only available in the **DBeaver Keyboard Only** scheme.

[See Result Set shortcuts](Shortcuts#result-set)

### Diagrams

[**Diagrams**](ER-Diagrams) are fully accessible with the keyboard and the NVDA screen reader.

- Use arrow keys to move between tables.
- Press <kbd>Spacebar</kbd> to select the current table.
- Press <kbd>.</kbd> to enter move or resize mode.
- Use arrow keys to move or resize the table, then press <kbd>Enter</kbd> to confirm.
- While a table is focused, the screen reader announces the table name and its columns.

> For the full list of shortcuts, see [Diagram shortcuts](Shortcuts#diagrams).