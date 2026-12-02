<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->

DBeaver has three password provider options:

- **Master password** - Protects sensitive data with a master password.
  [Learn more](Managing-Master-Password)  ![](images/commercial.png 'Available only in PRO')
- **Integrated security** – Uses your operating system’s security system to store passwords
  securely. [Learn more](Integrated-Security)
- **Automation (console)** – Allows automated tasks to run without password
  prompts. [Learn more](Automation-Security)  ![](images/commercial.png 'Available only in PRO')

> **Note**: For the Community Edition, Integrated Security is the only available option.

![](images/ug/Security-preferences.png)

<!-- PRO versions: [LE, EE, UE] start -->
<!--


## Default password provider

<!-- version 26.3 -->

New workspaces in Lite, Enterprise, and Ultimate editions use the available native operating system provider by default.
On Linux, new workspaces use the Master Password provider if Linux Keyring is unavailable.

Existing workspaces with saved secrets keep their current provider when it's available and supported.

> For information on operating system providers, see [Integrated security](Integrated-Security).

## Changing the password provider

1. Go to **Window -> Preferences -> General -> Security**.
2. Select your preferred provider.
3. Click **Apply** and follow prompts to confirm and update your settings.

## Enabling database secure password storage

> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.

By default, only global configuration settings are saved in secure storage. Otherwise, database credentials are kept in
local [configuration files](Configuration-files-in-DBeaver). To store database connection credentials securely:

1. In the **Security** tab, find the **Encrypted Data** section.
2. Check **Database connection credentials**.
3. Click **Apply**.

## Advanced mode

> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.

Use **Advanced mode** to gain full control over secure storage settings, including encryption preferences and management
of individual secured resources. 

1. Navigate to **Window -> Preferences -> General -> Security**.
2. In the **Encrypted data** section, click the **See what secured data was saved** button.

In the opened window:

  - The **Contents** tab allows you to:
    - Review the resources that are secured. This includes resources protected by the Master Password and those secured
      through integrated operating system (OS) security mechanisms.
    - Delete entries if necessary to remove security constraints from the resources.
  - The **Advanced** tab allows you to set the encryption algorithm for new storages.


-->
<!-- PRO versions: [LE, EE, UE] end -->