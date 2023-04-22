##Traveler##  <br>
set A blank tunnel  <br>
capture public key <br>

##Edge01##  <br>
set interfaces wireguard wg0 address '10.0.99.1/24'  <br>
set interfaces wireguard wg0 peer traveler-hermione allowed-ips '10.0.99.100/32'  <br>
set interfaces wireguard wg0 peer traveler-hermione public-key <br>
set interfaces wireguard wg0 port '51820'  <br>
run generate pki wireguard key-pair install interface wg0  <br>
commit  <br>
save  <br>

##Traveler##  <br>
[Interface] <br>
ListenPort = 51820 <br>
PrivateKey = HIDDEN <br>
Address = 10.0.99.100 <br>
[Peer] <br>
PublicKey = Your public key= <br>
AllowedIPs = 10.0.99.1/32, 172.16.200.0/28 <br>
Endpoint = 10.0.17.131:51820 <br>


Activate the connection<br>

##Edge01##  <br>
show firewall name VPN-TO-LAN <br>
default-action drop <br>
enable-default-log <br>
rule 1 { <br>
action accept <br>
destination { <br>
address 172.16.200.11 <br>
} <br>
source { <br>
address 10.0.99.100 <br>
} <br>
} <br>
show firewall name LAN-TO-VPN <br>
default-action drop <br>
enable-default-log <br>
rule 1 { <br>
action accept <br>
state { <br>
established enable <br>
} <br>
} <br>
vyos@edge01-hermione# show zone-policy zone VPN <br>
from LAN { <br>
firewall { <br>
name LAN-TO-VPN <br>
} <br>
} <br>
interface wg0 <br>
[edit] <br>
vyos@edge01-hermione# show zone-policy zone LAN from VPN <br>
firewall { <br>
name VPN-TO-LAN <br>
} <br>

##fw-mgmt## <br>
show firewall name LAN-TO-MGMT rule 30 <br>
action accept <br>
destination { <br>
address 172.16.200.11 <br>
port 3389 <br>
} <br>
protocol tcp <br>
source { <br>
address 10.0.99.100 <br>
} <br>


<br>


