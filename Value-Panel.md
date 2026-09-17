<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Toolbar actions](#toolbar-actions)
- [Working with specialized data formats](#working-with-specialized-data-formats)
<!-- END doctoc -->


The **Value viewer** panel lets you view and edit cell values directly in the [Data Editor](Data-Editor).
It’s especially useful for working with long text, `JSON`, binary data, and other complex types.

![](images/ug/Value-Viewer-Panel.png)

The panel opens automatically when you press <kbd>F7</kbd> or click **Panels -> Value viewer** on the bottom toolbar.

## Toolbar actions

Its toolbar includes common buttons available for all data types:

| Button                                            | Name                        | Description                                                                                          |
|---------------------------------------------------|-----------------------------|------------------------------------------------------------------------------------------------------|
| ![](images/icons/apply-cell-value-button.png)        | **Apply cell changes**      | Apply the changes made in the Value viewer to the data table.                                        |
| ![](images/icons/auto-apply-value-button.png)        | **Auto-apply value**        | Automatically update the data table when you edit a value in the viewer. Changes appear immediately. |
| ![](images/icons/load-from-file-icon.png) | **Load from file**          | Load data from a local file.                                                                         |
| ![](images/icons/save-to-file-icon.png)   | **Save to file**            | Save the current content to a local file.                                                            |
| ![](images/icons/content-viewer-settings-button.png)                | **Content viewer settings** | Switch between Binary, XML, Text, and JSON formats.                                                  |
| ![](images/icons/open-in-external-editor-button.png) | **Open in external editor** | Open the content in an external editor for advanced editing.                                         |

> **Note**: These buttons only save changes in the viewer, not in the database.
> To save data to the database, use **Save** (![](images/icons/save-data-editor-button.png)) on the bottom toolbar of the [Data editor](Data-Editor).

Additional toolbar buttons and context menu options appear depending on the data type, such as `Array`, `JSON`, `datetime`, or `Binary`.

## Working with specialized data formats

The **Value viewer** supports several data formats and provides dedicated tools for viewing and editing each of them.

| Data type                                              | Description                                                                         |
|--------------------------------------------------------|-------------------------------------------------------------------------------------|
| [XML and JSON data](Working-with-XML-and-JSON)      | Edit and format structured text data using syntax highlighting and auto formatting. |
| [Dictionary data](Working-with-Dictionary-Data)     | Explore and manage reference or metadata tables used as lookup dictionaries.        |
| [Spatial (GIS) data](Working-with-Spatial-GIS-data) | Visualize and analyze geometric or geographic data on an interactive map.           |
| HTML data                                              | View HTML content in a read-only HTML preview.                                      |

> Each data type opens in the **Value viewer** with its own tools for formatting, visualization, and export.