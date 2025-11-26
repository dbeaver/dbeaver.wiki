<!-- frontmatter client=Desktop description="Connect to Google Cloud databases in DBeaver. Login to Google Cloud Platform once to browse, manage, and access all GCP databases." -->
<!-- META products: [UE, TE] -->
> **Note**: This feature is available in [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Requirements for Google Cloud Platform connection](#requirements-for-google-cloud-platform-connection)
- [Connection setup](#connection-setup)
<!-- END doctoc -->

DBeaver offers enhanced capabilities for managing and connecting to Google Cloud Platform (GCP) databases directly from the DBeaver
interface. The processes for creating and modifying connections are comprehensively detailed in
the [Cloud Explorer article](Cloud-Explorer). This guide explains the essential steps and requirements to connect
to a GCP databases using DBeaver.

## Requirements for Google Cloud Platform connection

Before initiating a connection to a Google Cloud Platform (GCP) database using DBeaver, ensure that you meet the
following pre-requisites:

* **Existing GCP account**: You must have an active and properly configured GCP account. If you do not have an account,
   you can create one by visiting the [GCP website](https://cloud.google.com/).

* **Authentication set-up**: Proper authentication is crucial for a secure and successful connection to your GCP
   database. For detailed instructions on setting up authentication, refer to Google
   Cloud's [authentication documentation](https://cloud.google.com/docs/authentication).

## Connection setup

1. Click on the Cloud Explorer button ![Cloud Explorer Button](images/ug/cloud-explorer/cloud-explorer-button.png) or
   navigate to **Database** -> **Cloud Explorer** in the menu.

2. Proceed to the **Google Cloud Platform** section within Cloud Explorer.

    ![](images/ug/cloud-explorer/gcp-cloud-configuration.png)  

3. Select one of the available authentication methods in DBeaver.

    > **Tip**: For detailed information about the authentication methods supported by DBeaver for GCP connections, see
    > the [Cloud Explorer documentation](Cloud-Explorer#google-cloud-platform). If your connection requires SSH, fill in
    > the necessary credentials in the [**Tunnels**](SSH-Configuration) tab.

4. Verify the correctness of your credentials by clicking on the **Test Connection** button. Then click on **Apply and
   Close** to save your settings and close the settings window.

5. After completing the steps, the **GCP configuration** will appear in your configuration list.

6. Select the desired database from the drop-down menu to start connecting it to DBeaver.

    ![](images/ug/cloud-explorer/gcp-cloud-services.png)