# Adding A Domain Controller
In this network example, we are using redundant domain controllers to make the network more reliable. Setting up this domain controller is a much easier process now that the domain is created, and we can use the `mgmt01` GUI. To add this new system to the domain, use the following as a reference when setting up the network.
```
* Hostname:          dc02
* IP Address:        172.16.1.13
* Subnet:            255.255.255.0
* Default Gateway:   172.16.1.2
* DNS:               127.0.0.1, 172.16.1.12
* Domain:            Group.local
```

## Joining the Domain
Using SConfig join the domain:

 * Select option 1 `Domain/Workgroup`
 * Select `D` to join a domain
 * Enter the name of your domain
 * Enter an authorized domain username and password
> More information can be found in this source from [Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig)

# Setting Up the Secondary Domain Controller
Move over to the Management system to add the secondary domain controller. Use the following steps as a guide:

 * Open Server Manager
 * Navigate to `Manage` at the top right of the window
 * Click `add server`, you should be able to add your secondary domain controller using its hostname: **dc02**

## Installing active Directory Features
Once the server shows up in the server list, right-click it and go to install roles and features. Install the following role: `Active Directory Domain Services`

## Promote the server to a domain controller
Click on the flag icon at the top right of the server manager, there should be a tab to `promote this server to a domain controller`. Click this and configure using the following features:

 * Add a domain controller to an existing domain
 * Enter existing domain
 * Enter authorized domain credentials
 * Click Install to begin the installation

Once everything is installed you should have two domain controllers running in your network. We can check that replication is working correctly by running the following command:
```
repadmin /replsummary <domain_controller_hostname>
```
You should see two domain controllers replicating without any errors. 



