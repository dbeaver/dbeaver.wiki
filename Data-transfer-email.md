<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.
<!-- START doctoc -->
#### Table of contents
- [SMTP profile configuration](#smtp-profile-configuration)
- [Setting up data transfer](#setting-up-data-transfer)
- [Authorization troubleshooting](#authorization-troubleshooting)
<!-- END doctoc -->
DBeaver offers a way to send data exported via [Data Transfer](Data-transfer) by email.

## SMTP profile configuration

First, you'll need to add an SMTP profile to send the email. Go to <kbd>Window</kbd> &rArr; <kbd>Preferences</kbd> &rArr; <kbd>General</kbd> &rArr; <kbd>Mail</kbd> and create a new profile.

Parameters <kbd>Host</kbd> and <kbd>Port</kbd> may depend on the mail service you use. Use the latter if the service offers SSL and TLS ports. Gmail, for example, uses host `smtp.gmail.com` and port `587`. An example of a configured profile:

![](images/ug/data-transfer/mail-smtp-configuration.png)

Then you can use the <kbd>Test connection</kbd> button to verify that the host and credentials are valid.

Please take a look at the [troubleshooting](#authorization-troubleshooting) section for more information on resolving common authorization problems.

## Setting up data transfer

After configuring at least one [SMTP profile](#smtp-profile-configuration), you are able to set up the email
notification for data transfer. To do this, follow these steps:

1. Create an [export task](Data-transfer#export-data).
2. Navigate to the **Output** page.
3. Ensure the **Send results by E-mail** option is checked.
4. Click the **Configure** button to set up email details.

![](images/ug/data-transfer/mail-configuration.png)

Within the email configuration, define the following settings:

| Setting                                    | Description                                                                   |
|--------------------------------------------|-------------------------------------------------------------------------------|
| **Send success reports**                   | Sends an email upon successful completion of a task.                          |
| **Don't attach produced files**            | Excludes the output files from the email notification.                        |
| **Don't send if produced files are empty** | Prevents sending an email when the output files have no data.                 |
| **Send failure reports**                   | Notifies by email if a task encounters a failure.                             |
| **Bypass server certificate verification** | Disables server certificate validation, useful for self-signed certificates.  |

Once the task runs, the recipients you configure will receive an email. The email will contain the exported file in the
selected format if the appropriate options are enabled.

## Authorization troubleshooting

You may face various problems while setting up a new SMTP profile.

Several common errors when using Gmail and solutions for them are described below:

- `535-5.7.8 Username and Password not accepted`. Check that the username and password are correct. If you are confident that you have entered valid credentials, then try creating an app password.<br>Read more at https://support.google.com/accounts/answer/185833
- `534-5.7.9 Application-specific password required`. You have two-factor authorization enabled. You will need to generate a special password for DBeaver to use.<br>Read more at https://support.google.com/accounts/answer/185833

There were also several cases when the antivirus would block DBeaver from sending an email.