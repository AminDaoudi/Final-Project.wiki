
# Setting Up Management Server
---
Setting up the management server will allow for GUI configuration of systems on the network. Before the system becomes domain joined however, it must be set up like any other box. Use the following information as reference.

```
* Hostname:     mgmt01
* IP Address:   172.16.1.14
* Subnet:       255.255.255.0
* DNS Servers:  172.16.1.12, 172.16.1.13
* Domain:       group.local
```

## Joining Management To The Domain
---
In order to start managing domain servers, `mgmt01` must be joined to the new domain. This can be done through the terminal or the GUI. Here, I will provide the GUI example. 

Before getting started, make sure to point `mgmt01` at the new domain controller. `mgmt01` is a server installation of windows `sconfig` is pre installed: 
```powershell
sconfig
```
> This command will enter your into the SConfig menu. 

From the SConfig menu, choose option `8` to edit network settings. Select the option to set primary DNS, and set it as the IP for the domain controller in our case `172.16.1.12`


> If you are editing DNS through GUI the result should look something like this:

![dns_conf](https://github.com/AminDaoudi/Final-Project/assets/113952618/7dca3a6f-d513-4ca3-8e36-bdcb30c75c64)

### Join The Domain
---
After configuring DNS you will now be able to join the domain. Go through the following steps:

1. Go to the following DIR in control panel: **Control Panel -> System and Security -> System**

2. Select `Change settings` under the `Computer name, domain and workgroup settings`. The following option should be avalible:

   ![join_domain](https://github.com/AminDaoudi/Final-Project/assets/113952618/babe7a92-2278-4d50-806e-02c384af325e)

3. Navigate the the `change` button and select Domain. Enter the information for the domain, as well as an authorized domain username and password. After doing this the system should restart and you should be able to log in with your domain credentials. 



