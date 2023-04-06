set interfaces openvpn vtun10 mode server <br>
set interfaces openvpn vtun10 local-port 1194 <br>
set interfaces openvpn vtun10 persistent-tunnel <br>
set interfaces openvpn vtun10 protocol udp <br>
set interfaces openvpn vtun10 tls ca-cert-file /config/auth/openvpn/ca.crt <br>
set interfaces openvpn vtun10 tls cert-file /config/auth/openvpn/server.crt <br>
set interfaces openvpn vtun10 tls key-file /config/auth/openvpn/server.key <br>
set interfaces openvpn vtun10 tls crl-file /config/auth/openvpn/crl.pem <br>
set interfaces openvpn vtun10 tls dh-file /config/auth/openvpn/dh2048.pem <br>
set interfaces openvpn vtun10 server push-route 10.0.17.131/24 <br>
set interfaces openvpn vtun10 server subnet 10.0.17.0/24 <br>
set interfaces openvpn vtun10 server client client0 ip 172.16.200.11 <br>
set interfaces openvpn vtun10 server client client0 subnet 172.16.200.0/28 <br>
set protocols static interface-route 10.0.17.0/24 next-hop-interface vtun10 <br>