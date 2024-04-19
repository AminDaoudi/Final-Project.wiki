# Setting Up The First Domain Controller
---
In order to set up Windows DFS, we will need to network the system, and join it to the domain. We will do this using sconfig using the following settings:
```
* Hostname:         dfs01
* IP Address:       172.16.1.21
* Default Gateway:  172.16.1.2
* DNS Server:       172.16.1.12, 172.16.1.13
* Domain:           group.local
```
