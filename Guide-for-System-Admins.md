To set up an own P2P overlay using Hive2Hive, you need to deploy some stable peers. After doing so, Android Hive2Hive clients can join the network and use it for the file synchronization.

# Role of stable peers
Although Hive2Hive is a fully decentralized system, the client applications need to know where to bootstrap. Therefore, it's recommended to have at least one stable and well-reachable peer which is **not** restricted by the NAT or firewall. Besides bootstrapping, stable peers have the following responsibility:
* Serving as relays for devices behind a NAT
* Sending _Google Cloud Messages_ to serve unreachable Android devices
* Store data that is in their responsibility range in the DHT or for replication

# Deployment of stable peers
Executables to start stable peers can be found in the [release section](https://github.com/Hive2Hive/Android/releases). Ensure that <code>deployment-single.conf</code> and <code>deployment-multiple.conf</code> are configured correctly.

A minimum of 5 stable peers is recommended due to the replication.

Make sure that the peers bind to your external IP / domain name and your firewall and NAT does allow traffic. At the NAT device, you probably need to set up port forwarding for the used ports.