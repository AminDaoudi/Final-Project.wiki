# Docker 

Some notes:

 * https://hub.docker.com/_/mediawiki

 ## Network Specifications
 ```
 * Hostname:         docker01 
 * IP Address:       172.16.1.
 * Subnet Mask:      255.255.255.0
 * Default Gateway:  172.16.1.5
 * DNS Servers:      172.16.1.12, 172.16.1.13
 * Search Domain:    group.local
 * OS Type:          Ubuntu Server
 ```

**Deploy The Following Changes to Netplan**
```yaml
network:
  version: 2
  ethernets:
    ens160:
      dhcp4: false
      addresses: [172.16.1.5/24]
      gateway4: 172.16.1.2
      nameservers:
        addresses: [172.16.1.12,172.16.1.13]
        search: [group.local]
```
1. Deploy the changes above to: **/etc/netplan/00-installer-config.yaml**
2. Apply the changes using the following command;
```bash
netplan apply
```

## Set Hostname
1. Run **hostnamectl set-hostname <hostname>**
2. Reboot the machine using the **reboot** command

## Create A Named Sudo User
1. useradd <username>
2. usermod -aG sudo <username>
3. Log out, then log into the new user, test root elevation.

## Update DNS Records
1. On **MGMT01** open **Server Manager**
2. Righ Click on a **Domain Controller** and select **DNS Manager**
3. Navigate through the file tree to: **<domain_controller.domain.suffix> -> Forward Lookup Zones -> <domain.suffix>**
4. Right click on your domain: **group.local** and select **New Host (A or AAAA)...**
5. Enter the **hostname** of the new system: **docker01**
6. Enter the **IP address** of the new system: **172.16.1.5**
7. Make sure **Create associated pointer (PTR) record** is selected and click **Add Host**

## Install Docker
1. Ensure packages are up to date with **sudo apt update**
2. Install certificates using the following command:
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
3. Add the GPG key for the Docker Repo using the following command:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
4. Add the Docker Repo using the following:
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
5. Install docker with the following:
```bash
sudo apt install docker-ce -y
```
6. Check that **Docker** is running: 
```bash
systemctl status docker
```

## Configure Docker without Sudo 
1. Add the named sudo user to the docker group with the following:
```bash
sudo usermod -aG docker ${<named_sudo_user>}
```
> log out the log back in to see the change by running the **groups** command

# Deploy Wiki Service Using Docker
1. To Deploy a container using mediawiki, run the following command:
```bash
docker run --name <container_name> -p 8080:80 -d mdeiawiki
```
> This command will pull **mediawiki** and open it on port 8080. It can be accessed via a browser using: **http://<docker_hostname>:8080