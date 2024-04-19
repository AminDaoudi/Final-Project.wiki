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

## Add To Server Manager

Add dfs02 to the server manager

# Need to do the following

* Set Powershell as default through ssh
* Update inventory.txt on mgmt02 so dc01 & dc02 can be managed through Ansible

