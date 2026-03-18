<!-- frontmatter client=Desktop description="Import CSV files to DBeaver tables with column mapping and data type settings. Also supports Excel, XML, and database-to-database transfers." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Steps to import data](#steps-to-import-data)
- [Import parameters](#import-parameters)
  - [CSV](#csv)
  - [XLSX](#xlsx)
  - [XML](#xml)
  - [Patterns for data and time format](#patterns-for-data-and-time-format)
<!-- END doctoc -->


DBeaver enables you to import data into tables. This guide explains the import process using `CSV` as an
example. For details on supported formats, see [Data Transfer](Data-transfer#supported-formats).

> **Note**: Each format may have [specific configuration settings](#import-parameters) that can be
> adjusted to meet your needs.

## Steps to import data

1. Choose the database table (or tables) you want to import data into. Do this by right-clicking on the table name in
   the **Database Navigator** section and then clicking on **Import Data**.

    ![](images/dt/import/data-transfer-csv-import-files.png)

    > **Tip**: You can also start the import through AI:
    >
    > - by uploading files in [AI Chat](AI-chat#import-files)
    > - by using [Data transfer actions](Data-Transfer-Actions) commands

2. In the window that appears, choose `CSV` and click **Next**.

    ![](images/dt/import/data-transfer-csv-import-source.png)

3. In the following window, choose the file that contains the data you wish to import into the table, select the
   appropriate settings, then click **Next**. For more details on importer settings,
   see [Import parameters](#import-parameters).

    ![](images/dt/import/data-transfer-csv-input-files.png)

    > **Tip**: You can import files from a remote file system using the [Cloud Storage](Cloud-Storage) by
    > clicking the **Browser remote file system** button ![](images/dt/Browser-remote-file-system-button.png). This
    > feature is exclusively available to users of the Ultimate Edition, Team Edition, and CloudBeaver PRO versions.

4. In the next window, set CSV-to-table mappings.

    > Refer to our [mapping process](Data-migration#step-3-tables-mapping) guide for more detailed information.

    ![](images/dt/import/data-transfer-csv-tables-mapping.png)

5. Select your data load settings in the subsequent window, and then click **Next**. For more information, please refer
   to our article's section [**Data load settings**](Data-migration#step-5-data-load-settings) article.

    ![](images/dt/import/data-transfer-csv-data-load-settings.png)

6. In the final window, you can review all the settings you selected earlier. If you missed something, you could go 
   **Back** and fix it. When you are ready, finish the import by clicking **Proceed**.

    ![](images/dt/import/data-transfer-confirm.png)

    > **Tip**: Use **Save** button to open the [task window](Task-Management) and quickly create or configure a data
    > transfer task.

7. If the `CSV` file is valid and there are no errors, you will see a notification window with information about the
   completion of the task. You can keep working with your database during export, as the data
   loading will be performed in the background.

    ![](images/dt/dt-complete.png)

## Import parameters

### CSV

| Setting name                         | Description                                                                                                                                                                                                                             |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Encoding**                         | Character encoding of the file (for example, `UTF-8`).                                                                                                                                                                                  |
| **Column delimiter**                 | Character that separates columns. You can also use special symbols like `\t` (tab), `\n` (newline), or `\r` (carriage return).                                                                                                          |
| **Header position**                  | Defines if the first row is used as column names (`top`) or if the file has no headers.                                                                                                                                                 |
| **Quote char**                       | Character used to wrap values (for example, `"`).                                                                                                                                                                                       |
| **Ignore characters outside quotes** | Any characters outside quotes that should be ignored during parsing.                                                                                                                                                                    |
| **Escape char**                      | Character used to escape special characters (for example, `\`).                                                                                                                                                                         |
| **NULL value mark**                  | String used as a marker for `NULL`. These values are imported as `NULL`.                                                                                                                                                                |
| **Set empty strings to NULL**        | If enabled, empty strings are converted to `NULL`. Otherwise, they are kept as empty values.                                                                                                                                            |
| **Date/time format**                 | Pattern that defines how to read date and time values. Doesn’t change the output format. See *java DateTimeFormatter* for details.                                                                                                      |
| **Trim whitespaces**                 | Removes spaces before and after values to prevent parsing errors.                                                                                                                                                                       |
| **Timezone ID**                      | Timezone for date/time values. By default, the local machine timezone is used. You can set:<br>- A local offset (e.g., `+3`, `-04:30`)<br>- A GMT/UTC offset (e.g., `GMT+2`, `UTC+01:00`)<br>- A region ID (e.g., `UTC`, `ECT`, `PST`). |
| **Sample rows count**                | Number of rows to analyze for guessing column length and data types.                                                                                                                                                                    |
| **Default column length**            | Default length for string columns when creating new ones.                                                                                                                                                                               |
| **Count length in bytes**            | Counts column length in bytes instead of characters. Useful for databases that measure string length in bytes.                                                                                                                          |

### XLSX

|  Setting name             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Header position**       | Determines the location of the column names in the Excel table, either at the top or none. This setting specifies whether the column names are located in the first row of the Excel table or if there are no column names present.                                                                                                                                                                                                                                 |
| **Skip empty rows**       | If this setting is enabled, any open string values encountered during the data processing will be ignored and not inserted into the corresponding cells in the row. If the setting is disabled, all cells in the row will be filled with a `NULL` value if an empty string is encountered.                                                                                                                                                                          |
| **Import all sheets**     | Specifies that all sheets in the file should be imported during the data import process.                                                                                                                                                                                                                                                                                                                                                                            |
| **Specific sheet name**   | Enables you to choose a particular sheet from the Excel file for importing during the data transfer process.                                                                                                                                                                                                                                                                                                                                                        |
| **Date/time format**      | Use this setting to specify the date format used in the `XLSX` file. This is used to clarify the date format during the import process and does not affect the output data. You can refer to the section [Patterns for data import](#patterns-for-data-and-time-format) for details on the format pattern syntax.                                                                                                                                                   |
| **Timezone ID**           | The local machine timezone is used by default. There are three ways to specify the timezone: <br> 1) Local zone offset: Specify the offset from UTC in the format of either a positive or negative number (e.g., +3, -04:30). <br> 2) Specific zone offset: Specify the offset from GMT or UTC in the format of GMT+/-X or UTC+/-X (e.g., GMT+2, UTC+01:00). <br> 3) Region-based: Specify the timezone using a region-based identifier such as UTC, ECT, PST, etc. |
| **Sample rows count**     | Determines the number of rows that will be used as a sample to estimate the length and data types of the imported data.                                                                                                                                                                                                                                                                                                                                             |
| **Minimum column length** | This value is used when creating a new column and, if necessary, specifying its type. It indicates the minimum number of characters or digits expected in the column. This information helps determine the appropriate data type and size for the column during the creation process.                                                                                                                                                                               |

### XML

| Setting name           | Description                                                                                                                                                                                                          |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Column read method** | Defines how to extract values from XML. Options:<br>- **elements** - use nested elements inside item elements<br>- **attributes** - use attributes of item elements<br>- **both** - use both elements and attributes |
| **Item element**       | Name of the element treated as a row (item). If empty, any second-level elements are treated as items.                                                                                                               |

### Patterns for data and time format

When specifying the date/time format for data import, ensure that you use the correct format specifiers. A common issue
involves confusing format codes, such as using `MM` (for months) when `mm` (for minutes) is intended.

Refer to the table below for a list of common format symbols and their meanings.

| Symbol | Meaning                    | Presentation | Examples                                       |
|--------|----------------------------|--------------|------------------------------------------------|
| `G`    | era                        | text         | AD; Anno Domini; A                             |
| `u`    | year                       | year         | 2004; 04                                       |
| `y`    | year-of-era                | year         | 2004; 04                                       |
| `D`    | day-of-year                | number       | 189                                            |
| `M/L`  | month-of-year              | number/text  | 7; 07; Jul; July; J                            |
| `d`    | day-of-month               | number       | 10                                             |
| `Q/q`  | quarter-of-year            | number/text  | 3; 03; Q3; 3rd quarter                         |
| `Y`    | week-based-year            | year         | 1996; 96                                       |
| `w`    | week-of-week-based-year    | number       | 27                                             |
| `W`    | week-of-month              | number       | 4                                              |
| `E`    | day-of-week                | text         | Tue; Tuesday; T                                |
| `e/c`  | localized day-of-week      | number/text  | 2; 02; Tue; Tuesday; T                         |
| `F`    | week-of-month              | number       | 3                                              |
| `a`    | am-pm-of-day               | text         | PM                                             |
| `h`    | clock-hour-of-am-pm (1-12) | number       | 12                                             |
| `K`    | hour-of-am-pm (0-11)       | number       | 0                                              |
| `k`    | clock-hour-of-am-pm (1-24) | number       | 0                                              |
| `H`    | hour-of-day (0-23)         | number       | 0                                              |
| `m`    | minute-of-hour             | number       | 30                                             |
| `s`    | second-of-minute           | number       | 55                                             |
| `S`    | fraction-of-second         | fraction     | 978                                            |
| `A`    | milli-of-day               | number       | 1234                                           |
| `n`    | nano-of-second             | number       | 987654321                                      |
| `N`    | nano-of-day                | number       | 1234000000                                     |
| `V`    | time-zone ID               | zone-id      | America/Los_Angeles; Z; -08:30                 |
| `z`    | time-zone name             | zone-name    | Pacific Standard Time; PST                     |
| `O`    | localized zone-offset      | offset-O     | GMT+8; GMT+08:00; UTC-08:00;                   |
| `X`    | zone-offset 'Z' for zero   | offset-X     | Z; -08; -0830; -08:30; -083015; -08:30:15;     |
| `x`    | zone-offset                | offset-x     | +0000; -08; -0830; -08:30; -083015; -08:30:15; |
| `Z`    | zone-offset                | offset-Z     | +0000; -0800; -08:00;                          |

> For more information on valid patterns, see
> the [Java DateTimeFormatter Patterns](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#patterns).