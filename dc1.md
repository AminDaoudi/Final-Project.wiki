# Setting Up The First Domain Controller
---
In order to create our domain, we must first set up a domain controller. This will be done with the dc01 system with the following specifications:
```
* Hostname:         dc01
* IP Address:       172.16.1.12
* Default Gateway:  172.16.1.2
* DNS Server:       172.16.1.2
```
> Before we install AD packages make sure the box is network correctly (regarding DNS, this is a temp name server, once AD is installed it will use the loop back address - `127.0.0.1`)

## Installing AD 
---
Installing AD through the Core terminal can be done using the following commands:

Install the feature:
```
Install-WindoesFeature AD-Domain-Services -IncludeManagementTools
```
> This will install the features and the management tools

Create your domain:
```
Install-ADDSForest -DomainName <DomainName>
```
> This command will install the forest

If everything works properly, your machine should restart and you can now log in as your domain administrator instead of the local account. 