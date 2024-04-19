# Setting Up DFS
---
In order to set up Windows DFS, we will need to network the system, and join it to the domain. We will do this using sconfig using the following settings:
```
* Hostname:         dfs01
* IP Address:       172.16.1.21
* Default Gateway:  172.16.1.2
* DNS Server:       172.16.1.12, 172.16.1.13
* Domain:           group.local
```
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/2b11477c-2173-4321-a690-a637b443cd1e)


## Add To Server Manager

Add dfs01 to the server manager
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/524678ec-c6f3-4527-9a52-7a8248908245)
# Need to do the following

* Set Powershell as default through ssh
* Update inventory.txt on mgmt02 so dc01 & dc02 can be managed through Ansible

