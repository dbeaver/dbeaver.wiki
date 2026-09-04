<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Manage profiles](#manage-profiles)
  - [Create a profile](#create-a-profile)
  - [Copy a profile](#copy-a-profile)
  - [Delete a profile](#delete-a-profile)
- [Apply a profile to a connection](#apply-a-profile-to-a-connection)
- [Move profiles to another machine](#move-profiles-to-another-machine)
<!-- END doctoc -->


Network profiles keep your connection network settings - SSH, proxy, Kubernetes, and AWS SSM - in one place, so you can
reuse them across connections instead of setting them up on each one.

There are two types of profiles:

- **Global** - available in every project.
- **Local** - available in one project only.

> Learn more about [projects](Projects)

## Manage profiles

You manage profiles on the **Network profiles** page. Open it for the scope you need:

- **Global profiles**

    - Go to **Window -> Preferences -> Connections -> Network profiles**.
    - Pick `<Global>` in the **Project** dropdown.

        ![](images/ug/network/global-network-profiles.png)

- **Local profiles**

    - Start [creating a connection](Create-Connection).
    - Click **No profiles** in the toolbar, then select **Edit profiles**.

        ![](images/ug/network/network-profiles.png)

    > Alternatively, open **Window -> Preferences -> Connections -> Network profiles** and pick the project in the
    > **Project** dropdown.

### Create a profile

1. In the left panel, click **Create** (![](images/ug/network/profile_create.png)).
2. Enter a name for the profile and click **OK**.

    > **Important**: A local profile overrides a global one with the same name. If a project has a local profile named
    > `prod`, the connection uses the local `prod` and ignores the global one.

3. Configure the profile's network options:

    - **[SSH](SSH-Configuration)**
    - **[Proxy](Proxy-configuration)**
    - **[Kubernetes](Kubernetes-configuration)**
    - **[AWS SSM](AWS-SSM-Configuration)**

    ![](images/ug/network/configure-the-selected-profile-network.png)

4. Click **Apply and close**.

### Copy a profile

Copy a profile to reuse its settings as a starting point.

1. Select the profile you want to copy.
2. Click **Copy** (![](images/ug/network/profile_copy.png)).
3. Rename the copy and adjust its network options.
4. Click **Apply and close**.

### Delete a profile

1. Select the profile you want to remove.
2. Click **Delete** (![](images/ug/network/profile_delete.png)).
3. Confirm the deletion.

> **Important**: You can't delete a local profile that's still used by a connection. DBeaver lists the connections
> that use it, so you can reassign them first. You can delete a global profile even when a connection uses it. When you
> delete it, the corresponding network configuration is removed from the connection.


## Apply a profile to a connection

1. Start [creating a connection](Create-Connection).
2. In the toolbar, click **No profiles**.
3. Select a profile from the dropdown.

    ![](images/ug/network/use-network-profiles.png)

    The dropdown lists global and local profiles together. An icon marks each one's scope:

    - ![](images/ug/network/global_profile.png) global profile
    - ![](images/ug/network/connection_profile.png) local profile

    > The connection uses every network setting from the profile.

## Move profiles to another machine

Profiles move with wherever they're stored:

- Local profiles move with their project. See [Exporting and importing projects](Projects#exporting-and-importing-projects).
- Global profiles move with the workspace. See [Migrating workspace](Workspace-Location#migrating-workspace).