<!-- frontmatter client=Desktop te_description="Configure Kubernetes connections in Team Edition. Set up kubectl, port forwarding, and secure database access in Kubernetes clusters." search.boost=4 -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Setting up Kubernetes](#setting-up-kubernetes)
  - [Kubectl settings](#kubectl-settings)
  - [Testing port forwarding](#testing-port-forwarding)
<!-- END doctoc -->

In some scenarios, you may need to interact with databases that are part of a Kubernetes cluster. DBeaver offers a way
to configure Kubernetes settings to facilitate this. Before proceeding, ensure that you meet the following
prerequisites:

- You must have the [kubectl](https://kubernetes.io/docs/tasks/tools/) tool installed on your local machine.
- You need a Kubernetes [configuration file](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/).
  Use the local one or consult your administrator for access.
  

## Setting up Kubernetes

To set up a tunnel to a Kubernetes cluster in DBeaver, you need to configure the following settings:

1. Start [creating a new connection](Create-Connection).
2. Click on the plus (![](images/plus-button.png)) button and select **Kubernetes**.

    ![](images/ug/network/k8s/add-kubernetes.png)

3. After selecting, a **Kubernetes** tab will appear in the menu at the top.

    ![](images/ug/network/k8s/connection-kubernetes.png)

4. In the **Kubernetes** tab, enter the necessary configuration details:

    | Field         | Description                                                                                                                                                                                                                       |
    |---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Configuration | Specify the path to your Kubernetes configuration file.                                                                                                                                                                           |
    | Context       | Manually select a **kube-context** if your configuration offers multiple contexts for different clusters. The default setting is `default`.                                                                                       |
    | Namespace     | The default value is `default`, but this may differ in managed Kubernetes environments. Obtain the correct namespace from your `kubectl` config.                                                                                  |
    | Resource      | By clicking the **Find Resource** button ![](images/ug/network/k8s/find-resource.png) next to the field, a list of available services to connect to will open. From this list, you can select the service you wish to connect to. |
    | Port          | Configure Kubernetes port forwarding by using `kubectl`.                                                                                                                                                                          |

     > When clicking the dropdown menus in **Context** and **Namespace**, you can select settings directly from
     > your `kubectl` config.

5. After configuring settings, click on **Test port forwarding** button to test whether all parameters are valid.

> **Tip**: Use [network profiles](Network-profiles) to save and reuse your settings across multiple connections.

### Kubectl settings

The Kubernetes Command-Line Tool, `kubectl`, is essential for interacting with Kubernetes clusters and is integral to
the functioning of DBeaver's Kubernetes features. Learn more in the [official Kubernetes documentation](https://kubernetes.io/docs/reference/kubectl/).

To configure `kubectl` settings, you have two options:

1. Click on **Configuration** button on the Kubernetes connection settings page to access the `kubectl` settings.
   
2. Alternatively, navigate to **Window** -> **Preferences** -> **Connections** -> **Command Line Tools** -> **Kubernetes** to specify the
   path to your `kubectl` executable.

### Testing port forwarding

The **Test port forwarding** button utilizes the `kubectl port-forward` feature to enable secure access to
applications running inside Pods from your local machine. This provides a secure way to interact with the application
without exposing it to the outside world. Learn more in the [official Kubernetes documentation](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/).

To test port forwarding:

1. Fill out the necessary Kubernetes settings as described in the previous section.
   
2. Click on the **Test port forwarding** button to initiate the port forwarding process.

If the test is successful, this confirms that you can securely access the targeted Kubernetes resource from your local
machine using the configured port settings.