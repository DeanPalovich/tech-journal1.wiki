configurations:

setting hostname
set system host-name edge01-dean
commit save

interfaces:
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description Dean-DMZ
set interfaces ethernet eth1 description Dean-LAN

set interfaces ethernet eth0 address 10.0.17.131
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24
commit
save

Protocols: 
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save

nat:
nat source:

nat destination:

