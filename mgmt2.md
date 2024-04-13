## MGMT02 Guide

### Basic Network Config:
```
Hostname:         mgmt02
IP Address:       172.16.1.16
Default Gateway:  172.16.1.2
DNS Servers:      172.16.1.12, 172.16.1.13
OS Type:          Ubuntu Server
```

# Network Config

Before now, all out Linux systems have been rhel based, and network config was easily done through `nmtui`. This server is running Ubuntu, which means that we will be using `netplan`.

Edit the following config in `/etc/netplan/00-installer-config.yaml`
```yaml
network:
  version: 2
  ethernets:
    ens160:
      dhcp4: false
      addresses: [172.16.1.16/24]
      gateway4: 172.16.1.2
      nameservers:
        addresses: [172.16.1.12,172.16.1.13]
        search: [group.local]
```
> File: [00-installer-config.yaml](https://github.com/AminDaoudi/Final-Project/blob/main/mgmt02.yaml)

### Applying Config

To apply the network configuration, run the following command:

```bash
netplan apply
```
> Make sure to test network connectivity!

# Ansible Requirements

Before ansible is installed, we need to create a user that can run on the ansible controller (mgmt02) and the ansible Linux nodes. The password for every user should be the same. A public key should also be generated and distributed to the nodes. 

### Creating the `deployer` User

For each ansible node, do the following:

```bash
useradd deployer
passwd deployer
usermod -aG wheel deployer
```

### Creating and Distributing Keys

Now that each node has a named user, it is time to generate a keypair for `mgmt02`. This will be done using the following command:
```bash
ssh-keygen
```
> Make sure to use a passphrase, and take note of the key installation path

#### Distributing the keys

Propagating public keys is a simple process with the `ssh-copy-id` command. Use the following as a reference:
```bash
ssh-copy-id <user>@<hostname>
```
> You will need the password of the target host

### SSH eval Time

Sometimes it can be helpful to not type in your passphrase every time you want to connect to the deployer account on a system. 

Start the SSH agent using the following:
```bash
eval $(ssh-agent -s)
```
> This should give a PID output

Add time:
```bash
ssh-add -t <time_in_seconds>
```
> The amount of seconds provided will be the amount of time before being repromoted for the passphrase. 


# Installing Ansible:

Ansible can be installed using `apt` on Debian based distros:
```bash
sudo apt install ansible sshpass python3-paramiko
```
> Check to make sure installation was successful with `ansible --version`

Next we need to allow the deployer user to elevate without a password. Create a file with the following, and deploy it to /etc/sudoers.d on each ansible node:
```
deployer     ALL=(ALL)     NOPASSWD: ALL
```
> Once this is deployed, make sure to test password-less elevation using the deployer user

## Making a Hosts File

The host file is a list that ansible will look at when running a playbook or using modules. The following is my current host file:
```
[linux]
dhcp01
dhcp02
[util]
util01
[windows]
dc01
dc02
mgmt01
[windows:vars]
ansible-shell_type=powershell
```
> Regarding the windows vars, all windows services that are configured to be ansible nodes must follow these instructions: [Setting Windows Up for Ansible]()

## Making a playbook

This is a playbook example for installing the `nmap` package on `REDHAT` and `Debian` based distros:
```yml
---
- hosts: linux
  tasks:
    - name: Install Nmap on Debian based systems
      apt:
        name: namp
        state: latest
      become: true
      when: ansible_os_family == "Debian"

    - name: Install Nmap on RHEL based systems
      yum:
        name: nmap
        state: latest
      become: true
      when: ansible_os_family == "RedHat"
```
> Playbook file can be found here: [packageinstall.yml](https://github.com/AminDaoudi/Final-Project/blob/main/packeageinstall.yml)

## Running the playbook

This playbook will be running against the `linux` hosts defined in the `hosts` file. Run the playbook with the following command:
```bash
ansible-playbook -i <name_of_host_file> <name_of_playbook>
```
> If everything is configured correctly, nmap should be installed on the target nodes. 


