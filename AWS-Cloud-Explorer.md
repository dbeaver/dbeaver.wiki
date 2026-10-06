<!-- frontmatter client=Desktop -->
<!-- META products: [UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Requirements for AWS connection](#requirements-for-aws-connection)
  - [Setting up AWS permissions](#setting-up-aws-permissions)
- [Connection setup](#connection-setup)
<!-- END doctoc -->

> **Note**: This feature is available in [Ultimate](Ultimate-Edition) edition only</a>.

DBeaver facilitates advanced functionalities for efficiently managing and connecting to Amazon Web Services (AWS) databases
through its user interface. The process for setting up and altering connections is detailed in
the [Cloud Explorer article](Cloud-Explorer). This article outlines the key steps and prerequisites for connecting to
an AWS database using DBeaver.

## Requirements for AWS connection

Before initiating a connection to an AWS database using Cloud Explorer, ensure that you meet the
following pre-requisites:

- **Existing AWS account**: An active AWS account is required. Ensure it
  is [properly configured](https://docs.aws.amazon.com/pdfs/SetUp/latest/UserGuide/setup-guide.pdf) following the setup
  guide provided by AWS.

- **Security credentials**: Ensure you have at least one of the following security credentials for your AWS account:

    - **AWS Access/Secret keys**
    - **Default credentials**
    - **AWS profile**

### Setting up AWS permissions

Before you initiate a connection, ensure your AWS account is configured with the correct roles and permissions.
For details on required permissions, see [AWS Permissions](AWS-Permissions).

* **IAM User Permissions**: Your IAM (Identity and Access Management) user needs to have policies attached that grant
  the necessary permissions for accessing the database.
* **Role Assignment**: In case you are assuming a role for database access, ensure that the role has the required
  permissions.
* **Security Group Configuration**: The security group associated with your database instance should be configured to
  allow inbound traffic from your IP address on the database port.

> For detailed instructions on roles and permissions setup, consult
> the official [AWS roles guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html).

## Connection setup

1. Click on the Cloud Explorer button ![](images/icons/cloud-explorer-button.png) or
   navigate to **Database** -> **Cloud Explorer** in the menu.

2. Navigate to the Amazon Web Services section.  

    ![](images/ug/cloud-explorer/aws-cloud-configuration.png)  

3. Select one of the available authentication methods in DBeaver.
4. Enter your [credentials](AWS-Credentials).

    > If your setup requires additional configuration:
    >
    > - For SSH-based connections, enter the required credentials in the [**Tunnels**](SSH-Configuration) tab.
    > - For custom S3-compatible storage used with [Cloud Storage](Cloud-Storage), open the **S3** tab:
    >     - **Custom S3 Endpoint**: Enter the endpoint URL. Leave it empty to use the default AWS S3 endpoint for the selected region.
    >     - **Use Path-Style Access**: After entering a custom endpoint, select this option if the storage uses `endpoint/bucket/key` instead of `bucket.endpoint/key`.

5. Verify the correctness of your credentials by clicking on the **Test Connection** button. Then click on **Apply and
   Close** to save your settings and close the settings window.
6. After completing the steps, the **AWS configuration** will appear in your configuration list.
7. Select the desired database from the drop-down menu to connect via DBeaver.

    ![](images/ug/cloud-explorer/aws-cloud-services.png)