<!-- frontmatter client=Desktop description="Discover secure MongoDB authentication options in DBeaver PRO. Protect your data and access databases confidently." -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
<!-- END doctoc -->

DBeaver is fully compatible with the MongoDB authentication method, offering you a secure way to access
your [MongoDB](MongoDB) databases.

![](images/auth_methods/MongoDB/mongodb-authentication-configuration.png)

## Settings

Here are the steps to configure MongoDB authentication:

1. From the **Authentication** dropdown menu, select the **MongoDB authentication** method.

2. From the **Mechanism** dropdown menu, select an option. The following table outlines the available authentication
   mechanisms:

    | Mechanism         | Description                                                                                                                                 |
    |-------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
    | **SCRAM-SHA-1**   | A password-based authentication mechanism using SHA-1 hashing algorithm. Suitable for securing data transmissions.                          |
    | **SCRAM-SHA-256** | An upgraded version of `SCRAM-SHA-1`, using the stronger `SHA-256` hashing algorithm. Offers enhanced security.                             |
    | **MONGODB-CR**    | A protocol specific to MongoDB, utilizing a challenge-response mechanism for authentication.                                                |
    | **PLAIN**         | A simple, unencrypted password-based authentication mechanism. Not recommended for production environments due to security vulnerabilities. |
    | **GSSAPI**        | Based on the Kerberos protocol, this mechanism offers secure password authentication.                                                       |
    | **MONGODB-X509**  | A certificate-based authentication mechanism that validates the client's `X.509` certificates.                                              |
    | **NONE**          | No authentication is required. This method should only be used in secure, isolated environments.                                            |

    You can read more about these mechanisms on the [MongoDB documentation](https://www.mongodb.com/docs/drivers/go/current/fundamentals/auth/) page.

3. Fill in the **Source** field if necessary.

4. Enter the username and password in the **Username** and **Password** fields respectively.

    > **Tip**: If you check the **Save credentials locally** option, you will not be asked to input your credentials every
    > time you connect.

5. Once you have input your credentials, click the **Test Connection** button to verify your settings. If everything is
   configured correctly, DBeaver should now be able to connect to your database using the MongoDB authentication method.