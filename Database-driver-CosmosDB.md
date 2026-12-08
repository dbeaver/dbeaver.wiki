<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Setting Up](#setting-up)
  - [Secure Connection Configurations](#secure-connection-configurations)
  - [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Differences between Cosmos DB and MongoDB in DBeaver](#differences-between-cosmos-db-and-mongodb-in-dbeaver)
  - [Session Manager](#session-manager)
<!-- END doctoc -->

DBeaver offers extensive support for Cosmos DB, a globally distributed, multimodel database service provided by Microsoft Azure.

To connect to Cosmos DB, enter **Cosmos DB** in the search field on the initial **Connect to a database** page, then
select the **Cosmos DB** data source. For information on creating a connection, see
[Database Connection](Create-Connection).

Cosmos DB is similar to MongoDB in many ways, and DBeaver's support for Cosmos DB includes collections browsing, data
viewing, and SQL queries execution. For a detailed guide, refer to the [MongoDB article](MongoDB).

## Setting Up

Setting up Cosmos DB in DBeaver is also similar to setting up [MongoDB](MongoDB).

### Secure Connection Configurations

DBeaver supports secure connections to your Cosmos DB database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes** and **AWS SSM** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration)

- [**AWS SSM**](AWS-SSM-Configuration)

### Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Differences between Cosmos DB and MongoDB in DBeaver

### Session Manager

Unlike MongoDB, Cosmos DB does not have a [Session Manager](Session-Manager-Guide) in DBeaver. This means that you would not be able to manage server
sessions directly within DBeaver when using Cosmos DB.

<!-- PRO versions: [UE, TE] start -->
<!--

### Azure Connection

Unique to Cosmos DB, DBeaver provides the option to connect through the [Cloud Explorer](Cloud-Explorer) feature, specifically for Azure.
This feature allows you to browse and manage your Azure resources directly from DBeaver. You can view your Cosmos DB
instances, along with other Azure resources, in a structured tree view.

![](images/database/cosmosdb/cosmosdb-cloud-explorer.png)

-->
<!-- PRO versions: [UE] end -->