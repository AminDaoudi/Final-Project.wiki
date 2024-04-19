# Setting Up DFS
---
In order to set up Windows DFS, we will need to network the system, and join it to the domain. We will do this using sconfig using the following settings:
```
* Hostname:         dfs02
* IP Address:       172.16.1.22/24
* Default Gateway:  172.16.1.2
* DNS Server:       172.16.1.12, 172.16.1.13
* Domain:           group.local
```
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/601e50eb-ffe6-44c9-ba3d-922532d27308)

## Add To Server Manager

Add dfs02 to the server manager
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/602593b8-fb96-457f-b7b9-687e1d54d137)
# Need to do the following

* Set Powershell as default through ssh
* Update inventory.txt on mgmt02 so dc01 & dc02 can be managed through Ansible

