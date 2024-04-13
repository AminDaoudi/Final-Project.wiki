## Device Specifications

```
Hostname:         dhcp01
IP Address:       172.16.1.10
Default Gateway:  172.16.1.2
DNS Servers:      172.16.1.12, 172.16.1.13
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

