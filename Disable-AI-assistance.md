<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Temporary disable](#temporary-disable)
- [Permanent disable](#permanent-disable)
<!-- END doctoc -->


## Temporary disable

To turn off AI Assistant temporary:

1. Navigate to **Window -> Preferences -> AI**.
2. Deselect **Enable AI integration**.

## Permanent disable

Admins can use this method to turn off AI Assistant by default during installation. Once this feature is permanently
disabled, it cannot be re-enabled via **Preferences**.

To turn off AI Assistant permanently:

- Use the system variable by setting `DBEAVER_AI_DISABLED` to `true`.
- Or, add `-Dai.disabled=true` to the `dbeaver.ini` file.

> **Tip**: Detailed instructions on finding `dbeaver.ini` are available
> in [our article](Configuration-files-in-DBeaver#how-to-locate-the-dbeaver-ini).