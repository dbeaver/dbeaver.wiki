<!-- frontmatter client=Desktop -->
<!-- META products: [CE, EE, UE, TE] -->
> **Note**: This feature is available in Community, [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.
<!-- START doctoc -->
#### Table of contents
- [Dashboard Types](#dashboard-types)
  - [Connection Dashboards](#connection-dashboards)
  - [Project Dashboards](#project-dashboards)
- [Managing Dashboard panel](#managing-dashboard-panel)
  - [Opening Dashboard panel](#opening-dashboard-panel)
  - [Adding charts](#adding-charts)
  - [Removing charts](#removing-charts)
  - [Resetting charts](#resetting-charts)
  - [Changing chart representation](#changing-chart-representation)
  - [Adjusting chart configuration](#adjusting-chart-configuration)
  - [Setting connection preferences](#setting-connection-preferences)
  - [Detaching charts](#detaching-charts)
  - [Changing chart view](#changing-chart-view)
  - [Copying chart to clipboard](#copying-chart-to-clipboard)
  - [Saving charts](#saving-charts)
  - [Printing charts](#printing-charts)
  - [Zooming](#zooming)
- [Managing charts](#managing-charts)
  - [Creating charts](#creating-charts)
    - [To create a chart from scratch](#to-create-a-chart-from-scratch)
    - [To create a chart from a template](#to-create-a-chart-from-a-template)
  - [Editing charts](#editing-charts)
    - [To edit a chart's configuration](#to-edit-a-chart's-configuration)
  - [Deleting Dashboards](#deleting-dashboards)
    - [To delete a dashboard](#to-delete-a-dashboard)
- [Managing web-based dashboards](#managing-web-based-dashboards)
  - [Web charts](#web-charts)
<!-- END doctoc -->

**Dashboards** tool allows DBAs and programmers to quickly identify performance, disk space issues, the number of
connections, and other important KPIs associated with a single [database connections](Create-Connection).

By default, DBeaver comes equipped with predefined charts sets for several popular databases. These include:

| Database                                     | Predefined charts                                                                  |
|----------------------------------------------|------------------------------------------------------------------------------------|
| **Exasol**                                   | Connections, User activity.                                                        |
| [MySQL](Database-driver-MySQL)            | InnoDB data, InnoDB memory, Key Efficiency, Queries, Server sessions, Traffic.     |
| [Oracle](Oracle)                          | CPU usage, Global Query Stats, IO Stats, Memory usage, Memory usage by components. |
| [PostgreSQL](Database-driver-PostgreSQL)  | Block IO, Server sessions, Transactions per second.                                |
| [BigQuery](Database-driver-BigQuery)      | Bytes Processed for Project.                                                       |

In addition to these predefined charts, DBeaver also supports the creation of custom charts. For more
information on customizing a dashboard panel, refer to the [Managing Dashboards](#managing-dashboard-panel) section.

## Dashboard Types
 
You can create and open two types of dashboards: Connection dashboards and Project dashboards.

### Connection Dashboards

Connection dashboards are specific to individual database connections. These dashboards allow you to monitor
performance, disk space, the number of connections, and other critical metrics related to the connected database. Any
changes or customizations made to a connection dashboard are temporary and specific to the session of the database
connection.

For instructions on managing dashboards, see the [Managing Dashboard panel](#managing-dashboard-panel) section.
### Project Dashboards

Project dashboards can include web-based dashboards and are saved within the active [Project](Projects).

For instructions on adding and configuring these dashboards, refer to
the [Managing web-based dashboards](#managing-web-based-dashboards) section.
## Managing Dashboard panel

The Dashboards panel aggregates a collection of real-time displays that update continuously. Each display consists of
ongoing SQL `SELECT` queries and dynamically generated charts, ensuring that data visualizations are always current.

### Opening Dashboard panel

To open the Dashboards panel:

- Press the **Open Dashboard** button ![](images/ug/dashboards/Open_Dashboard_icon.png) on
  the top toolbar. The default configuration of the dashboards panel for the current database connection will appear.

> **Note** The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

- You can also right-click a connection in **Database Navigator**, then navigate to **Tools -> Open Dashboard**, or use
  the keyboard shortcut <kbd>Ctrl+Alt+Shift+B</kbd> to open the Dashboards panel.

![](images/ug/dashboards/Open_Dashboard_Menu_Option.png)

Once you open the Dashboards panel, the following controls are available on the toolbar:

| Name                    | Icon                                                     | Description                                                                                                                                                                                        |
|-------------------------|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Settings**            | ![](images/ug/dashboards/Dashboard_Settings_icon.png)    | Opens the dashboard's configuration.                                                                                                                                                               |
| **Add chart**           | ![](images/ug/dashboards/Dashboard_Add_icon.png)         | Opens a window where you can select which chart to add to the dashboard.                                                                                                                           |
| **Show charts catalog** | ![](images/ug/dashboards/show-charts-catalog-button.png) | Opens the side menu displaying available charts.                                                                                                                                                   |
| **Delete dashboards**   | ![](images/ug/dashboards/Dashboard_Delete_icon.png)      | Deletes the Dashboard panel. Default dashboards cannot be permanently deleted and will be restored automatically if removed; however, custom dashboards, once deleted, must be manually recreated. |

### Adding charts

To add a chart to the Dashboards panel:

- Press the **Add chart** button ![](images/ug/dashboards/Dashboard_Add_icon.png) on the Dashboards panel's toolbar,
  choose one of the charts from the list of available charts, and press **Add** button or double-click on it, or
  press <kbd>Enter</kbd>.

- You can also right-click in any place of the Dashboards panel and then select the **Add chart** option.

- Alternatively, press the **Show charts catalog** button ![](images/ug/dashboards/show-charts-catalog-button.png) on
  the Dashboards panel's toolbar to open the side menu displaying available charts. From this menu, you can add a chart
  to the dashboard by dragging it to the Dashboard panel, double-clicking on it, or press <kbd>Enter</kbd>.

### Removing charts

To remove a chart from the Dashboards panel:

- Press the **Remove chart** button ![](images/ug/dashboards/Dashboard_Remove_icon.png) located on the chart panel's toolbar.
- Select the **Remove chart** option from the chart's context menu.

### Resetting charts

If you want to restart a chart's calculations, you can reset it.

To reset a chart:

- Right-click on the chart and select the **Reset dashboards**
  option ![](images/ug/dashboards/Dashboard_Reset_icon.png).
- Left-click on the chart and press the **Reset dashboards** button on the chart panel's toolbar.

### Changing chart representation

To adjust chart representation settings:

- Right-click on a chart and select the **Settings** menu option ![](images/ug/dashboards/Dashboard_Settings_icon.png) on the Dashboards toolbar.
- Press the **Settings** button ![](images/ug/dashboards/Dashboard_Settings_icon.png) located on the chart panel's toolbar.

Then, in the opened dialog, change the parameters you want.

![](images/ug/dashboards/RepresentationSettings_DialogBox.png)

| Parameter              | Description                                                                                                                  |
|------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Name**               | Defines the name of a chart.                                                                                                 |
| **Description**        | Defines the chart's description. Use this field to make it easy to understand what kind of information the chart represents. |
| **Update periods(ms)** | Defines how often chart's rendering should be updated. The default value is 1000 ms.                                         |
| **Maximum items**      | Defines the maximum number of fetched items. The default value is 300.                                                       |
| **View**               | Defines the visual representation of the chart. The following options are available: Bar, Pie, Time series.                  |
| **Show legend**        | If this check-box is selected, the legend will be displayed on the chart.                                                    |
| **Show grid**          | If this check-box is selected, the grid will be displayed on the chart.                                                      |
| **Show domain axis**   | If this check-box is selected, the domain axis will be displayed on the chart.                                               |
| **Show range axis**    | If this check-box is selected, the range axis will be displayed on the chart.                                                |

### Adjusting chart configuration

To adjust a chart's configuration settings:

- Right-click on a chart and select the **Settings** menu option ![](images/ug/dashboards/Dashboard_Settings_icon.png) on the Dashboards toolbar.
- Press the **Settings** button ![](images/ug/dashboards/Dashboard_Settings_icon.png) located on the chart panel's toolbar.

in the opened dialog box, press the **Configuration** menu option.

![](images/ug/dashboards/ConfigurationSettings_DialogBox.png)

The following chart parameters can be configured:

| Parameter              | Description                                                                                                | Available values                                                         |
|------------------------|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| **ID**                 | Unique identifier for the chart. This is typically a structured string.                                    |                                                                          |
| **Name**               | The name of the chart, which describes its function or the data it displays.                               |                                                                          |
| **Display Name**       | A user-friendly name for the chart that can be displayed in the user interface.                            |                                                                          |
| **Description**        | A brief explanation of what the chart displays, including the type of data and its use case.               |                                                                          |
| **Database**           | Specifies the type of database connected to the chart.                                                     |                                                                          |
| **Data type**          | The nature of data used in the chart, which indicates continuous data points over time.                    | `timeseries`, `statistics`, `provided`                                   |
| **Calc type**          | The calculation type for data processing, which indicates direct value use without derivatives.            | `value`, `delta`                                                         |
| **Value type**         | The data unit measure, useful in contexts like memory usage.                                               | `decimal`, `integer`, `percent`, `bytes`                                 |
| **Interval**           | The time interval for data refresh or update, indicating rapid data refresh cycles.                        | `millisecond`, `second`, `minute`, `hour`, `day`, `week`, `month`, `year` |
| **Fetch type**         | Method of data retrieval, indicating row-wise fetching of data.                                            | `columns`, `rows`, `stats`                                               |
| **Queries**            | SQL query used to fetch data for the chart, should correctly reflect conditions and targets specific data. |                                                                          |
| **Default view**       | Default visual representation style of the chart, which provides a pie chart of the data.                  | `Bar`, `Pie`, `Time series`, `Browser`                                   |
| **Update period (ms)** | Frequency of chart updates in milliseconds, indicating how often the chart data gets refreshed.            |                                                                          |
| **Maximum items**      | The maximum number of data points or items to display at any given time on the chart.                      |                                                                          |

> **Note**: Predefined charts are read-only and cannot be re-configured, but you can copy them and use them as
> templates to create new charts with any query and other settings. To learn about creating new charts, see the
> [Managing charts](#managing-charts) section.

### Setting connection preferences

By default, if there is no active connection to the database and you open its Dashboards panel, all the charts on
the panel will be empty.

You can force a database connection on the Dashboard panel's activation by pressing the **Settings**
button ![](images/ug/dashboards/Dashboard_Settings_icon.png) on the dashboards panel's toolbar and then selecting the **Connect to database on activation** checkbox.

### Detaching charts

If you have several monitors and would like to place a chart on a separate screen, you can either detach the whole
Dashboards panel or a single chart, and drag-and-drop them to any place you want.

- To detach the whole Dashboard panel, right-click on the dashboard's tab name and select the **Detach** menu option.

- To detach a single chart:
  - Double left-click over it. 
  - Select the **View in popup** button ![](images/ug/dashboards/view-in-popup-button.png).

### Changing chart view

You can change the representation of a dashboard and view it as a **Pie**, **Bar**, or **Time series**. To change the
dashboard view: 

- Right-click on it and select the **View as** menu option.
- Press the **Settings** button ![](images/ug/dashboards/Dashboard_Settings_icon.png) located on the chart panel's
  toolbar and select the **View** menu option.

### Copying chart to clipboard

To copy a chart onto the clipboard, right-click on the chart and use the **Copy to Clipboard** menu option. The
screenshot of the dashboard will be placed onto the clipboard.

### Saving charts

If you want to save a screenshot of a chart locally in `PNG` format, right-click on it and select the **Save as...**
option in the context menu displayed.

### Printing charts

If you want to print out a screenshot of a dashboard, right-click the dashboard to be printed and select the 
**Print...** option.

### Zooming

For **Time series** and **Bar** chart representations, the following zooming options are available on the dashboard's
context menu:

* Zoom In
* Zoom Out
* Zoom Reset

## Managing charts

You can extend the list of predefined default dashboards by creating your own custom dashboards. This section describes
dashboards' list management.

### Creating charts

You can create a new custom dashboard either from scratch or from any existing dashboards.

#### To create a chart from scratch

1. Press the **Settings** button ![](images/ug/dashboards/Dashboard_Settings_icon.png) on the Dashboards panel toolbar.
2. In the opened dialog box, click the **Manage charts...** button.
3. In the **Manage dashboard charts** window, click the **New Database chart** button.
4. Set up all configuration parameters as required and press **OK**. 

> **Tip**: To learn more about the chart's configuration parameters,
> see [Adjusting chart Configuration](Dashboards#adjusting-chart-configuration).

![](images/ug/dashboards/New_dashboard_from_scratch.png)

#### To create a chart from a template

1. Press the **Settings** button ![](images/ug/dashboards/Dashboard_Settings_icon.png) on the Dashboards panel toolbar.
2. In the opened dialog box, click the **Manage charts...** button.
3. In the **Manage dashboard charts** window, select any of the existing charts from the list and click **Copy**.
4. Adjust all configuration parameters as required and press **OK**.

### Editing charts

If you need to change the chart's name, ID, or any other configuration setting, you can edit a chart.

> **Note**: Only custom charts can be edited.

#### To edit a chart's configuration

1. Press the **Settings** button ![](images/ug/dashboards/Dashboard_Settings_icon.png) on the Dashboards panel toolbar.
2. In the opened dialog box, click the **Manage charts...** button.
3. In the **Manage dashboard charts** window, select any of the custom charts from the list and click **Edit...**.
4. Adjust all configuration parameters as required and press **OK**.

### Deleting Dashboards

> **Note**: Predefined charts cannot be deleted, but any custom dashboards can be deleted.

If you want to delete a dashboard, follow the steps described below.

#### To delete a dashboard

1. Press the **Settings** button ![](images/ug/dashboards/Dashboard_Settings_icon.png) on the Dashboards panel toolbar.
2. In the opened dialog box, click the **Manage charts...** button.
3. In the **Manage dashboard charts** window, select any of the custom charts from the list and click **Delete**.

## Managing web-based dashboards

### Web charts

DBeaver allows the integration of custom web-based charts into your dashboards, enabling a flexible way to
display data from any accessible URL.

To add a web chart to a dashboard, follow these steps:

1. Click on the arrow next to the **Open Dashboard** button ![](images/ug/dashboards/Open_Dashboard_icon.png) on the top
   toolbar, and select **new project dashboard**.

> **Note** The toolbar is customizable. For further information, refer
> to [Toolbar Customization](Toolbar-Customization) article.

2. In the new dashboard, navigate to **Add chart -> Manage charts**.
3. Choose **Web** and click on the **New Web chart** button.
4. You will be prompted to enter `ID`, `Name`, `Description` and the `URL` of the Web chart. 

  ![](images/ug/dashboards/web-based-charts.png)

> **Tip**: The URL can point to any web-hosted visualization tool, such as Grafana pages with specific metrics. You can
> also use DBeaver's pre-configured variables in the URL. For more information on existing variables,
> see the [Pre-configured variables](Pre-configured-Variables) article.

<!-- PRO versions: [EE, UE] start -->
<!--


### Tableau charts

DBeaver supports integrating Tableau charts for enhanced data visualization. 

> **Note**: You must be logged into your Tableau account through DBeaver. For more details on setting this up, see our
> [article](Tableau-integration-in-DBeaver).

To access and use Tableau charts, follow these steps:

1. Click on the arrow next to the **Open Dashboard** button ![](images/ug/dashboards/Open_Dashboard_icon.png) on the top
   toolbar, and select **new project dashboard**.
2. Enter a **Name** and **ID** for your dashboard; this will open the Dashboard panel.
3. On the right side of the Dashboard panel, Tableau charts will be available in a dropdown menu.
4. Select the desired chart and either drag it to the left side of the Dashboard panel or double-click on the chart to
   add it.

  ![](images/ug/dashboards/tableau-charts.png)


-->
<!-- PRO versions: [EE, UE] end -->