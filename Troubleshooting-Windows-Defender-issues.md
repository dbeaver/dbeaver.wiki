<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Startup symptoms and cause](#startup-symptoms-and-cause)
- [How to fix it](#how-to-fix-it)
<!-- END doctoc -->


Windows Defender can slow down DBeaver startup on Windows systems. Real-time scanning checks each file the
application loads on launch - including `JAR` files, plugins, and your workspace. This can introduce a noticeable delay
before the app becomes responsive.

> **Tip**: Recent versions of DBeaver show a pop-up when Windows Defender affects startup time.

## Startup symptoms and cause

At startup, DBeaver loads many small files. Windows Defender may scan them in real time and pause the launcher
until the check finishes.

Common signs:

- slow or delayed startup
- a pause before the splash screen appears

## How to fix it

To improve launch speed on Windows, disable the Windows Defender startup check. For details,
see [Disable Windows Defender pop-up](Admin-Manage-Preferences#disable-windows-defender-pop-up).