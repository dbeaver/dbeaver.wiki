<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Configuring secret provider](#configuring-secret-provider)
  - [Add a secret provider](#add-a-secret-provider)
    - [AWS secrets](#aws-secrets)
    - [Vault secrets](#vault-secrets)
    - [CyberArk](#cyberark)
  - [Authentication types](#authentication-types)
    - [Password authentication](#password-authentication)
    - [Token authentication](#token-authentication)
    - [OAuth2 configuration](#oauth2-configuration)
    - [Configuring JWT authentication](#configuring-jwt-authentication)
- [Creating a connection](#creating-a-connection)
<!-- END doctoc -->

DBeaver supports external secret managers to securely store and access credentials.

| Secret manager                                                                                                                                 | Description                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| [**AWS Secrets Manager**](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-net-applications-security/configure-asm.html) | Managed service from AWS for storing and retrieving secrets securely. Requires IAM permissions.            |
| [**HashiCorp Vault**](https://developer.hashicorp.com/vault/docs)                                                                              | Open-source tool for managing secrets and protecting sensitive data. Supports fine-grained access control. |
| [**CyberArk**](https://www.cyberark.com/)                                                                                                      | Enterprise-grade security platform designed for managing privileged access and secrets.                    |

> **Note**: AWS Secrets is available for [Ultimate](Ultimate-Edition) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

## Configuring secret provider

Before configuring a secret provider in DBeaver, ensure that:

- secret provider is set up
- You have the necessary access permissions

### Add a secret provider

1. Open **Window -> Preferences -> Connections -> Secret Management**
2. Click **Add** button (![](images/ug/tasks/add-task-button.png))
3. Select a provider from the dropdown menu and click **OK**

#### AWS secrets

1. Fill in the required fields

    | Field        | Description                                                                                                                                 |
    |--------------|---------------------------------------------------------------------------------------------------------------------------------------------|
    | **Name**     | Identifier for the secret configuration in DBeaver.                                                                                |
    | **Cloud**    | AWS configuration settings. For more details on configuring AWS Cloud in DBeaver, see [AWS Cloud Explorer](AWS-Cloud-Explorer). |
    | **Region**   | AWS region where secrets are stored.                                                                                                        |

2. Click **OK** and **Apply and Close** to save the configuration

#### Vault secrets

1. Fill in the required fields

    | Field                   | Description                                                                              |
    |-------------------------|------------------------------------------------------------------------------------------|
    | **Provider**            | Identifier for the secret configuration in DBeaver.                             |
    | **Name**                | Unique name for this secret configuration.                                               |
    | **Server**              | URL of the Vault server used to retrieve secrets.                                        |
    | **Authentication Type** | Select an [authentication type](#authentication-types) (`Token`, `OAuth2`, `Password`). |

2. Click **OK** and **Apply and Close** to save the configuration
3. [Import certificate](Managing-Truststore-Settings) if required

#### CyberArk

1. Fill in the required fields

    | Field                            | Description                                                                                                                                                                                      |
    |----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Name**                         | Unique identifier for the secret configuration in DBeaver.                                                                                                                              |
    | **CyberArk Server URL**          | URL of the Conjur OSS server (e.g., `https://conjur.example.com`).                                                                                                                               |
    | **Account**                      | Conjur tenant or organization account name (e.g., `myorg`).                                                                                                                                      |
    | **Username**                     | Conjur user ID used for authentication.                                                                                                                                                          |
    | **API Key**                      | API key associated with the Conjur user for `authn` login.                                                                                                                                       |
    | **Policy branch**                | Path to the policy namespace where secrets are stored (e.g., `dev/app`).                                                                                                                         |
    | **Trust Certificate** (Optional) | Trust the CyberArk server’s SSL certificate without manual import. Enable this if you're using a self-signed certificate or connecting to a server whose certificate isn't trusted by default.   |

     > For more details on authentication, policy structure, and SSL configuration, [CyberArk official documentation](https://docs.cyberark.com/portal/latest/en/docs.htm).

2. Click **OK** and **Apply and Close** to save the configuration
3. If required, [import the certificate](Managing-Truststore-Settings)

### Authentication types

#### Password authentication

Use a username and password to authenticate with the Vault server.

| Field        | Description                  |
|--------------|------------------------------|
| **Username** | Username for authentication. |
| **Password** | Password for authentication. |

#### Token authentication

Use an authentication token to access the Vault server.

| Field     | Description                                                |
|-----------|------------------------------------------------------------|
| **Token** | Authentication token required to access the Vault server.  |

#### OAuth2 configuration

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


#### Configuring JWT authentication

JWT authentication requires an external **Single Sign-On (SSO) provider** (e.g., Okta) because Vault does not generate
JWTs internally. It works with any **OpenID Connect (OIDC) provider** that issues JWT tokens.

This configuration happens on the Vault side and includes setting up authentication methods, validation rules, and role
mappings.

1. **Enable the JWT authentication method in Vault**

    - enable JWT authentication
    - configure JWT validation settings, such as issuer and audience

2. **Create a role in Vault**

    - vault does not assign roles automatically
    - use the [API](https://developer.hashicorp.com/vault/api-docs/auth/jwt#create-update-role) to create a role
    - define policies and specify claims for user identification

    a. **Configure role assignment in the SSO provider**
   
      - ensure your SSO provider includes user roles in the JWT
      
      > Use the SSO provider’s documentation to configure role claims.

    b. **Match the Vault Role Claim with a JWT claim**
   
      - the **Vault Role Claim** field should match the custom claim in the JWT token.
      - if it does not match, authentication will fail.

> See the [Vault documentation](https://developer.hashicorp.com/vault/docs/auth/jwt) for more details.

## Creating a connection  

1. Start [creating a connection](Create-Connection)
2. In the **Create Connection** wizard, go to the **Main** tab, choose secret provider configuration and enter the
   secret name in the **Secret parameters** field

    > **Note**: The secret name must match the name stored in your secret provider:
    >
    > - for **HashiCorp Vault**, use the full secret path - the mount path plus the secret name, for example, if the UI
        shows `Secrets / sample_databases / db / oracle`, use `sample_databases/db/oracle`
    > - for **AWS Secrets Manager**, use `your_secret_name`
    > - for **CyberArk Conjur**, use the full variable path, for example: `app/dev/db/password`. In Conjur, secret names
        reflect the full variable ID defined in your policy. For more details,
        see [Conjur variables](https://docs.cyberark.com/conjur-open-source/latest/en/Content/Policy/Variables.htm).

3. If the secret doesn’t include all required details (such as the `host` or `port`), enter them manually in the
   connection settings
4. Click the **Test Connection** button to verify your settings (if configured correctly, DBeaver will
   establish a connection using the **Secret Provider**)
5. Click **Finish** to save the connection