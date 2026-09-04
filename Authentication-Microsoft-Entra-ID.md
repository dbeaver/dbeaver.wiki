<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Prerequisites](#prerequisites)
  - [Microsoft Entra ID configuration](#microsoft-entra-id-configuration)
- [Configure an authentication type](#configure-an-authentication-type)
  - [Default credentials](#default-credentials)
    - [Environment variables](#environment-variables)
      - [macOS](#macos)
      - [Linux](#linux)
      - [Windows](#windows)
  - [Enterprise application](#enterprise-application)
  - [Client secret](#client-secret)
  - [Client certificate](#client-certificate)
  - [OAuth2 for Redshift](#oauth2-for-redshift)
- [Use Azure Key Vault](#use-azure-key-vault)
- [Troubleshooting](#troubleshooting)
  - [Authentication fails](#authentication-fails)
  - [Group-based authentication fails](#group-based-authentication-fails)
<!-- END doctoc -->

DBeaver supports Microsoft Entra ID (formerly Azure AD) authentication.

Use it to [authenticate database connections](#configure-an-authentication-type), access Azure resources through
[Cloud Explorer](Azure-Cloud-Explorer), and manage Azure Key Vault secrets in [secret
providers](Configure-Secret-Providers).

> The official [Entra documentation](https://learn.microsoft.com/en-us/entra/).

## Prerequisites

Make sure you have:

- an active Azure account with the appropriate permissions
- a Microsoft Entra ID application is registered and configured by your administrator.

> For more details on permissions, see [Azure permissions](Azure-Permissions).

### Microsoft Entra ID configuration

To enable authorization with the Microsoft platform, you need a registered application in Azure. If one doesn't
exist, create and configure it as follows:

1. **Register an application**  
   Create a new enterprise application in Microsoft Entra by following the steps in
   the [official Microsoft documentation](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app?tabs=certificate#register-an-application).

2. **Configure application secrets**
   DBeaver uses the OpenID Connect protocol for authorization with Microsoft Entra ID. To enable this, configure 
   application secrets. Detailed instructions are available in the [official Microsoft documentation](https://learn.microsoft.com/en-us/entra/identity-platform/security-best-practices-for-app-registration).  

    > **Important:** Record the value of the client secret immediately after creating it. It can only be viewed once. If
    > you miss this step, you’ll need to create a new secret.

## Configure an authentication type

### Default credentials

Use this when you do not want to store secrets in DBeaver.

![](images/auth_methods/Entra_ID/entra-id-authentication-default-credentials.png)

1. Open **Edit connection**.
2. On **Connection settings**, set **Credentials** to **Default credentials**.
3. (Optional) If database access is granted through an Entra ID group, enter the **AD Group name**.
4. (Optional) Review **Use legacy token permissions**.

    - keep it unchecked in almost all cases
    - enable it only if your DBA or admin specifically instructs you

    > This option forces the connection to use older token scopes and claim formats for backward compatibility with databases or drivers that don’t fully support modern Microsoft Entra ID permissions.

5. Click **Test connection**, then **Save**.

> **Tip**: To see how DefaultAzureCredential picks a provider,
> see [DefaultAzureCredential overview](https://learn.microsoft.com/en-us/azure/developer/java/sdk/authentication/credential-chains#defaultazurecredential-overview).

#### Environment variables

Set these **before** starting DBeaver if you want to guide how the SDK gets a token.

- **If you use the environment-variable credential**

    - `AZURE_CLIENT_ID` — your app’s client ID  
    - `AZURE_TENANT_ID` — your Microsoft Entra directory (tenant) ID  
    - then either:
        - `AZURE_CLIENT_SECRET`, or  
        - `AZURE_CLIENT_CERTIFICATE_PATH` and `AZURE_CLIENT_CERTIFICATE_PASSWORD` (optional, for `.pfx`)

- **If you use managed identity**

    - for a **user-assigned** identity: `AZURE_CLIENT_ID`
    - for a **system-assigned** identity: no variables are required  
    - *(available only in Azure environments like VM, App Service, or Function App)*

##### macOS

```bash
launchctl setenv AZURE_CLIENT_ID <value>
launchctl setenv AZURE_TENANT_ID <value>
# optional
launchctl setenv AZURE_CLIENT_SECRET <value>
launchctl setenv AZURE_CLIENT_CERTIFICATE_PATH /path/to/cert.pfx
launchctl setenv AZURE_CLIENT_CERTIFICATE_PASSWORD <value>
```

> **Tip**: Restart DBeaver (or log out and back in) after running these commands.
> Variables set with `launchctl` are visible only to new GUI apps.

##### Linux

```bash
export AZURE_CLIENT_ID=<value>
export AZURE_TENANT_ID=<value>
# optional
export AZURE_CLIENT_SECRET=<value>
export AZURE_CLIENT_CERTIFICATE_PATH=/path/to/cert.pfx
export AZURE_CLIENT_CERTIFICATE_PASSWORD=<value>
```

> **Tip**: These variables work only in the current terminal session.
> Add them to `~/.bashrc` or `~/.profile` to make them persistent when  is launched from the desktop.

##### Windows

Set [variables](#environment-variables) as **User variables** in **System Properties - Environment Variables**,
then restart DBeaver.

Or set them from PowerShell:

```powershell
setx AZURE_CLIENT_ID "<value>"
setx AZURE_TENANT_ID "<value>"
# optional
setx AZURE_CLIENT_SECRET "<value>"
setx AZURE_CLIENT_CERTIFICATE_PATH "C:\path\to\cert.pfx"
setx AZURE_CLIENT_CERTIFICATE_PASSWORD "<value>"
```

### Enterprise application

Use this for user sign-in without storing a secret in DBeaver.

![](images/auth_methods/Entra_ID/entra-id-authentication-enterprise-application.png)

1. Open **Edit connection**.
2. Set **Credentials** to **Enterprise application**.
3. Enter the values below:

    | Field in DBeaver                     | What to enter                                                   | Where to find in the Azure portal                                                | Reference                                                                                                                                                  |
    |-----------------------------------------------|-----------------------------------------------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Client ID**                                 | Your application’s **Application (client) ID**                  | Microsoft Entra ID - App registrations - **Your app** - **Overview**             | [Copy the application ID (client ID)](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app#copy-the-application-id-client-id) |
    | **Tenant ID**                                 | Your **Directory (tenant) ID**                                  | Microsoft Entra ID - **Overview** - **Tenant ID**                                | [Find your tenant ID](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-find-tenant)                                                             |
    | **AD Group name** (Optional)                  | The exact Entra **group name** that was granted database access | Microsoft Entra ID - **Groups** - **Your group** - **Overview**                  | [Create a group and add members](https://learn.microsoft.com/en-us/entra/fundamentals/quickstart-create-group-add-members)                                 |
    | **Callback endpoint** (Optional, Oracle only) | Custom redirect endpoint for the OAuth callback                 | Microsoft Entra ID - **Your app** - **Authentication** - **Redirect URIs**       | Must match a URI registered there; leave empty to use the default                                                                                          |
    | **Callback port** (Optional, Oracle only)     | Custom redirect port for the OAuth callback                     | Microsoft Entra ID - **Your app** - **Authentication** - **Redirect URIs**       | Must match a URI registered there; set to `0` or leave empty to find the first free port                                                                   |

4. (Optional) Review **Use legacy token permissions**.

    - keep it unchecked in almost all cases
    - enable it only if your DBA or admin specifically instructs you

    > This option forces the connection to use older token scopes and claim formats for backward compatibility with databases or drivers that don’t fully support modern Microsoft Entra ID permissions.

5. Click **Test connection**, then **Save**.

> For information on creating the application in Azure, see [Register an app](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app).

### Client secret

Use this for service connections where an app authenticates with a secret.

![](images/auth_methods/Entra_ID/entra-id-authentication-client-secret.png)

1. Open **Edit connection**.
2. Set **Credentials** to **Client secret**.
3. Enter the values below:

    | Field in DBeaver                     | What to enter                                                   | Where to find in the Azure portal                                           | Reference                                                                                                                                 |
    |-----------------------------------------------|-----------------------------------------------------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
    | **Client ID**                                 | Your app’s **Application (client) ID**                          | Microsoft Entra ID - **App registrations** - **Your app** - **Overview**    | [Copy the client ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app#copy-the-application-id-client-id) |
    | **Tenant ID**                                 | Your **Directory (tenant) ID**                                  | Microsoft Entra ID - **Overview** - **Tenant ID**                           | [Find your tenant ID](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-find-tenant)                                            |
    | **Client secret**                             | The secret **Value** (not the Secret ID)                        | **Your app** - **Certificates & secrets** - **Client secrets**              | [Add a client secret](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials?tabs=client-secret)                |
    | **AD Group name** (Optional)                  | The exact Entra **group name** that was granted database access | Microsoft Entra ID - **Groups** - **Your group** - **Overview**             | [Create a group and add members](https://learn.microsoft.com/en-us/entra/fundamentals/quickstart-create-group-add-members)                |
    | **Callback endpoint** (Optional, Oracle only) | Custom redirect endpoint for the OAuth callback                 | Microsoft Entra ID - **Your app** - **Authentication** - **Redirect URIs**  | Must match a URI registered there; leave empty to use the default                                                                         |
    | **Callback port** (Optional, Oracle only)     | Custom redirect port for the OAuth callback                     | Microsoft Entra ID - **Your app** - **Authentication** - **Redirect URIs**  | Must match a URI registered there; set to `0` or leave empty to find the first free port                                                  |
     
4. (Optional) Review **Use legacy token permissions**.

    - keep it unchecked in almost all cases
    - enable it only if your DBA or admin specifically instructs you
   
    > This option forces the connection to use older token scopes and claim formats for backward compatibility with databases or drivers that don’t fully support modern Microsoft Entra ID permissions.
   
5. Click **Test connection**, then **Save**.

> For information on creating the secret in Azure, see [Add a client secret](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials?tabs=client-secret).

### Client certificate

Use this when your org prefers certificates to secrets.

![](images/auth_methods/Entra_ID/entra-id-authentication-client-certificate.png)

1. Open **Edit connection**.
2. Set **Credentials** to **Client certificate**.
3. Enter the values below:

    | Field in DBeaver                  | What to enter                                  | Where to find in the Azure portal                                                                                            | Reference                                                                                                                                 |
    |--------------------------------------------|------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
    | **Client ID**                              | Your app’s **Application (client) ID**         | Microsoft Entra ID - **App registrations** - **Your app** - **Overview**                                                     | [Copy the client ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app#copy-the-application-id-client-id) |
    | **Tenant ID**                              | Your **Directory (tenant) ID**                 | Microsoft Entra ID - **Overview** - **Tenant ID**                                                                            | [Find your tenant ID](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-find-tenant)                                            |
    | **Client certificate path**                | Local path to the private-key file             | You generate the cert locally and upload the **public** cert to **Your app** - **Certificates & secrets** - **Certificates** | [Certificate credentials](https://learn.microsoft.com/en-us/entra/identity-platform/certificate-credentials)                              |
    | **Client certificate password** (Optional) | Password for the `.pfx`, if set when exporting | Set during export of the `.pfx` on your machine                                                                              | [Certificate credentials](https://learn.microsoft.com/en-us/entra/identity-platform/certificate-credentials)                              |
    | **AD Group name** (Optional)               | Exact **group name** that has database access  | Microsoft Entra ID - **Groups** - **Your group** - **Overview**                                                              | [Create a group and add members](https://learn.microsoft.com/en-us/entra/fundamentals/quickstart-create-group-add-members)                |
 
4. (Optional) Review **Use legacy token permissions**.

    - keep it unchecked in almost all cases
    - enable it only if your DBA or admin specifically instructs you
   
    > This option forces the connection to use older token scopes and claim formats for backward compatibility with databases or drivers that don’t fully support modern Microsoft Entra ID permissions.
   
5. Click **Test connection**, then **Save**.

> For information on certificate credentials in Azure, see [Certificate credentials](https://learn.microsoft.com/en-us/entra/identity-platform/certificate-credentials).

### OAuth2 for Redshift

Use this authentication type to connect to AWS Redshift with Microsoft Entra ID OAuth2.

1. Open **Edit connection**.
2. Set **Authentication** to **AWS Redshift IAM**.
3. Set **Credentials** to **Federated authorization**.
4. Select **Microsoft Entra ID OAuth2** in the **FS Plugin** field.
5. Enter the values below:

    | Field             | Description                                           |
    |-------------------|-------------------------------------------------------|
    | **Tenant ID**     | Your Microsoft Entra directory (tenant) ID.           |
    | **Client ID**     | Your application's Application (client) ID.           |
    | **Client Secret** | The secret value for your registered application.     |
    | **Scope**         | The OAuth scope used when requesting an access token. |

6. Click **Test connection**, then **Save**.

## Use Azure Key Vault

Use the same Microsoft Entra ID authentication methods to access Azure Key Vault secrets.

![](images/ug/secret-manager/azure-key-vault-example.png)

> For information on configuring Azure Key Vault, see [Configure secret providers](Configure-Secret-Providers#azure-key-vault).

## Troubleshooting

### Authentication fails

- Check that the **Client ID** and **Tenant ID** match the [registered application in Azure](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps#find-the-application-id-and-directory-tenant-id).
- Make sure the user is assigned in the [Azure portal](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/assign-user-or-group-access-portal).
- Confirm the app has the required [API permissions or roles](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent).
- Make sure required [tenant-wide admin consent](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/grant-admin-consent) was granted by the user or an admin.

### Group-based authentication fails

If you're using an Entra ID security group to connect to Azure Database for PostgreSQL and see an error like:

```
password authentication failed for user "<group-name>"
```

Check the following:

- The Entra ID user is a [member of the group](https://learn.microsoft.com/en-us/entra/fundamentals/quickstart-create-group-add-members).
- The group
  has [database access granted in PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-configure-sign-in-azure-ad-authentication#grant-database-access).
- You’re using an authentication method that supports Entra ID tokens (like **Default credentials** or **Enterprise application**).
- The access token includes group claims, and
  the [required API permissions were granted by an admin](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent).
- Enter the group name in the **AD Group name** field of the connection settings in DBeaver.