<!-- frontmatter client=Desktop description="See the viewing and formatting options for your data in Data Editor, including multiple view types and format options." keywords="dbeaver view table data, dbeaver data types, xml data, sql data formatting" headline="DBeaver Documentation | Data View and Format" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Data presentation](#data-presentation)
  - [Table and Record views](#table-and-record-views)
  - [Hints](#hints)
- [Formatting data](#formatting-data)
  - [Value display formats](#value-display-formats)
  - [Data transform](#data-transform)
  - [Complex data types](#complex-data-types)
  - [Customizing numeric and date formats](#customizing-numeric-and-date-formats)
  - [Customizing boolean values](#customizing-boolean-values)
    - [Text based mode](#text-based-mode)
    - [Icon based mode](#icon-based-mode)
- [Row coloring](#row-coloring)
  - [Coloring rows by value](#coloring-rows-by-value)
  - [Coloring rows by data types](#coloring-rows-by-data-types)
  - [Advanced coloring options](#advanced-coloring-options)
    - [Gradient coloring](#gradient-coloring)
    - [Regular expression](#regular-expression)
  - [Group row striping](#group-row-striping)
  - [Reset coloring](#reset-coloring)
<!-- END doctoc -->


In DBeaver you can customize how your data is displayed.

## Data presentation

You can switch between data presentations.

| **Button**                                | **View**                  | **Description**                                                                   |
|-------------------------------------------|---------------------------|-----------------------------------------------------------------------------------|
| ![Grid button](images/icons/grid-button.png) | **Grid**                  | Displays data in a grid, similar to Excel.                                        |
| ![Text button](images/icons/text-button.png) | **Text**                  | Shows data in plain text format.                                                  |
| ![XML button](images/icons/xml-button.png)   | **XML** ![](images/commercial.png 'Available only in PRO') | Shows XML data (for XML tables only). [Learn more](Working-with-XML-and-JSON)  |  

> **Tip**: Use <kbd>CTRL+~</kbd> to toggle between views.

### Table and Record views

By default, data appears in the **Table view**, where rows and columns are organized like a spreadsheet.

![](images/ug/Structurize.png)

To switch to **Record view**, which displays columns as rows and hides extra rows in a single **Value** column:

- Select a cell and click **Record** ![Record button](images/icons/record-button.png) on the bottom toolbar.
- Select a cell and press <kbd>Tab</kbd>.
- Or, right-click a cell and select **Layout -> Record**.

You can also transform all columns into rows. To do this, select all rows (for example, with <kbd>Cmd</kbd>+<kbd>
A</kbd>), right-click a cell and select **Layout -> Record**.

When you select multiple rows in Record view, the **Text** presentation shows each selected row as a
separate `Row #N` value column, matching how Grid displays them. Selecting a value column updates the current row
and its panels.

![](images/ug/Record-view.png)

> **Tip**: You can navigate through rows using the navigation
> buttons ![](images/ug/Navigation-buttons.png) at the bottom or the arrow keys on your keyboard. For
> more details on navigating through rows, see [Navigation](Navigation).

### Hints

You can use hints to get additional context for data and understand relationships without opening additional panels.
Hints are available for both **cells** and **column headers**:

- **Column header hints** display metadata about the entire column, like key constraints or read-only status.  
- **Cell hints** provide information about individual values, such as foreign key references or array sizes.

![](images/ug/data-editor-hints.png)

To toggle hints:

1. Right-click any cell.
2. Go to **Hints**.
3. Select the specific hints you want to display.

> **Tip**: You can configure where hints apply - globally, for a specific datasource, or for an individual entity. Use the
**Configure for** menu to select the desired level.

| **Cell hint**                      | **Displayed information**                                                           |
|------------------------------------|-------------------------------------------------------------------------------------|
| **Foreign keys** ![](images/commercial.png 'Available only in PRO') | Shows linked table information.                                                     |
| **Table references**               | Adds a button in the cell to navigate to related table.                             |
| **Arrays**                         | Displays the number of elements in the array.                                       |
| **Binary data**                    | Shows the size of the binary block in bytes.                                        |
| **Timezone**                       | Indicates the timezone for date or time values.                                     |
| **SRID**                           | Displays the Spatial Reference System Identifier for geometric or geographic data.  |

| **Column hint**      | **Displayed information**                                                                                                                               |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Keys information** | Displays information about imported and exported keys in column headers.                                                                                |
| **Column status**    | Highlights read-only columns in column headers. For more details on table status indicators, see [Data Editor](Data-Editor#table-status-indicators). |  

<!-- PRO versions: [LE, EE, UE] start -->
<!--

For foreign key hints, you can customize what is displayed. Right-click a cell with primary key, go to **Hints ->
Dictionary title for {column name} referenced row ...**, where you can:

- Select specific columns to show in the hint.
- Set a custom expression for descriptions.
- Define a delimiter to separate values.

-->
<!-- PRO versions: [LE, EE, UE] end -->

> **Note**: Hints perform additional queries to display detailed information. For databases where minimizing
> resource usage is important, you can disable metadata reading. For more details,
> see [Disabling metadata queries](Data-Editor#disable-metadata-queries).

## Formatting data

You can transform how data is presented in DBeaver.

### Value display formats

| **Format**            | **Description**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| **Display (default)** | Shows data with standard formatting applied for clarity.                        |
| **Editable**          | Displays data in a plain, editable text format, useful for quick changes.       |
| **Database native**   | Presents data as it appears in the database, without formatting.                |

To switch between these formats:

1. Right-click a cell.
2. Go to **View/Formats -> Value display format**.
3. Select format.

### Data transform

1. Right-click a cell and choose **View/Format -> Set {column name} transform**.
2. Select a format (e.g., URL, Binary, Numeric, Geometry) and click **OK**.
3. The settings window opens where you can adjust additional options based on the data type:  

    | **Format**   | **Description**                              | **Settings**                                                                                         |
    |--------------|----------------------------------------------|------------------------------------------------------------------------------------------------------|
    | **URL**      | Displays the value as a clickable URL.       | - **URL pattern**: Set a URL template using `${value}` as a placeholder.                             |
    | **Numeric**  | Converts a string value into a numeric type. | - **Type**: Choose a numeric type.                                                                   |
    |              |                                              | - **Lenient**: Ignore conversion errors and display the original value instead of showing an error.  |
    | **Binary**   | Displays the value as binary data.           | - **Binary format**: Choose a format.                                                                |
    |              |                                              | - **Character encoding**: Set encoding.                                                              |
    | **Geometry** | Shows data as spatial geometry.              | - **SRID**: Set the spatial reference system ID.                                                     |
    |              |                                              | - **Invert coordinates**: Switch the order of coordinates.                                           |
    |              |                                              | - **MySQL-compatible format**: Enable compatibility with MySQL geometry.                             |

4. To reset the format to default, right-click any cell and select **View/Format -> Set {column name} transform -> Default**.

> **Tip**: To format multiple columns at once, open the **Transforms** window:  
> 1. Right-click any cell and select **View/Format -> Columns transforms...**.  
> 2. In the window that opens, adjust the formatting settings for multiple columns at the same time.

### Complex data types

For structured data (like objects, structures or arrays), you can expand them into columns.

- Right-click a cell and choose **View/Format -> Show complex columns structure**.

![](images/ug/Structurize.png)

### Customizing numeric and date formats

You can specify how numeric and time-based data is formatted globally or for a specific database:

1. Right-click a cell, then select **View/Format -> Data formats**.
2. In the Properties window, adjust settings:
    - To apply changes to the current database, check **Datasource "[Connection name]" settings**.
    - To apply globally, choose **Global settings**.

> For more details, see [Managing data formats](Managing-Data-Formats).

### Customizing boolean values

You can choose between text-based or icon-based presentations for boolean values.

Go to **Window -> Preferences -> User Interface -> Miscellaneous**.

To toggle between **text-based** and **icon-based** modes, select a **Display mode**.

#### Text based mode

You can customize the following options:

1. Update labels under the **Label** column or use presets.
2. Align text to the left, center, or right.
3. Change colors using the **Color** column or reset to the theme's default.
4. Adjust the font style (normal, **bold**, or _italic_).

![](images/ug/Data-boolean-presentation-preferences.png)

#### Icon based mode

In this mode, you can only adjust alignment.

## Row coloring

### Coloring rows by value

You can highlight rows with the same value in a specific column:

1. Right-click a cell, then select **View/Format -> Set row color for {column name = value}**.
2. Choose a color in the palette window and exit the window.

![](images/ug/view-and-format/row-coloring/Colored_rows.png)

### Coloring rows by data types

You can color values based on their data type.

1. To enable or disable data type colorizing, right-click any cell, select **View/Format**, and check or uncheck 
   **Colorize Data Types**.
2. To customize colors for each data type, go to **Window -> Preferences -> User Interface -> Appearance -> Colors and
   Fonts**.

> **Note**: Primary key and foreign key columns aren't colorized.

### Advanced coloring options

For advanced options, choose **View/Format -> Row colors...**. In this window you can set multiple conditions, define
ranges, or even use regular expressions.

![](images/ug/view-and-format/row-coloring/Row-coloring-customization.png)

| Section                               | Description                                                                                                                                                          |
|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Fields list (left panel)**          | A large list that shows all the available fields (e.g., `id`, `city`, `name`, etc.) that you can customize.                                                          |
| **Configuration panel (right panel)** | The area where you configure settings for the selected field. It contains:                                                                                           |
| **Settings (top-right field)**        | Displays current rules or conditions applied to the selected column. Use the buttons on the right to:                                                                |
|                                       | - **Add** a new condition ![Add Row Button](images/icons/add-new-row-button.png).                                                                                       |
|                                       | - **Delete** an existing condition ![Delete Row Button](images/icons/delete-connection-type-button.png).                                                                |
| **Range/gradient**                    | Enables gradient coloring for a value range.                                                                                                                         |
| **Apply colors to this column only**  | Restricts the color rule to the selected column.                                                                                                                     |
| **Operator**                          | Defines the comparison operator for conditions. Options include: `=`, `<>`, `>`, `>=`, `<`, `<=`, `ILIKE`, `LIKE`, `NOT LIKE`, and `REGEX`.                          |
| **Value(s)**                          | Sets the value or range for the condition. To define a range, enable the **Range/Gradient** checkbox and specify the minimum and maximum values (e.g., `1` to `10`). |
| **Background**                        | Choose colors for the cell background.                                                                                                                               |
| **Foreground**                        | Sets the text color inside the cells.                                                                                                                                |

#### Gradient coloring

You can use gradients to highlight data within a range. For example, you can highlight `Id` values from `1` to `10` with
a gradient transitioning.

1. Right-click on the cell and go to **View/Format -> Row colors...**.
2. Select the column containing `Id`.
3. In the **Values** section, set the range (e.g., from `1` to `10`).
4. Choose a **Background** color for the start and end of the range.
5. Use **Foreground** to set the text color inside the cells, if needed.
6. Press **OK** to save your settings.

#### Regular expression  

You can use regular expressions to highlight specific rows.  

1. Right-click on the cell and go to **View/Format -> Row colors...**.
2. Set the **Operator** to **REGEX**.  
3. In the **Value** field, enter the desired regular expression.
4. Choose a **Background** color.
5. Use **Foreground** to set the text color inside the cells, if needed.
6. Press **OK** to save your settings.

### Group row striping

Group row striping gives alternating backgrounds to consecutive rows that share the same values in one or more columns.
The color switches each time the values change.

![](images/ug/view-and-format/row-coloring/group-row-striping.png)

To set up group row striping:

1. Right-click a cell and select **View/Format -> Group row striping...**.
2. Check **Enable alternating row colors by consecutive groups**.
3. In the **Grouping columns** list, add the columns to group by:

    - Select a column from the dropdown and click **Add**.
    - Use **Up** and **Down** to reorder columns.
    - Click **Remove** to delete a column from the list.

4. Choose **First color** and **Second color** for the two alternating backgrounds.
5. Optionally, check **Sort rows by grouping columns when data loads** to sort rows so groups appear together on each
   data load.
6. Click **OK**.

> **Tip**: You can use multiple columns as a composite key. In that case, the color switches only when the combination
> of values changes.

<div></div>

> **Note**: Value-based row colors (from **Row colors...**) take priority over group striping. With **Sort rows by
> grouping columns** enabled, rows re-sort on each refresh. Sorting manually by another column changes the striping order
> until the next refresh.

### Reset coloring

If you want to remove a specific highlight:

- Right-click the cell again and select **View/Format -> Clear color for {column name = value}**.
- Or right-click the cell again and select **View/Format -> Reset all row coloring**.