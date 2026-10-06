<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Deleting the password](#deleting-the-password)
<!-- END doctoc -->


Integrated security keeps secure-storage data at `DBeaverData/secure/secure_storage`. Your operating system's
built-in keyring protects the generated, user-specific master password/key that unlocks this encrypted storage. Database
credentials remain in DBeaver's encrypted storage and aren't stored directly in the OS keyring. Only users who can log
into the operating system account can access the secure storage.

For more information on setting up integrated security, refer to your operating system's documentation:

- [OS X Keystore](https://support.apple.com/guide/keychain-access/welcome/mac)
- [Windows Integration](https://support.microsoft.com/en-us/windows/accessing-credential-manager-1b5c916a-6a16-889f-8581-fc16e8165ac0)
- Linux Integration (varies by distribution)

## Deleting the password

1. Navigate to **Window -> Preferences -> General -> Security -> Secure Storage**.
2. Select the **Contents** tab and click **Delete**.
3. Confirm your action when prompted.
4. Restart DBeaver to apply the changes.

> **Warning**: Deleting the password will permanently erase all saved credentials.