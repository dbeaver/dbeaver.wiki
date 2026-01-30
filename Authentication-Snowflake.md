<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Database username/password authentication](#database-username/password-authentication)
- [SSO authentication](#sso-authentication)
- [Private key authentication](#private-key-authentication)
<!-- END doctoc -->

DBeaver supports Snowflake's password, SSO ![](images/commercial.png), and private key ![](images/commercial.png) authentication methods, giving you secure access to your [Snowflake](Snowflake) databases.

> For more details on Snowflake authentication, see [Snowflake documentation](https://docs.snowflake.com/en/user-guide).

## Database username/password authentication

To connect using your Snowflake username and password:

1. In the **Authentication** list, select **Username/Password**.
2. Enter your Snowflake **Username** and **Password**.
3. (Optional) Enter a **Role** if you use role-based access control (RBAC).
4. (Optional) In **Authenticator**, choose the authenticator name (default is `snowflake`).

    > **Tip**: Use `externalbrowser` for SSO-based login.

5. Click the **Test Connection** button to verify your settings.

## SSO authentication

> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

To connect using Snowflake SSO:

1. In the **Authentication** list, select **SSO (Browser)**.
2. Enter your Snowflake **Username**.
3. (Optional) Enter a **Role** if you use RBAC.
4. Click the **Test Connection** button to verify your settings.

## Private key authentication

> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

To connect using a private key:

1. In the **Authentication** list, select **Private key**.
2. Enter your Snowflake **Username**.
3. Upload your **Private key** file or paste the key.
4. Enter the **Key password** for your private key.
5. (Optional) Enter a **Role** if you use RBAC.
6. Click the **Test Connection** button to verify your settings.