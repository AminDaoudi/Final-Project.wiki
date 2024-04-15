# Util Configuration

**System Information**
```
* Hostname:         util01
* Ip Address:       172.16.1.15
* Default Gateway:  172.16.1.2
* DNS Servers:      172.16.1.12, 172.16.1.13
```
---

## Make Ansible Account
Make sure this account is consistand with all ansible linux systems.
```
adduser <ansible_user>
passwd <ansible_user>
usermod -aG wheel <ansible_user>
```
> Test elivation to root by signing out and then signing in under the new account. 
---

## Add passwordless Elivation
In order for ansible to automate tasks as an elivated user on multiple machines, an entry must be made in the sudoers file so that out ansible account can elivate without a password. Add the following edits to a new file in: `/etc/sudoers.d/mgmt02`

```
<ansibel_account>   ALL=(ALL)   NOPASSWD: ALL
```
> Replace `<ansible_account>` with your ansible user


More information coming soon for ansible application deployment...



