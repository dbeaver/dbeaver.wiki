<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This driver is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Firestore specialty](#firestore-specialty)
- [Setting Up](#setting-up)
- [Firestore connection settings](#firestore-connection-settings)
  - [Connection details](#connection-details)
- [Secure Connection Configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering Firestore with DBeaver](#powering-firestore-with-dbeaver)
- [Working with Collections and Subcollections](#working-with-collections-and-subcollections)
  - [Creating a Subcollection](#creating-a-subcollection)
  - [Viewing Subcollections](#viewing-subcollections)
- [Firestore features in DBeaver](#firestore-features-in-dbeaver)
<!-- END doctoc -->

This guide provides instructions on how to set up and use Firestore with DBeaver.

Before you can start managing your database, it's essential to establish a connection in DBeaver. This involves
selecting the `Firestore` option to connect to the Firestore database. If you have not yet created a
connection in DBeaver, please refer to our [Creating a Connection](Create-Connection) article for guidance.

![](images/database/firestore/firestore-drivers.png)

<!-- PRO versions: [UE, TE] start -->
<!--

> **Tip**: DBeaver can connect to the Firestore databases using the [Cloud Explorer](AWS-Cloud-Explorer).

-->
<!-- PRO versions: [UE] end -->

## Firestore specialty

Firestore is a flexible, scalable database for mobile, web, and server development from Firebase and Google Cloud
Platform. Firestore is a NoSQL database that stores data in documents, which are organized into collections. Each
document contains a set of key-value pairs and is identified by a unique identifier. Firestore's real-time data
synchronization capabilities allow developers to build collaborative applications by enabling real-time updates to data
across all connected clients. It supports offline data access, enabling applications to function seamlessly without an
internet connection. Security and data validation are enforced through Firestore Security Rules, allowing developers to
control access to documents and collections. Firestore is designed to scale automatically, handling large datasets with
ease. It supports powerful query capabilities, allowing efficient data retrieval and filtering. For more details, refer
to the official [Firestore documentation](https://cloud.google.com/firestore#documentation).

## Setting Up

This section provides an overview of DBeaver's settings for establishing a direct connection and the
configuration of secure connections using SSH, proxies, and Kubernetes.

## Firestore connection settings

In this subsection, we will outline the settings for establishing a direct connection to a Firestore database using DBeaver.
Correctly configuring your connection ensures seamless interaction between DBeaver and your Firestore database.

The connection settings page requires you to fill in specific fields to establish the initial connection.

![](images/database/firestore/firestore-connection-main.png)

| Field                  | Description                                                                                                                                                                                                                                                                                                                                                               |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Project**            | Choose the name of the Project you want to connect to.                                                                                                                                                                                                                                                                                                                    |
| **Database**           | Enter the name of the Firestore database you want to connect to.                                                                                                                                                                                                                                                                                                          |
| **Authentication**     | Choose the type of authentication you want to use for the connection. For detailed guides on authentication types, please refer to the following articles:<br><br> - [DBeaver Profile Authentication](Authentication-DBeaver-profile) <br>  - Google Cloud IAM (coming soon) <br><br> You can also read about [security in DBeaver PRO](Security-in-DBeaver-PRO).    |
| **Connection Details** | Provide [additional connection details](#connection-details) if necessary.                                                                                                                                                                                                                                                                                                |
| **Driver Name**        | This field will be auto-filled based on your selected driver type.                                                                                                                                                                                                                                                                                                        |
| **Driver Settings**    | If there are any specific driver settings, configure them here.                                                                                                                                                                                                                                                                                                           |

### Connection details

The **Connection Details** section in DBeaver allows for further customization of your Firestore connection. This includes
options for adjusting the **Navigator View**, setting up **Security measures**, applying **Filters**, configuring **Connection
Initialization** settings, and setting up **Shell Commands**. Each of these settings can significantly impact your database
operations and workflow. For detailed guides on these settings, please refer to the following articles:

- [Connection Details Configuration](Create-Connection#connection-details)
- [Database Navigator](Database-Navigator)
- [Security Settings Guide](Managing-security-restrictions-for-database-connection)
- [Filters Settings Guide](Configure-Filters)
- [Connection Initialization Settings Guide](Configure-Connection-Initialization-Settings)
- [Shell Commands Guide](Working-with-Shell-Commands-in-DBeaver)

## Secure Connection Configurations

DBeaver supports secure connections to your Firestore database. Guidance on configuring such connections, specifically
**SSH**, **Proxy**, **Kubernetes** and **AWS SSM** connections, can be found in various referenced articles. For a comprehensive understanding, please
refer to these articles:

- [**SSH Configuration**](SSH-Configuration)

- [**Proxy Configuration**](Proxy-configuration)

- [**Kubernetes Configuration**](Kubernetes-configuration)

- [**AWS SSM**](AWS-SSM-Configuration)

## Secure Storage with Secret Providers  

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup instructions, see [Secret Providers](Secret-Providers).

## Powering Firestore with DBeaver

DBeaver provides support for Firestore, focusing on facilitating the management of collections and subcollections. 

## Working with Collections and Subcollections

Firestore organizes data into collections, which are containers for documents. Additionally, collections can contain
subcollections, enabling a hierarchical structure for data organization.

The process for managing Firestore collections mirrors the familiar experience of creating and handling objects in the
[Database Navigator](Database-Navigator).

### Creating a Subcollection

To work with Firestore subcollections, follow these instructions:

1. Open the collection in [Data Editor](Data-Editor) and click the Subcollections button ![](images/ug/subcollections-button.png)
   located in the [right sidebar](Data-Editor#right-sidebar) to access the management interface for Firestore's subcollections.
2. In the Subcollections window, you will find options to create new subcollections, delete the existing ones, or refresh the list
   to view the latest data.
3. To add a Subcollection, click the **Create collection**
   button ![](images/plus-button.png). You will be prompted to enter a name for the new
   collection.
4. After setting up the subcollection's name, it is ready to be filled with data, structured according to your application's
   requirements.

### Viewing Subcollections

To view subcollections:

1. Navigate to the collection in Data Editor.
2. Select the object (collection) for which you wish to view the subcollections.
3. Click the Subcollections button ![](images/ug/subcollections-button.png).

![](images/database/firestore/subcollection-button-location.png)

> **Tip**: To view data in `JSON` format, click the corresponding button in the [left sidebar](Data-Editor#left-sidebar).

## Firestore features in DBeaver

In addition to facilitating the management of collections and subcollections, DBeaver's integration with Firestore
includes a range of features designed to enhance the user experience and efficiency when working with Firestore
databases. Here are some of the key features:

| Category           | Feature                                                    |
|--------------------|------------------------------------------------------------|
| Data Transfer      | [Data Export](Data-export)                |