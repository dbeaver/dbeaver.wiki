<!-- frontmatter client=Desktop description="How to get and activate a DBeaver license: import from email, personal account, or on startup." -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Import from email](#import-from-email)
- [Import from the personal account](#import-from-the-personal-account)
- [Activate paid subscription](#activate-paid-subscription)
  - [First-time activation on startup](#first-time-activation-on-startup)
  - [Insert the license key into the License Manager](#insert-the-license-key-into-the-license-manager)
  - [Import on startup](#import-on-startup)
  - [License Manager](#license-manager)
- [Troubleshooting](#troubleshooting)
  - [Unable to activate a monthly subscription license](#unable-to-activate-a-monthly-subscription-license)
<!-- END doctoc -->


> **Note**: If you installed DBeaver from Microsoft Store, your license is managed differently.
> See [Microsoft Store license](Microsoft-Store-License).

DBeaver offers the following activation options:

- **[Free 2-week trial](https://dbeaver.com/trial/)**: explore all features before buying.
- **[Paid subscription](https://dbeaver.com/buy/)**: a subscription for commercial use.
- **[Academic license](https://dbeaver.com/academic-license/)**: free access for students and teachers.
- **[Early Access Program (EAP)](Early-Access-Program-license)**: access to pre-release builds.

After your license is issued, you'll receive the license key by email. It's also available in your personal account on
our [website](https://dbeaver.com/). You can import the key directly [from the email](#import-from-email)
or [from your personal account](#import-from-the-personal-account). From the personal account, you can also assign
license managers, monitor usage, and reassign a license.

> For information on managing licenses in your account, see [License management in the user portal](License-Management-in-the-User-Portal).

## Import from email

1. Copy-paste the license key

    ![](images/license/mail.png)

    > **Note**: You need to copy-paste the full license text (not just the license ID). The license text starts with “–” and
    > ends with “==” characters.

    Sometimes an email client can corrupt the formatting of the license key that can cause an error.

    ![](images/license/error.png)

    Therefore, you need to import your license key from your personal account on our site https://dbeaver.com/signin/.

2. [Insert the copied license key](#activate-paid-subscription) to License Manager in DBeaver

## Import from the personal account

1. [Sign in](https://dbeaver.com/signin/)

2. Open the **Licenses** tab, where you can find all your licenses

    ![](images/license/tab.png)

3. Click the license ID link. Here you can find your license status, type, maintenance period, and end support date

    ![](images/license/details.png)

4. At the bottom of the page you can find the license key required to start using DBeaver. There are two
   options how to copy your license key from the personal account:

    - press the **COPY TO CLIPBOARD** button, then press **OK**. The license text will be copied to the clipboard

        ![](images/license/lic-copy.png)

    - press the **DOWNLOAD LICENSE** button, then press **OK**. The `.txt` file with your license key will be downloaded
       to your download folder. The file name is License ID, e. g. `DB-841MRZHY-ZH54`.

        ![](images/license/lic-download.png)

5. [Insert the copied license key](#activate-paid-subscription) to License Manager in DBeaver

## Activate paid subscription

Activate your license either during the first startup or when you need to add or replace a license key in an already
activated installation. The steps differ depending on whether a license is already present.

### First-time activation on startup

Use this option when you start DBeaver for the first time and no license is installed yet.

1. Start DBeaver. The **No license found** dialog opens automatically.
2. Select **Import license**.
3. Insert your license key:

    - If you copied the license key to the clipboard, press the **Paste** button and then **Import**. 
    - If you downloaded a `.txt` file with the license key, press the **Load** button and then select the file from Downloads. The license key will be pasted automatically.

4. Click **Import**.

> **Tip**: This flow is intended for initial activation. For renewals or replacing an existing license, use the License
> Manager described below.

### Insert the license key into the License Manager

Use this option to renew an existing license, replace it with a different one, or add a new license to an already
activated installation.

1. Go to **Help -> DBeaver License Info** in DBeaver.
2. Open the License Manager.

    ![](images/license/information.png)

3. Press the **Import** button to paste your license key.

    ![](images/license/lic-import.png)

    - If you copied the license key to the clipboard, press the Paste button and then Import. 
    - If you downloaded a `.txt` file with the license key, press the Load button and then select the file from Downloads. The license key will be pasted automatically.

4. Press the Import button and your license will be added to the License Manager.

    ![](images/license/manager.png)

### Import on startup

If you want DBeaver to detect the license file automatically (for example, when deploying on multiple machines),
you can place the license file in a predefined location before the first launch.  

> For details, see [License Administration](License-Administration).

### License Manager

License Manager provides you with the following information about your licenses:

- **License ID** – e.g. `DB-841MRZHY-ZH54`
- **License type** – Trial, Academic, Subscription, or Standard
- **Version**
- **License owner’s name and company**
- **Owner’s email**
- **Issue time** – date of initial purchase
- **End time** – date the license expires
- **Number of users** – single user or multi-user license
- **Support period** – duration of access to support system and updates
- **State** – valid or expired

![](images/license/manager.png)

## Troubleshooting

### Unable to activate a monthly subscription license

A monthly subscription requires internet access on the workstation for the first activation and each prolongation.

If you do not have an active internet connection or work behind a corporate firewall while importing the Subscription
license, the following error can appear:

```
Invalid subscription
Can`t find the subscription information for license ‘DB-841MRZHY-ZH54’.
Check your internet connection and/or firewall settings and restart the application.
```

In this case, you need to check that DBeaver has internet access. If you're behind a firewall, you may need to
configure a proxy. The UI option might not be available in such cases. For instructions,
see [Configure proxy using system files](Proxy-configuration#configure-proxy-using-system-files).