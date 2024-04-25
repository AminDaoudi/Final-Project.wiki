## Device Specifications

```
* Hostname:         dhcp01
* IP Address:       172.16.1.10
* Subnet Mask:      255.255.255.0
* Default Gateway:  172.16.1.2
* DNS Servers:      172.16.1.12, 172.16.1.13
```

## Installing DHCP service

To install DHCP run the following command:
```
yum install dhcp
```

## Configuring DHCP

Edit the following config `/etc/dhcp/dhcpd.conf`
```
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp*/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#
failover peer "failover-partner" {
        primary;
        address dhcp01;
        port 847;
        peer address dhcp02;
        peer port 647;
        max-response-delay 60;
        max-unacked-updates 10;
        mclt 3600;
        split 128;
        load balance max seconds 3;

}

subnet 172.16.1.0 netmask 255.255.255.0 {
        option routers 172.16.1.2;
        option subnet-mask 255.255.255.0;
        option domain-name "group.local";
        option domain-name-servers 172.16.1.12, 172.16.1.13;
        pool {
                failover peer "failover-partner";
                range 172.16.1.100 172.16.1.150;
        }

}

```
> Raw config can be found here: [dhcpd.conf](https://github.com/AminDaoudi/Final-Project/blob/main/dhcp01.conf)

## Start the Service

To start dhcpd run the following command:
```
systemctl start dhcpd
```
> run as elevated 

To make dhcpd run on startup use the following command:
```
systemctl enable dhcpd
```
## Configure Firewall

This primary server will be accessible by the secondary server via port 847. A firewall rule needs to be made in order to accommodate this:

Add the port:
```
firewall-cmd --add-port=857/tcp --permanent
```
> This command adds the port and sets it to permanent, make sure to run as sudo

Reload firewalld:
```
firewall-cmd --reload
```
> Output should be success

