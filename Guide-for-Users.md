# Connect to the Network
Once you open the app, you first need to connect to the P2P network. Once you are connected, your mobile phone will represent one peer in the overlay network. If it is not already configured, hit the **Show advanced settings** button just below the **Connect** button.

## Mode
You have the choice of three modes which differ mainly in their energy consumption. The optimal mode should already be selected. Here are the details about the modes:
* **Google Cloud Messaging**: When being connected to the cellular network (3G, LTE, etc.), this is the best option. Actions might take slightly longer, but the energy and data consumption are at the minimum.
* **Open TCP**: If you are connected to a Wifi, the Open TCP mode provides you fast network interaction without much additional energy consumption. In this mode, your mobile phone will also be used to store (encrypted) data from other users or to keep replicated content in order to provide the maximum reliability for all users.
* **Full Peer**: This more does only work if you are in the same LAN as **all** other peers. It's for example optimal for corporate networks which are only available if you are connected to the corporate Wifi.

## Bootstrap Address and Port
In order to join an existing network, you need to know one reachable peer. A reachable peer has a public IP address or domain name (or a private IP if you're using the **Full Peer mode**). You can also specify the port the known peer is operating (default is 4622).