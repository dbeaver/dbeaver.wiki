<!-- frontmatter client=Desktop description="Import and export data from DBeaver directly to Google Drive for automatic cloud storage and backup." te_description="Import and export data from DBeaver Team Edition directly to Google Drive for automatic cloud storage and backup." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Save to external storage](#save-to-external-storage)
<!-- END doctoc -->


DBeaver supports [data export](Data-export) to external and remote storage, configured in the data transfer wizard.

![](images/dt/dt-options-output.png)

## Save to external storage

You can export data to external storage that’s available as a local directory on your system.

Typical examples include cloud-synced folders such as Google Drive, Dropbox, or OneDrive.

To use it:

1. Install and configure the external storage client on your system.
2. Ensure the storage is available as a local folder.
3. For text-based output formats, on the **Output** page, expand **Advanced settings** and select the character encoding
   in the **Encoding** field. Then click **Browse** (![](images/icons/browse-button.png)) and select the target
   directory.

> Files are written locally and synced automatically by the storage client.

<!-- PRO versions: [UE, TE] start -->
<!--

## Save to remote file system via Cloud Storage

You can export data directly to a remote file system using [Cloud Storage](Cloud-Storage).

To use it:

1. [Configure](Cloud-Explorer#cloud-configuration) Cloud Storage in DBeaver
2. In the output step, click **Browser remote file system** button (![](images/icons/browser-remote-file-system-button.png)).
3. Select the target directory in the remote storage.

-->
<!-- PRO versions: [UE, TE] end -->