<!-- frontmatter client=Desktop description="How to install DBeaver using the snap package on Linux, including interface permissions and known issues." -->
<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Connect interfaces](#connect-interfaces)
- [Troubleshooting](#troubleshooting)
<!-- END doctoc -->


To install the `dbeaver-ce` snap package with the stable release:

```snap install dbeaver-ce --stable```

## Connect interfaces

1. To see all `dbeaver-ce` snap connections:

   ```snap connections dbeaver-ce```

2. Then connect what you need. For example:

   ```snap connect dbeaver-ce:ssh-keys``` to access private keys

> You can also manage permissions in Ubuntu Software under dbeaver-ce - Permissions:
> 
> ![](https://user-images.githubusercontent.com/46003534/172124852-bee2766f-fcee-4deb-9cab-7d132dc02aae.png)

## Troubleshooting

There's a known issue with opening the browser and GIS maps via the `dbeaver-ce` snap package. The app crashes with:

`SWT WebKitGDBus: error creating DBus server Error binding to address (GUnixSocketAddress): Permission denied`
`SWT WebKit: error initializing DBus server, dBusServer == 0`

> Snapcraft forum topic: https://forum.snapcraft.io/t/classic-confinement-for-dbeaver-ce/27502

Until the issue is fixed, run `dbeaver-ce` directly from: ```/snap/dbeaver-ce/current/usr/share/dbeaver-ce/dbeaver``` 