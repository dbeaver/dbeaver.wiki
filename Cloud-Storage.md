<!-- frontmatter client=Desktop description="Learn how to manage files in your cloud environment using Cloud Storage. Upload, download, and organize cloud files." keywords="cloud storage, cloud" headline="DBeaver Documentation | Cloud Storage" -->
<!-- META products: [UE, TE] -->
> **Note**: This feature is available in [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions, as well as in <a href="/docs/cloudbeaver">CloudBeaver Enterprise</a>.
<!-- START doctoc -->
#### Table of contents
- [Cloud Storage](#cloud-storage)
- [Capabilities in Cloud Storage](#capabilities-in-cloud-storage)
  - [Direct capabilities in Cloud Storage](#direct-capabilities-in-cloud-storage)
  - [Additional interactions via other features](#additional-interactions-via-other-features)
  - [Trust cloud provider certificates](#trust-cloud-provider-certificates)
<!-- END doctoc -->

**Cloud Storage** lets you manage files in your cloud environment. This feature simplifies working with cloud-stored files - upload, download, and organize files just like in a local file system. It supports:

- [Amazon S3](https://aws.amazon.com/s3/)
- [Google Cloud Storage](https://cloud.google.com/storage/)
- [Azure Blob Storage](https://azure.microsoft.com/products/storage/blobs/)

To use **Cloud Storage**, set up a cloud access [configuration](Cloud-Explorer#cloud-configuration) in the Cloud
Explorer.

## Cloud Storage

After configuring your cloud provider access, you can start using **Cloud Storage**. To access it:

- Click the **Cloud Storage** button ![](images/ug/cloud-storage/Cloud-storage-button.png) on the toolbar.
- Alternatively, go to the menu and select **Window -> Cloud Storage**.

This action will launch a window displaying the cloud services for which credentials were provided during setup. In this
window, use the dropdown menu to navigate through folders and view files stored in the cloud.

![](images/ug/cloud-storage/Cloud-Storage.png)

You can filter and sort your folders and files by their name or region using the interface's `Name` and `Region` columns. Click
on the respective column header to organize the displayed folders, according to these criteria, especially useful when
managing a large number of folders.

## Capabilities in Cloud Storage

The **Cloud Storage** offers a range of functionalities for managing files within the cloud. Here are the actions
you can perform:

### Direct capabilities in Cloud Storage

Some functionalities are directly accessible within the **Cloud Storage** interface:

| Capability                           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Open Resource**                    | Open a folder in a new window to view details like `Name`, `Path`, `Size`, `Location`, and `Last Modified`. Double-click on the folder, or right-click on the folder and select **Open resource `folder name`** from the context menu. <br> Use the **Configure columns** button ![](images/ug/Configure-button.png) to customize which columns are displayed in the window, tailoring the view to your specific needs.<br> In the opened window, use the **Search item** button ![](images/ug/Search-icon.png) to conduct searches within the folder. |
| **Create new folder**                | Create new folders within the cloud environment. To do this, right-click where you want the new folder and select **Create New Folder** button ![](images/ug/Create-new-folder-button.png).                                                                                                                                                                                                                                                                                                                                                            |
| **Save resource(s) to local disk**   | Save selected resource(s) from the cloud to the local disk. Select the file(s) or folder(s) in **Cloud Storage** you wish to download, then choose the **Save resource(s) to local disk** option ![](images/ug/Save-to-local-disk-button.png) available both in the top toolbar of **Cloud Storage** and the context menu.                                                                                                                                                                                                                 |
| **Load resource(s) from local disk** | Upload resource(s) from the local disk to the cloud. Select the target folder in **Cloud Storage** where you want to upload files, then choose the **Load resource(s) from local disk** option ![](images/ug/Load-from-file-button.png) which can be found in the top toolbar of **Cloud Storage** as well as the context menu.                                                                                                                                                                                                            |

> **Tip**: In addition to the **Save to local disk** and **Load from local disk** features, you can also copy files
> using the drag-and-drop mechanism. You can drag files between **Cloud Storage** and your **local disk**, or between
> **Cloud Storage** and [Project Explorer](Project-Explorer).

### Additional interactions via other features

Some functionalities of **Cloud Storage** are accessible through the integration with other features of DBeaver:

| Capability              | Description                                                                                                                                                         |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Export/Import files** | Export to or import files from folders within the **Cloud Storage**. Details are available in [Data transfer](Data-transfer) article.                      |
| **Backup/Restore**      | Perform backup and restore operations using files from or saving outputs to the **Cloud Storage**, as detailed in [Backup and Restore](Backup-Restore).    |
| **Data compare**        | After comparing files or folders, save the results directly to **Cloud Storage**. Details are available in [Data Comparison](Data-compare).                |
| **Schema Compare**      | Compare database schemas and optionally save comparison results to **Cloud Storage**. Further information is found in [Schema Comparison](Schema-compare). |

> **Tip**: To ensure you see the most updated information after performing file-related actions in **Cloud Storage**,
> it's important to refresh the folder manually. Right-click on the folder and select the refresh option ![](images/ug/Refresh-projects-icon.png) from the context
> menu.

### Trust cloud provider certificates

If you run into connection errors or SSL trust issues when connecting to cloud databases or services, the problem may be
caused by missing certificate authorities (CAs).
For details, see [Managing truststore settings](Managing-Truststore-Settings#extended-cloud-certificates).