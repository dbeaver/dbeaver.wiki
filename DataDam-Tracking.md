<!-- frontmatter client=Desktop description="View DataDam and MCP events in DBeaver." -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [How to use](#how-to-use)
<!-- END doctoc -->


DataDam Tracking records DataDam connection events and MCP requests and responses in DBeaver.

## How to use

To open DataDam Tracking:

1. On the main toolbar, select **DataDam**.

    ![](images/datadam/datadam-toolbar-menu.png)

2. Select **Tracking**.

    ![](images/datadam/datadam-tracking.png)
   
    Select an event and use the toolbar buttons or context menu. Available actions depend on the event type.
   
    | Action                | Description                                                                                                                                                                                                                       |
    |-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Filter**            | Finds events by type, details, result, or database connection                                                                                                                                                                     |
    | **Show details**      | Opens the selected event details. For MCP events, the details include the request ID, MCP function, response code, processing time, response size, errors, and input parameters. Select **Show response** to display the response |
    | **Copy**              | Copies the event details                                                                                                                                                                                                          |
    | **Show in navigator** | Locates the database connection related to the event                                                                                                                                                                              |
    | **Clear events**      | Removes all recorded events                                                                                                                                                                                                       |
   
    > For information on configuring DataDam MCP,
    > see [DataDam MCP](DataDam-MCP).