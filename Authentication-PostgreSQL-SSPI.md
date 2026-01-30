<!-- frontmatter client=Desktop description="Enable PostgreSQL SSO in DBeaver with SSPI authentication. Connect using Windows credentials for secure single sign-on access." te_description="Enable PostgreSQL SSO in DBeaver Team Edition with SSPI authentication. Connect using Windows credentials for secure single sign-on access." keywords="postgresql sso" -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
<!-- END doctoc -->

> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

DBeaver comes with SSPI (Security Support Provider Interface) authentication support, allowing secure access to
[PostgreSQL](Database-driver-PostgreSQL) databases. This authentication type enables Windows Single Sign-On (SSO),
allowing users to authenticate using their existing Windows account credentials.

![](images/auth_methods/SSPI/sspi-authentication-configuration.png)

## Settings

To configure SSPI authentication in DBeaver, follow these steps:

1. From the **Authentication** dropdown menu, select the **PostgreSQL SSPI** method.

2. For the authentication process, your system will utilize the relevant credentials automatically. On Windows systems,
   your current login credentials are used, and on non-Windows platforms that support GSSAPI, the integrated
   authentication system will apply.

    > **Note**: Your system (whether it's Windows or a non-Windows platform with GSSAPI support), and PostgreSQL
    > server must be correctly configured for SSPI authentication. If you encounter any issues during this process, please
    > follow the official [PostgreSQL documentation](https://www.postgresql.org/docs/current/sspi-auth.html).

3. Click **Test Connection** to confirm your settings. If the test is successful, your setup is complete.