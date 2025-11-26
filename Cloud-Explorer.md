<!-- frontmatter client=Desktop description="DBeaver Cloud Explorer: browse and connect to AWS, GCP, and Azure databases. Centralized authentication—no manual configuration needed." -->
<!-- META products: [UE, TE] -->
> **Note**: This feature is available in [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions, as well as in <a href="/docs/cloudbeaver">CloudBeaver Enterprise</a>.
<!-- START doctoc -->
#### Table of contents
- [Supported Databases](#supported-databases)
- [Cloud configuration](#cloud-configuration)
  - [First-time setup](#first-time-setup)
  - [Add a new configuration](#add-a-new-configuration)
  - [Amazon Web Services](#amazon-web-services)
  - [Google Cloud Platform](#google-cloud-platform)
  - [Microsoft Azure](#microsoft-azure)
  - [Configuring SSH Tunnels](#configuring-ssh-tunnels)
- [Explorer](#explorer)
- [Database cloud information](#database-cloud-information)
<!-- END doctoc -->

**Cloud Explorer** offers deep integration with popular cloud service providers. As of the latest version, it supports
Amazon Web Services (AWS), Google Cloud Platform (GCP), and Microsoft Azure.

With **Cloud Explorer**, you can set up your cloud access once and then easily browse, connect, and manage your cloud
databases. It saves you from manually configuring each database connection, as it reads all database endpoint
information directly from the cloud provider.

Authentication is centralized. You use your cloud account to access your cloud databases. Before you start using **Cloud
Explorer**, you need to set up your cloud provider access. This setup includes access credentials, availability zones for
database search, and other cloud-specific settings.

## Supported Databases

The **Cloud Explorer** allows you to easily connect with and manage various databases. Here is the list of databases it supports:


| Providers                 | Databases                     |
|---------------------------|-------------------------------|
| **Amazon Web Services**   | PostgreSQL                    | 
|                           | MySQL                         | 
|                           | Oracle                        | 
|                           | Amazon Redshift               | 
|                           | Amazon Athena                 | 
|                           | Amazon DocumentDB             | 
|                           | Amazon DynamoDB               | 
|                           | Amazon Keyspaces              | 
|                           | Amazon ElastiCache (Redis)    | 
|                           | Amazon Timestream             |
|                           | Amazon Neptune                |
| **Google Cloud Platform** | AlloyDB for PostgreSQL        |
|                           | Microsoft SQL Server          |
|                           | PostgreSQL                    |
|                           | MySQL                         |
|                           | Spanner                       |
|                           | Firestore                     |
|                           | BigQuery                      |
|                           | Bigtable                      |
| **Microsoft Azure**       | Microsoft SQL Server          | 
|                           | PostgreSQL                    |
|                           | MySQL                         |
|                           | Azure Cosmos DB for MongoDB   |
|                           | Azure Cosmos DB for Cassandra |
|                           | Azure Cosmos DB for NoSQL     |

## Cloud configuration

To start configuring, click the **Cloud Explorer** button
![](images/ug/cloud-explorer/cloud-explorer-button.png) in the [Toolbar](Application-Window-Overview#toolbar).

### First-time setup

If this is your first time, the **Create Cloud Configuration** dialog opens automatically. Use it to:

* Enter your access credentials.
* Specify availability zones for database search.
* Adjust cloud-specific settings.

Once completed, **Cloud Explorer** will display your cloud databases.

> **Note**: Cloud configuration steps differ for each cloud provider.

### Add a new configuration

To create an additional setup, click the **New** button
![](images/plus-button.png) in the **Cloud Explorer** dialog.

### Amazon Web Services

| Name                     | Description                                                                                                                                                                                            | Additional article                                                |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| **Default Credentials**  | Allows AWS to determine credentials using the standard credential providers.                                                                                                                           | [AWS Default credentials](AWS-Credentials#default-credentials) |
| **AWS Profile**          | Allows you to choose which credentials profile you want to use.                                                                                                                                        | [AWS Profile](AWS-Credentials#aws-profiles)                    |
| **Access/Secret Key**    | Allows you to choose which credentials profile you want to use. If you have an [AWS Secret](AWS-Credentials#aws-secrets-manager) set up, enter it in the [Connection settings](Edit-Connection). | [AWS Access/Secret Key](AWS-Credentials#access-keys)           |
| **Single Sign-On (SSO)** | Allows access to AWS resources without explicitly specifying user credentials in DBeaver connections configuration.                                                                           | [AWS SSO guide](AWS-SSO)                                       |                                             

> **Tip**: For more details, see [how to connect an AWS database using Cloud Explorer](AWS-Cloud-Explorer). About permissions, read [AWS managed policies](AWS-Permissions) article. 

### Google Cloud Platform

| Name                       | Description                                                                                                           | Additional article                                                |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| **Default Credentials**    | Allows GCP to determine credentials using the standard credential providers.                                          | [GCP Default credentials](GCP-Credentials#default-credentials) |
| **Web browser** or **SSO** | Allows you to authorize your connection through your Google account without needing a service or user-based key file. | [GCP SSO](GCP-SSO)                                             |
| **Access key file**        | Allows you to provide the path to your service or user credentials files.                                             | [GCP Access key](GCP-Credentials#key-file)                     |

> **Tip**: For more details, see [how to connect Google database using Cloud Explorer](Google-Cloud-Explorer). 

### Microsoft Azure

There are several environment variables available for Microsoft Entra ID. For detailed information on Entra ID
authentication, see [Authentication Microsoft Entra ID](Authentication-Microsoft-Entra-ID).

> **Tip**: For more details, see [how to connect Azure database using Cloud Explorer](Azure-Cloud-Explorer).

### Configuring SSH Tunnels

DBeaver supports SSH tunnel connections for enhanced security when accessing cloud databases. Detailed instructions for
setting up SSH tunnels in DBeaver are available in the [SSH Tunnel Configuration](SSH-Configuration#configuring-cloud-ssh-tunnels) article.

## Explorer

Once you've configured your cloud provider access, open the **Cloud Explorer** dialog and add database
connections. In the top drop-down of the explorer dialog, you can select the active cloud configuration or click
**Edit** button ![](images/ug/cloud-explorer/edit-configuration-button.png) to change the cloud configuration.

You can see cloud databases in the center of the dialog in a hierarchical view. All databases are grouped by database/service type.
When you expand one of the top elements, DBeaver will search cloud databases in configured availability zones/regions.

![](images/ug/cloud-explorer/aws-cloud-databases.png)

If you have a large number of databases in your cloud, you can search or filter them using filter text above the cloud
navigator.

You can drag-and-drop cloud databases directly to [database navigator view](Database-Navigator)
or [projects view](Projects-View). You can also add any number of databases to your project directly from the **Cloud
Explorer**. To do this, click on the database you want to add. Once selected, click on the **Add to Project** button
![](images/ug/cloud-explorer/add-to-project-configuration-button.png) located in the bottom right corner of the
**Cloud Explorer** dialog, or right-click on the database and select **Add to Project** from the context menu.
This will add the selected database to your project, making it easier to manage and navigate your databases within specific projects.

## Database cloud information

You can access your cloud database configuration directly from the **Database Navigator**. To do this, right-click on
the database you are interested in and select **Edit Connection**. This action opens a special tab in the connection
settings dialog. The information displayed in this tab is specific to the cloud and database type of the selected
database. 