configurations: <br>

setting hostname <br>
set system host-name edge01-dean <br>
commit save <br>

interfaces: <br>
set interfaces ethernet eth0 description SEC350-WAN <br>
set interfaces ethernet eth1 description Dean-DMZ <br>
set interfaces ethernet eth1 description Dean-LAN <br>

set interfaces ethernet eth0 address 10.0.17.131 <br>
set interfaces ethernet eth1 address 172.16.50.2/29 <br>
set interfaces ethernet eth2 address 172.16.150.2/24 <br>
commit <br>
save <br>

Services: <br>
set service dns forwarding allow-from 172.16.50.0/29' <br>
set service dns forwarding allow-from 172.16.150.0/24 <br>
set service dns forwarding allow-from 172.16.200.0/28 <br>
set service dns forwarding listen-address 172.16.50.2 <br>
set service dns forwarding listen-address 172.16.150.2 <br>
set service dns forwarding system <br>
set service ssh listen-address 0.0.0.0 <br>
commit <br>
save <br>

Protocols: <br>
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 <br>
set system name-server 10.0.17.2 <br>
set protocols rip interface eth0 <br>
set protocols rip network 172.16.200.0/28 <br>
commit <br>
save <br>

nat: <br>

nat source: <br>
set nat source rule 10 description "NAT FROM DMZ to WAN" <br>
set nat source rule 10 outbound-interface eth0 <br>
set nat source rule 10 source address 172.16.50.0/29 <br>
set nat source rule 10 translation address masquerade <br>

set nat source rule 15 description "NAT FROM LAN to WAN" <br>
set nat source rule 15 outbound-interface eth0 <br>
set nat source rule 15 source address 172.16.150.0/24 <br>
set nat source rule 15 translation address masquerade <br>

set nat source rule 20 description "NAT FROM MGMT to WAN" <br>
set nat source rule 20 outbound-interface eth0 <br>
set nat source rule 20 source address 172.16.200.0/29 <br>
set nat source rule 20 translation address masquerade <br>
commit <br>
save <br>

nat destination: <br>
set nat destination rule 10 description "HTTP->Nginx" <br>
set nat destination rule 10 destination port 80 <br>
set nat destination rule 10 destination inbound-interface eth0 <br>
set nat destination rule 10 protocol tcp <br>
set nat destination rule 10 translation address 172.16.50.3 <br>
set nat destination rule 10 translation port 80 <br>
commit <br>
save <br>

Zone: <br>
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ <br>
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ <br>
set zone-policy zone DMZ interface eth1 <br>
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN <br>
set zone-policy zone LAN from WAN firewall name WAN-to-LAN  <br>
set zone-policy zone LAN interface 'eth2' <br>
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN <br>
set zone-policy zone WAN from LAN firewall name LAN-to-WAN <br>
set zone-policy zone WAN interface 'eth0' <br>

firewall: <br>
set firewall name DMZ-to-LAN default-action drop <br>
set firewall name DMZ-to-LAN enable-default-log <br>
set firewall name DMZ-to-LAN rule 1 action accept <br>
set firewall name DMZ-to-LAN rule 1 state established enable <br>
set firewall name DMZ-to-LAN rule 10 action accept <br>
set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications with wazuh server' <br>
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10 <br>
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515 <br>
set firewall name DMZ-to-LAN rule 10 protocol tcp <br>
set firewall name DMZ-to-WAN default-action drop <br>
set firewall name DMZ-to-WAN enable-default-log <br>
set firewall name DMZ-to-WAN rule 1 action accept <br>
set firewall name DMZ-to-WAN rule 1 state established enable <br>
set firewall name LAN-to-DMZ default-action drop <br>
set firewall name LAN-to-DMZ enable-default-log <br>
set firewall name LAN-to-DMZ rule 1 action accept <br>
set firewall name LAN-to-DMZ rule 1 state established enable <br>
set firewall name LAN-to-DMZ rule 10 action accept <br>
set firewall name LAN-to-DMZ rule 10 description 'Allow LAN http access to Nginx' <br>
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3 <br>
set firewall name LAN-to-DMZ rule 10 destination port 80 <br>
set firewall name LAN-to-DMZ rule 10 protocol tcp <br>
set firewall name LAN-to-DMZ rule 20 action accept <br>
set firewall name LAN-to-DMZ rule 20 description 'Allow mgmt01 to ssh into DMZ systems' <br>
set firewall name LAN-to-DMZ rule 20 destination port 22 <br>
set firewall name LAN-to-DMZ rule 20 protocol tcp <br>
set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10 <br>
set firewall name LAN-to-WAN default-action drop <br>
set firewall name LAN-to-WAN enable-default-log <br>
set firewall name LAN-to-WAN rule 1 action accept <br>
set firewall name WAN-to-DMZ default-action drop <br>
set firewall name WAN-to-DMZ enable-default-log <br>
set firewall name WAN-to-DMZ rule 10 action accept <br>
set firewall name WAN-to-DMZ rule 10 description Allow HTTP from WAN to DMZ <br>
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3 <br>
set firewall name WAN-to-DMZ rule 10 destination port 80 <br>
set firewall name WAN-to-DMZ rule 10 protocol tcp <br>
set firewall name WAN-to-LAN default-action drop <br>
set firewall name WAN-to-LAN enable-default-log <br>
set firewall name WAN-to-LAN rule 1 action accept <br>
set firewall name WAN-to-LAN rule 1 state established enable <br>


