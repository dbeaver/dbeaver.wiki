<!-- frontmatter client=Desktop description="Connect to LDAP and Active Directory in DBeaver. Configure the connection, browse directory entries, and query read-only directory data." te_description="Connect to LDAP and Active Directory in Team Edition desktop. Configure the connection, browse directory entries, and query read-only directory data." keywords="dbeaver ldap driver, active directory, ldap browser, ldap jdbc driver" status=new -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- version 26.3 -->
> **Note**: This driver is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [LDAP specialty](#ldap-specialty)
- [Setting up](#setting-up)
- [LDAP connection settings](#ldap-connection-settings)
  - [Connection details](#connection-details)
- [LDAP driver properties](#ldap-driver-properties)
  - [Use an LDAP URL](#use-an-ldap-url)
- [Secure connection configurations](#secure-connection-configurations)
- [Secure Storage with Secret Providers](#secure-storage-with-secret-providers)
- [Powering LDAP with DBeaver](#powering-ldap-with-dbeaver)
- [LDAP database objects](#ldap-database-objects)
  - [View multivalue attributes](#view-multivalue-attributes)
  - [Navigate through DN references](#navigate-through-dn-references)
- [Query LDAP data](#query-ldap-data)
- [LDAP additional features in DBeaver](#ldap-additional-features-in-dbeaver)
<!-- END doctoc -->

This guide provides instructions on how to set up and use LDAP with DBeaver.

To connect to LDAP, enter **LDAP** in the search field on the initial **Connect to a database** page, then select the
**LDAP** data source. For information on creating a connection, see [Create connection](Create-Connection).

![](images/database/ldap/ldap-driver.png)

> **Important**: In DBeaver, LDAP is read-only.

## LDAP specialty

LDAP (Lightweight Directory Access Protocol) is a protocol for reading directory services, such as OpenLDAP and
Microsoft Active Directory. A directory stores entries, such as users, groups, and computers, in a tree. Each entry has a
unique distinguished name (DN), for example `uid=alice,ou=people,dc=example,dc=org`.
The driver maps the directory to a relational model. Each object class, such as `inetOrgPerson`, is a table, and each
attribute, such as `cn` or `mail`, is a column. An attribute with several values is returned as an array. An attribute
that holds a distinguished name is displayed as a reference that you can open. The **Base DN** limits the part of the
tree that the driver reads.

By default, the driver shows only common object classes. To change this, use the `showOnlyCommonObjectClasses` driver
property.

> For more details, see the [OpenLDAP documentation](https://www.openldap.org/doc/) and the
> [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services).

## Setting up

Configure a direct connection to LDAP and add any required network settings, such as SSH, proxy, or SSL.

## LDAP connection settings

Use the **Main** tab to configure the connection. The LDAP driver supports LDAP and LDAPS connections.

![](images/database/ldap/ldap-connection-main.png)

| Field                     | Description                                                                              |
|---------------------------|------------------------------------------------------------------------------------------|
| **Connect by (Host/URL)** | Choose whether to connect using a host or a URL                                          |
| **Host**                  | Enter the LDAP server host name or IP address                                            |
| **Port**                  | Enter the LDAP server port. The default LDAP port is `389`                               |
| **Base DN**               | Enter the distinguished name that limits the directory tree, such as `dc=example,dc=org` |
| **Username**              | Enter the username required by the LDAP server                                           |
| **Password**              | Enter the password required by the LDAP server                                           |
| **Connection Details**    | Provide [additional connection details](#connection-details) if necessary                |
| **Driver Name**           | This field will be auto-filled based on your selected driver type                        |
| **Driver Settings**       | Configure [LDAP driver properties](#ldap-driver-properties) if necessary                 |

### Connection details

The **Connection Details** section in DBeaver lets you customize the LDAP connection. This includes the
**Connections View**, security restrictions, filters, connection initialization, and shell commands. For detailed
guidance, see the following articles:

- [Connection details](Create-Connection#connection-details)
- [Connections](Database-Navigator)
- [Security restrictions](Managing-security-restrictions-for-database-connection)
- [Filters](Configure-Filters)
- [Connection initialization](Configure-Connection-Initialization-Settings)
- [Shell commands](Working-with-Shell-Commands-in-DBeaver)

## LDAP driver properties

Use the **Driver properties** tab to configure the following properties:

![](images/database/ldap/ldap-driver-properties.png)

| Property                      | Description                                             |
|-------------------------------|---------------------------------------------------------|
| `baseDN`                      | Sets the base distinguished name for directory searches |
| `connectTimeout`              | Sets the connection timeout                             |
| `readTimeout`                 | Sets the read timeout                                   |
| `queryTimeout`                | Sets the query timeout                                  |
| `pageSize`                    | Sets the number of entries requested in each page       |
| `maxRows`                     | Limits the number of rows returned                      |
| `maxBufferBytes`              | Limits the result buffer size                           |
| `binaryAttributes`            | Lists attributes that the driver reads as binary values |
| `showOnlyCommonObjectClasses` | Shows only common object classes when enabled           |

### Use an LDAP URL

Use the following URL formats when you configure the connection manually:

```text
jdbc:dbeaver:ldap://<host>:<port>/<base_dn>
jdbc:dbeaver:ldaps://<host>:<port>/<base_dn>
```

For example:

```text
jdbc:dbeaver:ldap://ldap.example.org:389/dc=example,dc=org
```

Use `ldaps` and the LDAP server's TLS port when the server requires an encrypted connection.

## Secure connection configurations

Configure secure access to LDAP with the available network settings. For information on each configuration, see the
following articles:

- [SSH](SSH-Configuration)
- [Proxy](Proxy-configuration)
- [SSL](SSL-Configuration)
- [Kubernetes](Kubernetes-configuration)
- [AWS SSM](AWS-SSM-Configuration)

## Secure Storage with Secret Providers

DBeaver supports various cloud-based secret providers to retrieve database credentials. For detailed setup
instructions, see [Secret Providers](Secret-Providers).

## Powering LDAP with DBeaver

The LDAP driver provides a read-only directory browser and exposes object classes as relational tables.

## LDAP database objects

After you connect, expand the **Directory tree** folder in the Connections tree. The driver shows the directory
hierarchy as entries organized by distinguished name.

![](images/database/ldap/ldap-directory-tree.png)

Each entry contains the following groups:

- **Entries** - child entries in the directory.
- **Attributes** - attributes and their values.

Select an entry to view its distinguished name and object classes in the Properties Editor. The driver represents object
classes as relational tables and attributes as columns.

### View multivalue attributes

The driver displays an attribute with multiple values as an array. Select the attribute to view its individual values.

### Navigate through DN references

When an attribute contains a distinguished name from the configured directory base, DBeaver displays it as a
reference. Open the reference to navigate to the linked entry.

## Query LDAP data

The LDAP driver supports read-only `SELECT` queries with a `WHERE` clause. Use an object class as the table name and an
attribute as the column name.

For example, query users from an `inetOrgPerson` object class:

```sql
SELECT cn, mail, uid
FROM inetOrgPerson
WHERE uid = 'alice';
```

To return all available attributes for an object class, use an asterisk:

```sql
SELECT *
FROM inetOrgPerson;
```

Use the `WHERE` clause to filter entries before DBeaver displays the result.

## LDAP additional features in DBeaver

DBeaver provides additional features compatible with LDAP, but not exclusive to it:

| Category           | Feature                                         |
|--------------------|-------------------------------------------------|
| Data Transfer      | [Data Export](Data-export)                   |