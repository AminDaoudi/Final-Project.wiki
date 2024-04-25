# Linux Admin Security Group

**Objective**
 * Create a AD Security group where members of the group can elevate to root on a domain joined linux system.

 ## Organization and Planning
 1. Open a **Powershell** instance using a **Domain Admin** user. 
 2. Import the Active Directory module using the following command:
 ```powershell
Import-Module ActiveDirectory
 ```
 3. Create an OU for Linux Groups using the following command:
 ```powershell
 New-ADOrganizationalUnit -Name "Linux Groups" -Path "DC=group,DC=local"
 ```
 4. Create an OU for Linux Admins with the following command:
 ```powershell
 New-ADOrganizationalUnit -Name "Linux Admins" -Path "DC=group,DC=local"
 ```

## Create the Linux-admin Group
1. Create the **Linux-admins** group inside the **linux Groups** OU we just created with the following command:
```powershell
New-ADGroup -Name "Linux-admins" -SamAccountName "Linux Admins" -GroupCategory Security -GroupScope DomainLocal -DisplayName "Linux Admins" -Path "OU=Linux Groups,DC=group,DC=local" -Description "Members of this group are Linux Administrators"
```

## Create a Linux Admin
1. Create an AD user called **linux.admin-adm** with the following commands:
```powershell
$splat = @{
    Name = 'linux.admin-adm'
    AccountPassword = (Read-Host -AsSecureString 'AccountPassword')
    Enabled = $true
    UserPrincipalName = 'linux.admin-adm@group.local'
    Path = 'OU=Linux Admins,DC=group,DC=local'
}
New-ADUser @splat
```

2. Add the **linux.admin-adm** user to the **Linux-admins** group with the following command:
```powershell
Add-ADGroupMember -Identity "Linux Admins" -Members "linux.admin-adm"
```

## Preparing The Domain Joined Linux System
1. From **MGMT01**, **SSH** into the domain joined linux system, in this example: **util01** using a **Domain Admin** member and elevate to root. 

2. Add a file to the **sudoers.d** directory using the following command:
```bash
echo "%Linux\ Admins@group.local     ALL=(ALL)     ALL" > /etc/sudoers.d/linuxadmins
```
# Deliverables and Tests

**Show Security Group**

![Deliverable1](image-11.png)
> Security group called **Linux Admins** inside the **Linux Groups** OU.

**Show Security Group Members**

![Deliverable2](image-12.png)
> User **linux.admin-adm** is a part of the **Linux Admins** group

## Group Member Elevation
All members of the **Linux Admins** group are able to elevate to root on **util01**

**Group Member Elevation Example:**

![Deliverable3](image-13.png)
> Group member **linux.admin-adm** logged into **util01** via ssh using **sudo -i** to elevate to root.
