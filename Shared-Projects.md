<!-- frontmatter client=Desktop description="Share and synchronize DBeaver projects through DataDam." -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [What is transferred](#what-is-transferred)
- [Prepare access](#prepare-access)
- [Share a local project](#share-a-local-project)
- [Open a shared project on another device](#open-a-shared-project-on-another-device)
- [Synchronize project changes](#synchronize-project-changes)
  - [Synchronize manually](#synchronize-manually)
  - [Synchronize automatically](#synchronize-automatically)
  - [Resolve synchronization conflicts](#resolve-synchronization-conflicts)
- [Disconnect or recover a project](#disconnect-or-recover-a-project)
- [How DataDam protects your project configuration](#how-datadam-protects-your-project-configuration)
<!-- END doctoc -->


You can use [DataDam](https://account.datadam.com/shared-projects) to share project configurations between installations signed in to the same
account.

## What is transferred

Synchronization includes:

- Connection configurations
- Project settings
- Credentials saved in the project

> Learn [how DataDam protects your project configuration](#how-datadam-protects-your-project-configuration)

External key files, secrets from [secret providers](Secret-Providers), and output from a
[password shell command](Password-from-Shell-Command) aren't transferred.

## Prepare access

1. [Generate a credential and save the recovery phrase](https://docs.datadam.com/Shared-Projects/#prepare-access-to-shared-projects) in DataDam.
2. [Sign in to DataDam](Connect-to-DataDam) in DBeaver.
3. Open Preferences and select **DataDam -> Projects**. Click **Import encryption key...**.
4. In **Import encryption key**, enter the 12 words or use **Paste**.

Import the keys on each installation that needs access. The recovery phrase unlocks your account key bundle.

If you haven't generated an encryption key in DataDam, open **DataDam -> Projects**, click **Generate encryption key...**,
save the 12-word recovery phrase, and confirm that you've saved it. DBeaver imports the generated key automatically.

To remove the key from this installation, click **Forget encryption key...**. If you've lost the recovery phrase, click
**Lost your encryption key?** to open the DataDam reset page.

## Share a local project

1. In the Projects view, right-click a single project that isn't connected to DataDam and select **Share Project**.
   Alternatively, in **DataDam -> Projects** preferences, click **Connect local project...** and choose the project.
2. Enter a name and description, then click **OK**.

    ![](images/datadam/projects/shared-projects-preferences.png)

    > **Tip**: To change the project's name or description in DataDam, click **Edit DataDam project** (![](images/icons/edit-button.png)).

3. In the **Projects** view, ![](images/icons/datadam-linked-project.png) appears next to a project linked to the current
   account. Check the **Sync status** column in **DataDam -> Projects** preferences for synchronization status.

## Open a shared project on another device

Sign in to the same account and import its encryption keys on the other installation. Then use either option:

- In the Projects view, click **Import from DataDam** (![](images/icons/datadam-import-project.png)). In 
  **Import DataDam Projects**, select one or more projects and click **Import**.

    ![](images/datadam/projects/import-datadam-projects.png)

- In **DataDam -> Projects** preferences, select **Show projects not on this device**. Select remote-only rows and
  click **Import project from DataDam** (![](images/icons/datadam-import-project.png)), or click **Import all**. Use
  **Refresh DataDam projects** (![](images/icons/refresh.png)) above the table to refresh the list.

    ![](images/datadam/projects/shared-projects-not-on-device.png)

To activate an imported project, use [Set Active Project](Projects-View#special-actions) from the context menu.

Use the **Sync status** column in **DataDam -> Projects** preferences to check a project's state:

| Status                                                                                           | Meaning                                                              |
|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| ![Not connected to DataDam](images/icons/project-icon.png) **Not connected to DataDam**          | The project isn't connected to a DataDam project                     |
| ![Not on this device](images/icons/datadam-status_not_on_device.png) **Not on this device**      | The project is stored in DataDam but isn't imported on this device   |
| ![Missing on DataDam](images/icons/warning-small.png) **Missing on DataDam**                     | The project isn't available in DataDam                               |
| ![Up to date](images/icons/ok-mark.png) **Up to date**                                           | The local and DataDam project versions match                         |
| ![Local changes](images/icons/datadam-status_local_changes.png) **Local changes**                | The local project has changes that aren't synchronized               |
| ![Server changes](images/icons/datadam-status_server_changes.png) **Server changes**             | The DataDam project has changes that aren't synchronized             |
| ![Local and server changes](images/icons/datadam-status_conflict.png) **Local & server changes** | The local and DataDam projects have different unsynchronized changes |

## Synchronize project changes

### Synchronize manually

**Projects view:**

1. Open the [Projects view](Projects-View).
2. Choose an option:

    - For one connected project, right-click the project and select **Update Project**.
    - For all connected projects in the current account, click **Sync all DataDam projects**
      (![](images/icons/datadam-sync-all-projects.png)) in the toolbar.

**Preferences:**

1. Open **Window -> Preferences -> DataDam -> Projects**.
2. Choose an option:

    - Select one or more eligible rows and click **Sync project** (![](images/icons/datadam-sync-all-projects.png))
      above the table.
    - For all eligible rows, click **Sync all**.

Use **Refresh DataDam projects** (![](images/icons/refresh.png)) to refresh the table.

### Synchronize automatically

DBeaver automatically applies project additions, configuration changes, and deletions from DataDam when automatic
synchronization is on. To turn it off for this device, clear **Automatically synchronize projects** in **DataDam -> Projects** preferences.

While automatic synchronization is on, click **Push local changes** in these preferences or **Sync all DataDam projects**
in the Projects view toolbar to upload local changes.

### Resolve synchronization conflicts

A conflict occurs if you sync changes to a project from one Dam, then try to sync different, unsynced changes to the
same project from another Dam. In **Choose project version**, choose an option:

- **Use local version** replaces the synced remote configuration.
- **Use DataDam version** replaces the synced local configuration.
- **Stop sync** opens the **Unbind project** confirmation.

## Disconnect or recover a project

To detach a project while keeping its local files and the remote project, right-click it in the Projects view and select
**Unbind Project**, or select it in preferences and click **Unbind selected project from DataDam** (![](images/icons/datadam-disconnect-project.png)).

After a remote project is deleted, the **Shared project deleted** dialog for an inactive project offers **Keep local
copy** to unbind it, **Delete local copy** to delete its files and saved secrets, or **Cancel** to leave both actions
untaken. An active project is kept and unlinked.

> **Important**: Back up local projects and unsynced changes before using **Forget encryption key...** or responding to
> **DataDam encryption key changed** with **Reset local key** or **Enter new key**. These actions can delete bound local
> projects and unsynced changes. They are distinct from resetting the credential on the DataDam website.

If you've lost the recovery phrase, **Lost your encryption key?** opens the web page. See
[Reset your credential](https://docs.datadam.com/Shared-Projects/#reset-your-credential) for the web reset.

## How DataDam protects your project configuration

DataDam protects your project configuration with encryption. DBeaver prepares the project files locally before sending them
to DataDam. It stores connection definitions in `data-sources.json`. When database credentials are saved as part of a
project's local configuration, DBeaver encrypts them in a separate file at
`<workspace>/<project>/.dbeaver/credentials-config.json`.

> For information on locating your workspace, see [Workspace location](Workspace-Location).

Before uploading, DBeaver encrypts each project file included in synchronization with your DataDam account key.
DataDam stores these encrypted files and an encrypted account key bundle.

On another computer, DBeaver uses the recovery phrase you provide to unlock the account key bundle. It then uses the
account key to decrypt downloaded files before writing them to the local project.

> **Important**: If a connection gets its password from a [secret provider](Secret-Providers) or uses a
> [password from a shell command](Password-from-Shell-Command), make sure you can access
> the provider or run the command on the other computer before using the connection.