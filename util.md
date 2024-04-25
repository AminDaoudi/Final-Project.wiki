# Util Configuration

**System Information**
```
* Hostname:         util01
* Ip Address:       172.16.1.15
* Subnet Mask:      255.255.255.0
* Default Gateway:  172.16.1.2
* DNS Servers:      172.16.1.12, 172.16.1.13
* Domain:           group.local
```
---

## Make Ansible Account
Make sure this account is consistand with all ansible linux systems.
```bash
adduser <ansible_user>
passwd <ansible_user>
usermod -aG wheel <ansible_user>
```
> Test elevation to root by signing out and then signing in under the new account. 
---

## Add passwordless Elevation
In order for ansible to automate tasks as an elevated user on multiple machines, an entry must be made in the sudoers file so that out ansible account can elevate without a password. Add the following edits to a new file in: `/etc/sudoers.d/mgmt02`

```bash
<ansibel_account>   ALL=(ALL)   NOPASSWD: ALL
```
> Replace `<ansible_account>` with your ansible user

# Join Linux Domain

**Install Realmd**
```bash
sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
```
> Before joining the domain make sure you clocks are in sync

## Join the Domain
Use the following to join the domain
```bash
realm join --user-your-domain-admin-username@yourdomain.local 
```
> To check if the system is domain joined, type this in the terminal: `realm list`


More information coming soon for ansible application deployment...



