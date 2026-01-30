<!-- frontmatter client=Desktop description="Configure SSH tunnels in DBeaver for secure database access with authentication and port forwarding." te_description="Configure SSH tunnels in DBeaver Team Edition for secure database access with authentication and port forwarding." keywords="dbeaver ssh tunnel" -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Configure SSH tunnels](#configure-ssh-tunnels)
  - [Configuring Jump servers](#configuring-jump-servers)
    - [Practical use](#practical-use)
  - [Advanced settings](#advanced-settings)
    - [Port Forwarding](#port-forwarding)
    - [SSH and URL based connections](#ssh-and-url-based-connections)
  - [SSH shared tunnels](#ssh-shared-tunnels)
    - [SSH tunnel sharing criteria](#ssh-tunnel-sharing-criteria)
<!-- END doctoc -->


Sometimes the database cannot be accessed directly, in such cases you can use the SSH tunnel. The SSH or Secure Shell is a network communication protocol that allows two computers to communicate and encrypts the shared data. 

DBeaver supports the following SSH authentication methods:

- Username/password
- Public key authentication
- Agent authentication

Available agent authentication implementations:

- [pageant](https://www.digitalocean.com/community/tutorials/how-to-use-pageant-to-streamline-ssh-key-authentication-with-putty) _(Windows only)_
- [ssh-agent](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

> **Note**: You have to run the agent first before connecting to the database in DBeaver.

## Configure SSH tunnels

To set up **SSH**, you need to configure the following settings:

1. Start [creating a new connection](Create-Connection).
2. Click on the plus (![](images/plus-button.png)) button and select **SSH**.

    ![](images/ug/network/ssh/ssh-configuration-select-ssh.png)

3. After selecting, an **SSH** tab will appear in the menu at the top.

    ![](images/ug/network/ssh/ssh-configuration.png)

4. In the **SSH** tab, enter the necessary configuration details:

    | Field                            | Description                                                                |
    |----------------------------------|----------------------------------------------------------------------------|
    | **Host/IP**                      | Remote server address. Use IP or hostname (e.g. `192.168.0.10`, `myhost`). |
    | **Port**                         | SSH port (default is `22`).                                                |
    | **User name**                    | Your SSH username.                                                         |
    | **Authentication method**        | Choose how to authenticate: `Password`, `Public Key`, or `Agent`.          |
    | **Password** (optional)          | Enter your SSH password.                                                   |
    | **Save credentials** (optional)  | Enable this to store credentials securely.                                 |

5. After configuring settings, click on **Test tunnel configuration** button to test whether all parameters are valid.

6. Set the host in **Main** tab to `localhost`. This tells the database connection to use the remote server
   accessed via SSH, but tunnel I/O through your local machine.

> **Tip**: Use [network profiles](Network-profiles) to save and reuse your settings across multiple connections.

### Configuring Jump servers

DBeaver allows the use of Jump servers, also known as Gateway hosts. This feature is essential when the direct access to
a target machine is not possible from your local machine, and a gateway server is required for connection.

![](images/ug/network/ssh/jump-server-configuration.png)

To add a jump server:

1. Ensure **Use SSH Tunnel** is checked.
2. Expand the **Jump servers** group.
3. Specify your target in the **Settings** section.
4. Click on the **Create new jump host** button ![](images/ug/network/ssh/Create-new-jump-host-button.png) to add your
   first jump server configuration.

Repeat step 3 for each additional jump host you need to add, configuring each one within the **Settings** section.

#### Practical use
Imagine you have the following situation: your database is located on remote machine with IP address `100.100.100.100` and which is accessible through SSH. You cannot access this IP directly from your machine because of your network settings or firewall, but you can access other machines with the IP address `200.200.200.200` through SSH and which **is able** to access the desired remote machine.
You will need to specify `100.100.100.100` as a host in regular SSH configuration and `200.200.200.200` as a host in a gateway configuration to achieve such a "connection order": `localhost` &rarr; `200.200.200.200` &rarr; `100.100.100.100`.

### Advanced settings

![](images/ug/network/ssh/advanced-options.png)

| Setting                                  | Description                                                                                                                                                                                                                                              |
|------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Implementation                           | Specifies the SSH library used for the connection.                                                                                                                                                                                                       |
| Bypass host verification                 | If checked, disables verification of the server's identity by not checking the remote host's fingerprint, which may lead to security risks such as Man-In-The-Middle attacks.                                                                            |
| Share this tunnel with other connections | If checked, allows multiple connections to share the same SSH tunnel. This can improve connection speed and reduce server load. Sessions remain open until all connections using the tunnel are closed, even if the initiating connection is terminated. |
| Keep-Alive interval (ms)                 | Sets the interval in milliseconds for sending a keep-alive packet to keep the connection active. A value of 0 disables keep-alive packets.                                                                                                               |
| Tunnel connect timeout (ms)              | Sets the maximum time in milliseconds to establish a tunnel connection before timing out.                                                                                                                                                                |

#### Port Forwarding

Port forwarding is used to expose a socket sitting on a remote port to your local port, allowing you to communicate with
it. After the SSH connection to the remote machine is established, you need to connect to the database on that machine.
You must pass the port on which the database is listening from that remote machine to your local machine. This is when
port forwarding becomes handy.

By default, it randomly chooses the local port and forwards it to the destination port set in **Connection
settings -> Main**

It is not usually required to change this configuration, but it can be useful, for example, when you want to use a
particular local port.

#### SSH and URL based connections

By default DBeaver opens random local port and forwards it to a target database port. It then implicitly replaces port configured in the connection with this random port.  
So technically DBeaver will connect to something like `localhost:45678` (random port on localhost) instead of `database.server.domain:5432` (default PostgreSQL server port).  
But if you use URL instead of manual connection configuration then you connect to `jdbc:postgresql://database.server.domain/postgresql`. DBeaver cannot replace port number automatically because you can use any type of sophisticated URLs. DBeaver just don't know how to change this URL.  

If you use URL connection then you must configure port forwarding manually. In the Advanced Settings set both Local Port and Remote Port to 5432 (database server port, 5432 is the default value for PostgreSQL). It will work in most cases.  
But it will fail if you have PostgreSQL server on your local machine because port 5432 is already occupied. In this case you can use any random port number for Loca Port (e.g. 15432). Use the same 5432 for Remote Port because it is real port number for remote PostgreSQL server.

### SSH shared tunnels

By default, DBeaver shares SSH tunnels across connections when the same SSH settings are used. This is particularly
useful when connecting to several databases on the same remote server, as it avoids the need to establish a separate SSH
tunnel for each connection.

To view the active SSH tunnels and the databases utilizing a shared tunnel, use the **SSH tunnel explorer**.
This feature provides a comprehensive overview of your SSH tunnel usage, including detailed information on each
tunnel and the databases it serves. Here is how to access **SSH tunnel explorer**:

1. Navigate to **Window -> Show View -> Other...**
2. In the window that appears, expand the **Database** category.
3. Select **SSH tunnel explorer** and click **Open**.

In the **SSH tunnel explorer** view, you will find information about each active tunnel. This includes:

| Field             | Description                                                   |
|-------------------|---------------------------------------------------------------|
| **Destination**   | The remote server to which the tunnel connects.               |
| **Used by**       | A list of databases that are currently using the tunnel.      |
| **Port Forwards** | The local and remote ports involved in the tunneling process. |

#### SSH tunnel sharing criteria

DBeaver shares SSH tunnels across connections if SSH settings are identical. The application compares the following
parameters to determine if the SSH settings match:

- **Hostname**: The address of the SSH server.
- **Host port**: The port number used for the SSH connection.
- **Username**: The username required for SSH authentication.

Depending on the authentication method selected, DBeaver also compares:

- For password authentication:
    - **Password**: The SSH account password.
- For public key authentication:
    - **Private Key**: The file path to the SSH private key.
    - **Passphrase**: The passphrase for decrypting the private key, if set.
- For agent authentication:
  - **Agents**: DBeaver treats all agent authentication configurations as identical, ignoring specific agent settings
    and focusing only on the method's selection.

<!-- PRO versions: [UE, TE] start -->
<!--


## Configuring Cloud SSH Tunnels

- To configure Cloud SSH Tunnels, start by navigating to the **Cloud Explorer** button ![](images/ug/cloud-explorer/cloud-explorer-button.png) in the Toolbar.
- Select **Edit** button ![](images/ug/cloud-explorer/edit-configuration-button.png) for an existing connection or **New** button ![](images/plus-button.png) to create a new connection.
- In the opened window, go to the **Tunnels** tab.

    ![](images/ug/cloud-explorer/ssh-cloud-tunnel-configuration.png)

- This tab allows you to set up SSH tunnels specifically for cloud connections.
- The configuration here is similar to the standard SSH setup, but it's integrated within your cloud service provider's
  settings.

-->
<!-- PRO versions: [UE] end -->