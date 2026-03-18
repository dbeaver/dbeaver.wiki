<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Create a profile](#create-a-profile)
- [Use a profile](#use-a-profile)
<!-- END doctoc -->


Use network profiles to save and reuse your network settings across multiple connections.
They'll help you avoid repeating the same setup every time you create a new connection.

> **Profiles are helpful when you**:
> 
> - connect to many databases with the same network settings  
> - switch between environments like staging and production  
> - need to keep access settings consistent across different connections

## Create a profile

To create a new profile:

1. Start [creating a new connection](Create-Connection)
2. In the toolbar of the wizard, click **No profiles** button
3. In the dropdown, select **Edit profiles**

    ![](images/ug/network/network-profiles.png)

4. In the profile editor:

    1. In the left panel, click **Create** (![](images/ug/network/ssh/Create-new-jump-host-button.png)) button  
    2. Enter a name for the new profile  
    3. Click **OK** to save the name  
    4. Configure the selected profile’s network options:

        - **[SSH](SSH-Configuration)**  
        - **[Proxy](Proxy-configuration)**  
        - **[Kubernetes](Kubernetes-configuration)**  
        - **[AWS SSM](AWS-SSM-Configuration)**

    ![](images/ug/network/configure-the-selected-profile-network.png)

5. Click **Apply and close**

## Use a profile

To apply a profile:

1. Start [creating a new connection](Create-Connection)
2. In the toolbar, click **No profiles**
3. Select your saved profile from the dropdown

![](images/ug/network/use-network-profiles.png)

> All included network settings will be automatically applied to the connection configuration.