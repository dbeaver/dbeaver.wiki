<!-- frontmatter client=Desktop description="Connect your DBeaver installation to your DataDam account." keywords="dbeaver, DataDam, Dam" -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Use the DataDam toolbar](#use-the-datadam-toolbar)
<!-- END doctoc -->


Sign in to your [DataDam](https://datadam.com/) account from DBeaver to connect your installation to DataDam. Each
connected installation is called a Dam.

1. Open **Window -> Preferences -> DataDam**.
2. Under **Authentication**, click **Sign in**. Your browser opens.
3. In the browser, complete authorization with your DataDam account. When **Authentication complete** appears, close the
   tab or click **Close**.
4. Return to DBeaver Preferences and check that **Signed in** or **Signed in as** appears.

After you sign in, DBeaver displays the **Dam ID**, **Dam Name**, and **Dam Description**. Enter a name in **Dam Name** and
an optional description in **Dam Description**, then press Enter or click elsewhere to save the changes.

![](images/datadam/connect-to-datadam.png)

## Use the DataDam toolbar

The **DataDam** item in the main toolbar shows the connection status and opens DataDam actions.

![](images/datadam/datadam-toolbar-menu.png)

The status icon shows whether DBeaver is connected to DataDam:

| Status                                          | Meaning                                                               |
|-------------------------------------------------|-----------------------------------------------------------------------|
| ![Green status](images/icons/bullet-green.png)  | Сonnected                                                             |
| ![Red status](images/icons/bullet-red.png)      | Disconnected                                                          |
| ![Gray status](images/icons/status-unknown.png) | DBeaver is connecting, the status is unknown, or you aren't signed in |

Click **DataDam** to open the management menu. When you're signed in, the menu includes **Configuration...**, [**DataDam Tracking**](DataDam-Tracking),
**Enable MCP server**, and **Sign out**. When you aren't signed in, select **Sign in**.

> For information on viewing your connected installations in DataDam,
> see [View connected Dams](https://docs.datadam.com/Dams/#view-connected-dams).

Select **Enable MCP server** to enable DataDam MCP. For setup instructions, see
[DataDam MCP](DataDam-MCP). After you enable DataDam MCP,
**Manage databases** becomes available in the DataDam menu.