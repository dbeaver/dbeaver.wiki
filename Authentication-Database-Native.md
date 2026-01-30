<!-- frontmatter client=Desktop description="Set up database native authentication in DBeaver. Enter username and password credentials to connect securely to your database." te_description="Set up database native authentication in DBeaver Team Edition. Enter username and password credentials to connect securely to your database." keywords="database native" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
<!-- END doctoc -->


DBeaver includes support for Database username/password authentication, enabling secure connections to your databases.

![](images/auth_methods/Database_Native/database-native-authentication-configuration.png)

## Settings

Here are the steps to configure Database username/password authentication:

1. From the **Authentication** dropdown menu, select the **Username/Password** method.

2. Enter the username and password that are associated with your database in the **Username** and **Password** fields
   respectively.

    > **Tip**: If you check the **Save credentials locally** option, you will not be asked to input your credentials every
    > time you connect.

3. Once you have input your credentials, click the **Test Connection** button to verify your settings. If everything is 
   configured correctly, DBeaver should now be able to connect to your database using the username/password
   authentication method.