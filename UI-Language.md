<!-- frontmatter client=Desktop te_description="Change the UI language in Team Edition desktop. Set your preferred interface language for menus, dialogs, and all application elements." description="How to change DBeaver language: select your preferred interface language in preferences or edit the configuration file." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Changing interface language in preferences](#changing-interface-language-in-preferences)
- [Changing interface language in configuration file](#changing-interface-language-in-configuration-file)
- [Supported languages](#supported-languages)
<!-- END doctoc -->


The interface language of DBeaver can be customized to suit your preferences. There are two methods to achieve this:

## Changing interface language in preferences

1. Navigate to **Window -> Preferences -> User Interface**.

    ![](images/ug/UI-Language-Preferences.png)

2. Choose your desired language from the drop-down menu.

3. Click the **Apply and Close** button to save your settings.

**Note**: If DBeaver is installed in a directory without write permissions, you may not be able to change the language
directly through the interface. If this occurs, please proceed to modify the configuration file as described below.

## Changing interface language in configuration file

1. Locate the `dbeaver.ini` file.

    > **Tip**: Detailed instructions on finding `dbeaver.ini` are available
    > in [our article](Configuration-files-in-DBeaver#how-to-locate-the-dbeaver-ini).

2. Using a text editor, open this file to make changes.

3. Insert the following lines above the `-vmargs` line:

```
-nl
XX
```

Replace `XX` with the language code from the list below:

## Supported languages

| Language                | Code    |
|-------------------------|---------|
| **English**             | `en`    |
| **Arabic**              | `ar`    |
| **French**              | `fr`    |
| **German**              | `de`    |
| **Italian**             | `it`    |
| **Japanese**            | `jp`    |
| **Korean**              | `ko`    |
| **Portuguese (BR)**     | `pt_BR` |
| **Romanian**            | `ro`    |
| **Russian**             | `ru`    |
| **Simplified Chinese**  | `zh`    |
| **Spanish**             | `es`    |
| **Traditional Chinese** | `tw`    |
| **Ukrainian**           | `uk`    |