<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.
<!-- START doctoc -->
#### Table of contents
- [Configuration options](#configuration-options)
  - [Environment variable](#environment-variable)
  - [Password file](#password-file)
- [Removing automation security](#removing-automation-security)
  - [Remove the environment variable](#remove-the-environment-variable)
  - [Delete the password file](#delete-the-password-file)
<!-- END doctoc -->

Automation security is required for tasks running from the command line or scripts. Without it, tasks fail because
**Master password** and **Integrated security** require an active user session to unlock credentials - they don’t work in
headless mode. This impacts any automation that accesses secured data, such as email sending or background query
execution.

To use automation security:  

1. Navigate to **Window -> Preferences -> General -> Security**.
2. Under **Encryption Method**, select **Automation (console)**.
3. Click **Apply and Close** to save the changes.
4. [Configure password storage](#configuration-options) – Use environment variables or a password file to provide
   credentials.

> **Warning**: Automation security is less secure, as local credentials can be decrypted by anyone with access to the
> machine. Only enable it on controlled machines where task execution is critical.

## Configuration options

You can provide a password in one of the following ways:

### Environment variable

Store the password in memory by setting the `DBEAVER_MASTER_PASSWORD` environment variable. To configure:

1. Open a terminal or command prompt.
2. Set the environment variable:
   - On Windows (PowerShell):  
     ```powershell
     $env:DBEAVER_MASTER_PASSWORD="your_password"
     ```
   - On macOS/Linux:  
     ```sh
     export DBEAVER_MASTER_PASSWORD="your_password"
     ```

### Password file

Store the password in a file and reference it using `DBEAVER_MASTER_PASSWORD_PATH`. To configure:

1. Create a text file containing the password.
   ```sh
   echo "your_password" > /path/to/password_file
   ```
2. Set the environment variable to point to the file:
   - On Windows (PowerShell):  
     ```powershell
     $env:DBEAVER_MASTER_PASSWORD_PATH="C:\path\to\password_file"
     ```
   - On macOS/Linux:  
     ```sh
     export DBEAVER_MASTER_PASSWORD_PATH="/path/to/password_file"
     ```
3. Ensure the password file has restricted permissions:
   ```sh
   chmod 600 /path/to/password_file
   ```

## Removing automation security

To remove stored automation security credentials, follow these steps:

### Remove the environment variable

If you stored the password using an environment variable, delete it:

- On Windows (PowerShell):  
  ```powershell
  Remove-Item Env:DBEAVER_MASTER_PASSWORD
  ```
- On macOS/Linux:  
  ```sh
  unset DBEAVER_MASTER_PASSWORD
  ```

### Delete the password file

If you stored the password in a file, delete it securely:

- On Windows:  
  ```powershell
  Remove-Item "C:\path\to\password_file"
  ```
- On macOS/Linux:  
  ```sh
  rm -f /path/to/password_file
  ```

After removing automation security, restart DBeaver to apply the changes.