<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Add a secret provider](#add-a-secret-provider)
  - [AWS Secrets](#aws-secrets)
  - [AWS Integrated Cloud Secrets](#aws-integrated-cloud-secrets)
  - [Azure Key Vault](#azure-key-vault)
  - [Google Cloud Secret Manager](#google-cloud-secret-manager)
  - [Vault secrets](#vault-secrets)
    - [Authentication types](#authentication-types)
      - [Password authentication](#password-authentication)
      - [Token authentication](#token-authentication)
      - [OAuth2 configuration](#oauth2-configuration)
      - [JWT configuration](#jwt-configuration)
      - [Configuring JWT authentication](#configuring-jwt-authentication)
  - [CyberArk](#cyberark)
<!-- END doctoc -->

Before configuring a secret provider in DBeaver, ensure that:

- Secret provider is set up.

<div></div>

> See [step-by-step example](Secret-Provider-Setup-Example) for creating and using a secret.

## Add a secret provider

1. Open **Window -> Preferences -> Connections -> Secret Management**.

    ![](images/ug/secret-manager/secret-management-preferences.png)

2. Click **Add** button (![](images/ug/tasks/add-task-button.png)).
3. Select a provider from the dropdown menu and click **OK**.

### AWS Secrets

![](images/ug/secret-manager/aws-secrets-example.png)

1. Fill in the required fields.

    | Field                 | Description                                                             |
    |-----------------------|-------------------------------------------------------------------------|
    | **Name**              | Custom identifier for this secret configuration.                        |
    | **Region**            | AWS region where your secrets are stored.                               |
    | **Credentials**       | Method used to authenticate with AWS. [Learn more](AWS-Credentials)  |
    | **Role Name**         | IAM role to assume when accessing the secrets.                          |
    | **Enable SSO**        | Use AWS Single Sign-On for authentication.                              |
    | **3rd party account** | Access secrets located in a different AWS account.                      |

2. Click **OK** and **Apply and Close** to save the configuration.

### AWS Integrated Cloud Secrets

![](images/ug/secret-manager/aws-integrated-secrets-example.png)

1. Fill in the required fields.

    | Field        | Description                                                                                                                                 |
    |--------------|---------------------------------------------------------------------------------------------------------------------------------------------|
    | **Name**     | Identifier for the secret configuration in DBeaver.                                                                                |
    | **Cloud**    | AWS configuration settings. For more details on configuring AWS Cloud in DBeaver, see [AWS Cloud Explorer](AWS-Cloud-Explorer). |
    | **Region**   | AWS region where secrets are stored.                                                                                                        |

2. Click **OK** and **Apply and Close** to save the configuration.

### Azure Key Vault

<!-- version 26.2 -->

![](images/ug/secret-manager/azure-key-vault-example.png)

1. Fill in the required fields.

    | Field                              | Description                                                                              |
    |------------------------------------|------------------------------------------------------------------------------------------|
    | **Name**                           | Unique identifier for the secret configuration in DBeaver                       |
    | **Key Vault name**                 | Name of the Azure Key Vault that stores the secrets                                      |
    | **Credentials**                    | Type used to authenticate with Azure. [Learn more](Authentication-Microsoft-Entra-ID) |

2. Click **OK** and **Apply and Close** to save the configuration.

<!-- PRO versions: [UE, TE] start -->
<!--

> **Tip**: Select **Cloud Integration** to use an [Azure Cloud](Azure-Cloud-Explorer) configuration. Choose an
> existing configuration or set up a new one, then enter the vault name.

-->
<!-- PRO versions: [UE, TE] end -->
### Google Cloud Secret Manager

![](images/ug/secret-manager/gcp-secrets-example.png)

1. Fill in the required fields.

   | Field                     | Description                                                                     |
   |---------------------------|---------------------------------------------------------------------------------|
   | **Name**                  | Unique identifier for the secret configuration in DBeaver.             |
   | **Credentials**           | Method used to authenticate with Google Cloud. [Learn more](GCP-Credentials) |
   | **Project ID**            | Google Cloud project ID where the secrets are stored.                           |

2. Click **OK** and **Apply and Close** to save the configuration.


### Vault secrets

![](images/ug/secret-manager/vault-example.png)

1. Fill in the required fields.

    | Field                   | Description                                                                              |
    |-------------------------|------------------------------------------------------------------------------------------|
    | **Provider**            | Identifier for the secret configuration in DBeaver.                             |
    | **Name**                | Unique name for this secret configuration.                                               |
    | **Server**              | URL of the Vault server used to retrieve secrets.                                        |
    | **Authentication Type** | Select an [authentication type](#authentication-types) (`Token`, `OAuth2`, `Password`). |

2. Click **OK** and **Apply and Close** to save the configuration.
3. [Import certificate](Managing-Truststore-Settings) if required.

#### Authentication types

##### Password authentication

Use a username and password to authenticate with the Vault server.

| Field        | Description                  |
|--------------|------------------------------|
| **Username** | Username for authentication. |
| **Password** | Password for authentication. |

##### Token authentication

Use an authentication token to access the Vault server.

| Field     | Description                                                |
|-----------|------------------------------------------------------------|
| **Token** | Authentication token required to access the Vault server.  |

##### OAuth2 configuration

When you select `OAuth2`, Vault uses a JWT (JSON Web Token) issued by the OAuth2 provider after the user logs in.

> Make sure your OAuth2 provider issues JWTs, and Vault is configured to validate them. The JWT must include the claims
> needed for Vault role mapping.

| Field               | Description                                                                                          |
|---------------------|------------------------------------------------------------------------------------------------------|
| **JWT provider ID** | Path where the JWT authentication method is enabled in Vault, for example, `auth/jwt/`.              |
| **JWT role**        | Vault role name to match against a claim in the JWT token.                                           |
| **Auth URL**        | OAuth2 Authorization endpoint (for example, `https://example.com/oauth2/authorize`).                 |
| **Token URL**       | OAuth2 Token endpoint (for example, `https://example.com/oauth2/token`).                             |
| **Callback port**   | Local port used to receive the OAuth2 authorization code. Default: `8000`.                           |
| **Callback URL**    | Full callback URL automatically generated using the port. Example: `http://localhost:8000/callback`. |
| **Client ID**       | OAuth2 client ID registered in your OAuth2 provider.                                                 |
| **Client secret**   | OAuth2 client secret registered in your OAuth2 provider.                                             |

> For details on configuring JWT authentication in Vault,
> see [Configuring JWT authentication](#configuring-jwt-authentication).

##### JWT configuration


##### Configuring JWT authentication

JWT authentication requires an external **Single Sign-On (SSO) provider** (e.g., Okta) because Vault does not generate
JWTs internally. It works with any **OpenID Connect (OIDC) provider** that issues JWT tokens.

This configuration happens on the Vault side and includes setting up authentication methods, validation rules, and role
mappings.

1. **Enable the JWT authentication method in Vault**

    - Enable JWT authentication.
    - Configure JWT validation settings, such as issuer and audience.

2. **Create a role in Vault**

    - Vault does not assign roles automatically.
    - Use the [API](https://developer.hashicorp.com/vault/api-docs/auth/jwt#create-update-role) to create a role.
    - Define policies and specify claims for user identification.

    a. **Configure role assignment in the SSO provider**
   
      - Ensure your SSO provider includes user roles in the JWT.
      
      > Use the SSO provider's documentation to configure role claims.

    b. **Match the Vault Role Claim with a JWT claim**
   
      - The **Vault Role Claim** field should match the custom claim in the JWT token.
      - If it does not match, authentication will fail.

> See the [Vault documentation](https://developer.hashicorp.com/vault/docs/auth/jwt) for more details.

### CyberArk

![](images/ug/secret-manager/cyberark-example.png)

1. Fill in the required fields.

    | Field                            | Description                                                                                                                                                                                      |
    |----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Name**                         | Unique identifier for the secret configuration in DBeaver.                                                                                                                              |
    | **CyberArk Server URL**          | URL of the Conjur OSS server (e.g., `https://conjur.example.com`).                                                                                                                               |
    | **Account**                      | Conjur tenant or organization account name (e.g., `myorg`).                                                                                                                                      |
    | **Username**                     | Conjur user ID used for authentication.                                                                                                                                                          |
    | **API Key**                      | API key associated with the Conjur user for `authn` login.                                                                                                                                       |
    | **Policy branch**                | Path to the policy namespace where secrets are stored (e.g., `dev/app`).                                                                                                                         |
    | **Trust Certificate** (Optional) | Trust the CyberArk server's SSL certificate without manual import. Enable this if you're using a self-signed certificate or connecting to a server whose certificate isn't trusted by default.   |

     > For more details on authentication, policy structure, and SSL configuration, CyberArk official documentation.

2. Click **OK** and **Apply and Close** to save the configuration.
3. If required, [import the certificate](Managing-Truststore-Settings).