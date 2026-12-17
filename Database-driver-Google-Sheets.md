<!-- frontmatter client=Desktop status=new description="Connect to Google Sheets in DBeaver using Google OAuth or an access token, then browse, query, and edit spreadsheets." te_description="Connect to Google Sheets in DBeaver Team Edition desktop using an access token, then browse, query, and edit spreadsheets." keywords="Google Sheets driver, Google Sheets connection, Google OAuth, Google Sheets access token" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Google Sheets specialty](#google-sheets-specialty)
- [Setting up](#setting-up)
- [Google Sheets connection settings](#google-sheets-connection-settings)
  - [Connection details](#connection-details)
  - [Google Sheets driver properties](#google-sheets-driver-properties)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Google Sheets with DBeaver](#powering-google-sheets-with-dbeaver)
  - [Google Sheets database objects](#google-sheets-database-objects)
  - [Query spreadsheet data](#query-spreadsheet-data)
  - [Edit spreadsheet data](#edit-spreadsheet-data)
- [Google Sheets features in DBeaver](#google-sheets-features-in-dbeaver)
<!-- END doctoc -->

This guide provides instructions on how to set up and use Google Sheets with DBeaver. The **Google Sheets** driver
represents spreadsheets as schemas and spreadsheet tabs as relational tables.

> **Important**: Google Sheets metadata is read-only. You can edit spreadsheet data when editing is available. Editing
> availability depends on Google Drive permissions. For more information,
> see [Share files, folders, and drives](https://developers.google.com/drive/api/guides/manage-sharing).

To create a connection, enter **Google Sheets** in the search field on the initial **Connect to a database** page, then select
the **Google Sheets** data source. For detailed guidance, see [Creating a Connection](Create-Connection).

![](images/database/google-sheets/google-sheets-driver.png)

## Google Sheets specialty

Google Sheets stores tabular data in spreadsheets that can contain multiple tabs. The driver maps this structure to a
relational model in DBeaver: each spreadsheet appears as a schema, and each tab appears as a table.

The driver supports formatted cell values and provides raw values in cell editors. For cells with formulas, the editor
separates the **Formula** from the **Value**.

## Setting up

The Google Sheets connection page contains the authentication panel and the driver settings.

## Google Sheets connection settings

The connection settings page contains the following fields:

![](images/database/google-sheets/google-sheets-oauth.png)

| Field                 | Description                                                                                                       |
|-----------------------|-------------------------------------------------------------------------------------------------------------------|
| **Authentication**    | Select an authentication method. For details, see [Google Sheets authentication](Authentication-Google-Sheets) |
| **Driver properties** | If there are any [specific driver settings](#google-sheets-driver-properties), configure them here.               |

### Connection details

Click **Connection settings** ![](images/icons/configure-icon.png) in the lower-right corner of the connection page to open
**Connection Details**. For more information, see:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

### Google Sheets driver properties

Open the **Driver properties** tab to configure additional options for the Google Sheets driver. For general information,
see [Driver manager](Driver-Manager).

## Secure Storage with Secret Providers

DBeaver supports cloud-based secret providers for storing connection credentials. For more information, see
[Secret Providers](Secret-Providers).

## Powering Google Sheets with DBeaver

### Google Sheets database objects

After you connect, expand the connection in the **Connections tree**:

- Each spreadsheet appears as a schema.
- Each spreadsheet contains a **Sheets** folder.
- Each tab appears as a table.
- Each table contains its columns.

To open a spreadsheet or sheet in Google Sheets, right-click it and select **Open in browser**.

### Query spreadsheet data

Open a tab to view its data, or open an SQL editor to run queries against the spreadsheet tables.

Google Sheets cells can have formatted values. Cell editors also provide the raw cell value.

### Edit spreadsheet data

Open a tab and edit its data in the data editor when editing is available. The driver supports inserting, updating, and
deleting rows.

The cell editor separates a cell's **Formula** from its **Value**.

Refresh the table after editing to load the current spreadsheet data.

## Google Sheets features in DBeaver

| Category                 | Feature                       |
|--------------------------|-------------------------------|
| Data viewing and editing | [Data Editor](Data-Editor) |
| Querying                 | [SQL Editor](SQL-Editor)   |