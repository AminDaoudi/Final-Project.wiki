# Setting Up DFS
---
In order to set up Windows DFS, we will need to network the system and join it to the domain. We will do this using sconfig using the following settings:
```
* Hostname:         dfs01
* IP Address:       172.16.1.21
* Subnet Mask:      255.255.255.0
* Default Gateway:  172.16.1.2
* DNS Servers:      172.16.1.12, 172.16.1.13
* Domain:           group.local
```
> This will be the main document for installing DFS, dfs02 will be linked in this document when it is required. 

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/2b11477c-2173-4321-a690-a637b443cd1e)


## Add To Server Manager

Add dfs01 to the server manager
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/524678ec-c6f3-4527-9a52-7a8248908245)
# Need to do the following

* Set Powershell as default through ssh
* Update inventory.txt on mgmt02 so dc01 & dc02 can be managed through Ansible

# Installing File Services

Install File Service role on dfs01, this can be done with the following PowerShell command:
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
> Output should show the successful creation of the directory

Make the share using your newly configured params with the following command:
```powershell
New-SmbShare @Parameters
```
>If the command is run successfully there will be an output that lists Name, ScopeName, Path, and Description.

**A share should be made on [dfs2](https://github.com/AminDaoudi/Final-Project/wiki/dfs2), make sure to change the name of the share as wll as the path accordingly.**

# Installing DFS
The first task is installing roles on the systems as listed below.

On [mgmt01](https://github.com/AminDaoudi/Final-Project/wiki/mgmt1), run PowerShell as an elevated user and install the following features:
```powershell
Install-WindowsFeature "FS-DFS-Namespace", "RSAT-DFS-Mgmt-Con", "FS-DFS-Replication"
```

On [dfs01](https://github.com/AminDaoudi/Final-Project/wiki/dfs1), install the `DFS Replication` feature using powershell.
```powershell
Install-WindowsFeature "FS-DFS-Replication"
```
**Make sure to install `DFS Replication` on [dfs02](https://github.com/AminDaoudi/Final-Project/wiki/dfs2).**

## Create A Namespace
A GUI on [mgmt01](https://github.com/AminDaoudi/Final-Project/wiki/mgmt1) is provided to set up DFS, however, it can also be done through powershell. To launch the tool, open `DFS Management`.

1. In the console tree, right-click the **Namespace** node, then click **New Namespace**
2. Locate the target server to install the Namespace Server, in this example, I will be using **mgmt01**
3. Enter the a **Name** for the server, in this example, **dfsshare** is used. 
4. Click the **Edit Settings** box below, select the bubble **All users have read and write permissions**, and move on to the next step.
5. Select **Domain-based namespace** then click **Next** and **Create**.

## Create a folder in the DFS Namespace
This folder represents the storage directory of the file system. To set up this folder, follow the instructions below:

1. In the console tree under namespaces, right-click the new namespace that was just created and select **New Folder**
2. Enter a **Name** for the folder, **SYS265** is the name used in this example.
3. Click the **Add** button and enter the dfs server share path, again in this example: `\\dfs01\dfs1` & `\\dfs02\dfs2`. Once all servers are selected, press **Ok**.
4. Select **Yes** when prompted to create a **Replication Group**
5. Confirm **Replication group name** and **Replication folder name**
6. Select a **Primary Member**, this is important **DO NOT FORGET THIS**. In this example, **dfs01** is selected as the primary.
7. Select **Full Mesh**
8. Finish the install wizard, and confirm everything is correct.

### Test Access to the DFS share
Move to a different machine, in this case wks01. The share should be accessible by the UNC shown in **DFS Management**.

Example:
```
\\group.local\dfsshare
```
> Because dfs01 was selected as the primary server, only files that were on dfs01 at the time of replication will show up in the DFS share.












