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
> This will be the main document for install DFS, dfs02 will be linked in this document when it is required. 

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/2b11477c-2173-4321-a690-a637b443cd1e)


## Add To Server Manager

Add dfs01 to the server manager
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/524678ec-c6f3-4527-9a52-7a8248908245)
# Need to do the following

* Set Powershell as default through ssh
* Update inventory.txt on mgmt02 so dc01 & dc02 can be managed through Ansible

# Installing File Services

Install File Service role on dfs01, this can be done with the following powershell command:
```powershell
Install-WindowsFeature File-Services
```
> Make sure this is installed on `dfs01`, not server manager

**Make sure to install the feature on [dfs2](https://github.com/AminDaoudi/Final-Project/wiki/dfs2) as well**

# Create a Share

Still using the remote powershell window, create a share. In this example I create a share called `dfs1` with a path to `D:\dfs1`, I give `Domain Admins` full access while restricting `Domain Users` to read only.
```powershell
$Parameters =@{
    Name = 'dfs1'
    Path = 'C:\dfs1'
    FullAccess = 'Domain Admins'
    ReadAccess = 'Domain Users'
}
```

Before making the share, a share directory must be created as defined in the parameters. To make the share dir, run the following command:

```powershell
New-Item -ItemType Directory -Path C:\dfs1
```
> Output should show successful creation of the directory

Make the share using your newly configured params with the following command:
```powershell
New-SmbShare @Parameters
```
>If the command is run successfully there will be an output that lists Name, ScopeName, Path, and Description.

**A share should be made on [dfs2](https://github.com/AminDaoudi/Final-Project/wiki/dfs2), make sure to change the name of the share as wll as the path accordingly.**






