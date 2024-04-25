# PFSense Firewall Documentation

### Device Specifications
```
 * WAN IP                10.0.17.102
 * WAN Upstream IP       10.0.17.2
 * LAN IP                172.16.1.2
 * Subnet                255.255.255.0
 * DNS Server:           10.0.17.2
```

---

## Initial Config
The system should be configured with two Network Adapters, one for the LAN network and one for the WAN network. Inside the PFSense firewall use option 0 to assign interfaces. Make sure the network adapters in PFSense match the ones assigned in vmware. Next Configure interface IPs by selecting option two. Set each interface with the IPs delegated above. To test everything is try pinging a system from the console. The output should look like this:

![firewall_test](https://github.com/AminDaoudi/Final-Project/assets/113952618/f185c46f-8999-4946-bb66-40714f1c0384)
> Make sure your pings are successful!

---

## Configuring Through HTTP
Configure one of your systems so it is using a LAN network adapter, and connect it to the LAN using `172.16.1.2` as the default gateway. Open a web browser and configure the following:
```
PFSense Defaults:

Username: admin
Password: pfsense

 * Set Firewall Hostname
 * Set Firewall Domain
 * Set Primary DNS
 * Disable the option to Block private networks from entering WAN
 * Set a new root password & username
```
> For now the primary DNS is set to the **Upstream Gateway**, as we progress because we are going to be resolving local hostnames via 2 local DNS boxes: **dc01** & **dc02**




