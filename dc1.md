# Setting Up The First Domain Controller
---
In order to create our domain, we must first set up a domain controller. This will be done with the dc01 system with the following specifications:
```
* Hostname:         dc01
* IP Address:       172.16.1.12
* Subnet Mask:      255.255.255.0
* Default Gateway:  172.16.1.2
* DNS Server:       127.0.0.1, 172.16.1.13
* Domain:           group.local
```

## Installing AD 
---
Installing AD through the Core terminal can be done using the following commands:

Install the feature:
```powershell
Install-WindoesFeature AD-Domain-Services -IncludeManagementTools
```
> This will install the features and the management tools

Create your domain:
```powershell
Install-ADDSForest -DomainName <DomainName>
```
> This command will install the forest

If everything works properly, your machine should restart and you can now log in as your domain administrator instead of the local account. 