<!-- frontmatter client=Desktop te_description="DBeaver Team Edition AWS credentials: configure IAM authentication for RDS databases using access keys, profiles, or Secrets Manager." description="Learn how to configure AWS credentials. This guide covers IAM authentication, access keys, AWS profiles, and Secrets Manager integration." keywords="dbeaver iam authentication" headline="DBeaver Documentation | AWS Credentials" -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Credential configuration](#credential-configuration)
  - [Default credentials](#default-credentials)
  - [AWS Profiles](#aws-profiles)
  - [Access keys](#access-keys)
  - [User name/password](#user-name/password)
  - [Federated authorization](#federated-authorization)
    - [Supported identity provider plugins](#supported-identity-provider-plugins)
- [Credential settings](#credential-settings)
<!-- END doctoc -->

> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.

DBeaver integrates with AWS authentication to let you securely access AWS-based services and cloud databases
using IAM-based authentication.

![](images/auth_methods/AWS_RDS_IAM/aws-rds-authentication-configuration.png)

> **Important**: This guide assumes that required AWS resources and permissions - such as IAM
> roles, policies, or service settings are already configured on the AWS side. Learn more on [required permissions](AWS-Permissions).

## Credential configuration

Choose the type of credentials by selecting the appropriate option from the **Credentials** dropdown menu.

### Default credentials

Using Default credentials is the easiest way to integrate with various Single Sign-On (SSO) and web identity providers,
as these providers typically supply credentials through configuration files.

To use Default credentials:

1. Select **Default credentials** in the dropdown
2. Enter the **User** and **Region**
3. (Optional) Configure a **Role name**, **AWS Secrets Manager**, **3rd party account**, or **SSO**.

> For information on individual fields, see the [Credential settings](#credential-settings) section.

<div></div>

> **Tip**: When you use Default credentials, AWS will then try to determine credentials by using the standard credential providers
> chain:
> 
> 1. Java system properties
> 2. Environment variables
> 3. Web identity token from AWS STS
> 4. The shared credentials and config files
> 5. Amazon ECS container credentials
> 6. Amazon EC2 instance profile credentials
> 7. Amazon SSO credentials
> 
> For a more detailed explanation, please refer to the [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html).

### AWS Profiles

Use an AWS profile to authenticate with credentials stored in shared configuration files. For details, see [AWS credentials config files documentation](https://docs.aws.amazon.com/sdkref/latest/guide/creds-config-files.html).

To use an AWS Profile:

1. Select **AWS Profile** in the dropdown
2. Choose your profile from the list
3. (Optional) Configure a **Role name**, **AWS Secrets Manager**, **3rd party account**, or **SSO**.

> For information on individual fields, see the [Credential settings](#credential-settings) section.

### Access keys

Using the IAM user access key and secret key is the simplest way to authenticate. You just need to input these two keys.
You have the option to save them locally for convenience, or, for better security, you can choose to enter them each
time you connect to a database. For details, see [official AWS guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).

To use Access keys:

1. Select **Access/secret keys** in the dropdown
2. Enter the **Access key** and **Secret key**
3. (Optional) Configure a **Role name**, **AWS Secrets Manager**, or **3rd party account**.

> For information on individual fields, see the [Credential settings](#credential-settings) section.

### User name/password

Use this option when AWS authentication is not required and the service or database expects direct credentials. This is
a standard authentication method based on a user name and password, without IAM involvement.

To use User name/password:

1. Select **User name/password** in the dropdown
2. Enter the **User** and **Password**
3. Select your **Region**
4. (Optional) Configure a **Role name**, **AWS Secrets Manager**, or **3rd party account**.

> For information on individual fields, see the [Credential settings](#credential-settings) section.

### Federated authorization

Use federated authorization to authenticate with AWS through an identity provider plugin.

#### Supported identity provider plugins

- Active Directory Federation Services
- [Microsoft Entra ID (formerly Azure AD)](Authentication-Microsoft-Entra-ID#client-secret)
- [Microsoft Entra ID SSO with MFA](Authentication-Microsoft-Entra-ID#enterprise-application)
- [Microsoft Entra ID OAuth2](Authentication-Microsoft-Entra-ID#oauth2-for-redshift)
- Okta
- PingFederate

To use federated authorization:

1. Select **Federated authorization** in the dropdown.
2. Choose your provider in the **FS plugin** field.
3. Enter your **User** and **Region**.
4. (Optional) Configure a **Role name**.

> For information on individual fields, see the [Credential settings](#credential-settings) section.

## Credential settings

| Setting                      | Description                                                                                                                                                                                                                 |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **User**                     | Your database or IAM user name.                                                                                                                                                                                             |
| **Password**                 | The database password (for User name/password method).                                                                                                                                                                      |
| **Region**                   | The AWS region where your resource is located.                                                                                                                                                                              |
| **Access key**               | Your AWS IAM Access Key ID.                                                                                                                                                                                                 |
| **Secret key**               | Your AWS IAM Secret Access Key.                                                                                                                                                                                             |
| **Session token**            | An optional temporary token used with **Access/secret keys**.                                                                                                                                                               |
| **Profile name**             | Name of the selected AWS profile from the shared credentials or config file. Used when **AWS profile** is selected as the credentials type.                                                                                 |
| **Role Name**                | The Amazon Resource Name (ARN) of the IAM role to assume.                                                                                                                                                                   |
| **FS plugin**                | The identity provider plugin for federated login. See [Supported plugins](#supported-identity-provider-plugins).                                                                                                            |
| **Save credentials locally** | Saves your password or keys in the secure storage.                                                                                                                                                                          |
| **Enable SSO**               | Enables AWS Single Sign-On for the selected credentials type. [Learn more](AWS-SSO)                                                                                                                                      |
| **3rd party account**        | Enables access using a cross-account role or third-party ID.                                                                                                                                                                |
| **Account ID**               | AWS account ID used for third-party access. Appears when **3rd party account** is selected.                                                                                                                                 |
| **External ID**              | External ID used for third-party access. Appears when **3rd party account** is selected.                                                                                                                                    |
| **Use AWS Secrets Manager**  | Enables retrieving database credentials from a secret at connection time. For more information, see [Secret Providers](Secret-Providers). The secret must be created in advance in the same AWS region as your database. |
| **Secret Name**              | Name of the secret in [AWS Secrets Manager](Secret-Providers). Appears when **Use AWS Secrets Manager** is selected.                                                                                                     |
| **RDS Endpoint**             | Optional RDS endpoint in `host[:port]` format. Required for IAM authentication when you connect through a tunnel or bastion host. Appears for AWS RDS connections.                                                          |

> **Tip**: DBeaver also supports additional secure access options:
>
> * **AWS Systems Manager (SSM)** for connecting to databases without exposing credentials. For information on setup, see [AWS SSM setup guide](AWS-SSM-Configuration).
> * **Cloud-based secret providers** for retrieving database credentials at runtime. For information on configuration, see [Secret Providers](Secret-Providers).