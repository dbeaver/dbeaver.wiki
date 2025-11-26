<!-- frontmatter client=Desktop te_description="Configure SSL connections in DBeaver Team Edition. Set up secure database access, import certificates, and test encrypted connections." description="Learn how to set up SSL configuration, import an SSL certificate, and troubleshoot issues." keywords="dbeaver ssl, dbeaver ssl certificate, dbeaver ssl connection" headline="DBeaver Documentation | SSL Configuration" search.boost=4 -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Setting up SSL configuration](#setting-up-ssl-configuration)
- [Setting up SSL configuration via Driver properties](#setting-up-ssl-configuration-via-driver-properties)
- [Troubleshooting SSL issues](#troubleshooting-ssl-issues)
- [Import custom certificates](#import-custom-certificates)
- [Oracle SSL configuration](#oracle-ssl-configuration)
<!-- END doctoc -->


DBeaver supports the ability to establish connections using Secure Socket Layer (SSL), a protocol for creating
authenticated and encrypted links between networked computers.

> **Note**: SSL parameters are optional and should only be specified if required by your server configuration. 

## Setting up SSL configuration

To set up **SSH**, you need to configure the following settings:

1. Start [creating a new connection](Create-Connection).
2. Click on the plus (![](images/plus-button.png)) button and select **SSL**.

    ![](images/ug/network/ssl/ssl-configuration-select-ssl.png)

3. After selecting, an **SSL** tab will appear in the menu at the top.

    ![](images/ug/network/ssl/connection-ssl.png)

4. In the **SSL** tab, enter the necessary configuration details:

    | Parameter                                    | Description                                         |
    |----------------------------------------------|-----------------------------------------------------|
    | **CA Certificate**                           | Path to the Certificate Authority (CA) certificate. |
    | **Client Certificate**                       | Path to the client's public key certificate.        |
    | **Client Private Key**                       | Path to the client's private key.                   |
    | **Keystore**                                 | Path to the keystore file.                          |
    | **Keystore Password**                        | Password for the keystore.                          |
    | **Certificate hostname**                     | Expected hostname in the certificate.               |
    | **SSL Mode**                                 | Desired security level for SSL.                     |
    | **SSL Factory**                              | Provide SSLSocketFactory factory class name.        |
    | **Cipher suites (optional)**                 | Specific cipher suites to use.                      |
    | **Skip host name validation**                | Whether to bypass hostname validation.              |
    | **Use self signed certificate (non-secure)** | Acceptance of self-signed certificates.             |
    | **Force TLS 1.2**                            | Enforce using TLS version 1.2.                      |
    | **Verify server certificate**                | Ensures the server certificate is valid.            |
    | **Allow public key retrieval**               | Allows the retrieval of the server's public key.    |

    > **Note**: The availability of these parameters can vary depending on the database. Check the SSL tab for your
    > database within the **Connection settings** for any specific options.

5. After configuring settings, click on **Test Configuration** button to test whether all parameters are valid.

> **Tip**: Use [network profiles](Network-profiles) to save and reuse your settings across multiple connections.

## Setting up SSL configuration via Driver properties

For some databases, an alternative method to configure SSL settings is available through the **Driver properties** tab.
This approach allows access to additional or driver-specific SSL options that may not be present in the main SSL tab:

1. Select the **Driver properties** tab within the **Connection settings**.

    ![](images/ug/network/ssl/ssl-driver-properties-configuration.png)

2. Look for properties prefixed with `ssl`, such as `sslResponseTime`, `sslfactoryarg`, `sslhostnameverifier`, etc.
   Configure the necessary properties according to your database and server requirements.

3. If all other necessary connection settings are configured, complete the setup by clicking **Finish**, or test the
   configuration by clicking **Test Connection** to ensure that SSL is functioning correctly.

## Troubleshooting SSL issues

If you encounter a `Pkix path building failed` error, it may be due to incorrect SSL configurations. A common resolution
is to consider ignoring host name validation, an option available for some databases in the **SSL** tab of the Connection
settings, which can help bypass common SSL errors.

## Import custom certificates

Learn how to import custom root and certificate authority (CA) certificates into DBeaver.
See [Import custom certificates](Import-SSL-Certificates) for detailed instructions.

## Oracle SSL configuration

Learn how to set up SSL connections for Oracle databases, including wallet creation and configuration steps.
See [SSL for Oracle](SSL-Configuration-Oracle) for the full guide.