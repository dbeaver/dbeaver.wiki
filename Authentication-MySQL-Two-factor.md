<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
- [How to Use](#how-to-use)
<!-- END doctoc -->

> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

In addition to username/password authentication, DBeaver also provides an option for Two-Factor Authentication (2FA). This
feature requires a secondary password, offering enhanced security for database connections.

![](images/auth_methods/Two_factor/mysql-twofactor-authentication-configuration.png)

## Settings

To set up Two-Factor Authentication with a secondary password, please refer to the official MySQL
documentation: [Multi-Factor Authentication](https://dev.mysql.com/doc/refman/8.0/en/multifactor-authentication.html).

## How to Use

When Two-Factor Authentication is enabled, you need to enter the secondary password along with your primary credentials:

1. In the **Authentication** dropdown menu, choose the **Two-factor authentication** method.

    > **Tip**: If you check the **Save credentials locally** option, you will not be asked to input your credentials every time you connect.

2. Input your **Username** and **Password** associated with your database.

3. Click the **Test Connection** button or attempt to connect to the database.

4. A window for the **Secondary Password** will appear. Enter your secondary password.

    ![](images/auth_methods/Two_factor/two-factor-window.png)

5. If all details are correct, DBeaver will establish a connection using both your primary and secondary passwords.