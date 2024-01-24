* [[Milestone 1: Hypervisor Setup]]
# DHCP1 Configuration
## Milestone 1
N/A
## Milestone 2
Configure basic IP addressing, gateway, etc. through nmtui
* IP: 172.16.1.10-11/24
* DNS Servers: 172.16.1.12,13
* Gateway: 172.16.1.2
* Hostname: DHCP1-TEAM3
* Search Domain: team3.local

Create two new admin accounts, one named deployer
> This is for later use

### DHCP Install and Setup
Utilize yum to install the DHCP services

Configure the DHCP service

`nano /etc/dhcp/dhcpd.conf`

Add a few lines detailing the IP range and network information for the service

`subnet 172.16.1.0 netmask 255.255.255.0 {`

`      option routers 172.16.1.2;`

`      option subnet-mask 255.255.255.0;`

`      option domain-name "team3.local";`

`      option domain-name-servers 172.16.1.12, 172.16.1.13;`

`      range 172.16.1.100 172.16.1.150;`

Save the changes and quit the config file

Start the DHCP service using the default `systemctl` command and enable it to run on boot

Configure the firewall to intake incoming DHCP requests

`firewall-cmd --add-service=dhcp --permanent`

> Always add the --permanent to allow it to stay after restart

For redundancy configure DHCP2 in the same manner, but now that DHCP is working, [WKS1-2](https://github.com/DeanPalovich/TEAM3-journal/wiki/Milestone-2#wks1-2) can run using DHCP

# DHCP2 Configuration
## Milestone 1
N/A
## Milestone 2
Configure basic IP addressing, gateway, etc. through nmtui
* IP: 172.16.1.10-11/24
* DNS Servers: 172.16.1.12,13
* Gateway: 172.16.1.2
* Hostname: DHCP1-TEAM3
* Search Domain: team3.local

**Follow similar config as above, changing addresses where necessary**