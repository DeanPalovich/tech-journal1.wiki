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






