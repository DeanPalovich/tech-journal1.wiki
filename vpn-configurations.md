##Edge01##  <br>
set interfaces wireguard wg0 address '10.0.99.1/24'  <br>
set interfaces wireguard wg0 peer traveler-hermione allowed-ips '10.0.99.100/32'  <br>
set interfaces wireguard wg0 peer traveler-hermione public-key <br>
set interfaces wireguard wg0 port '51820'  <br>
run generate pki wireguard key-pair install interface wg0  <br>
commit  <br>
save  <br>

 <br>