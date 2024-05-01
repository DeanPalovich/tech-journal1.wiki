# Milestone X FOG
* (NOTE) Esxi license expired during this lab

* Download Rocky 8 Minimal ISO link found here https://rockylinux.org/download/
* set up the Rocky 8 ESXI with 2 CPU, 2GB RAM, and 2nd hard disk drive
* Install OpenSSH server by disabling IPv6 and typing the following commands down below
          sudo dnf upgrade --refresh
          rpm -qa | grep openssh-server
          sudo dnf install openssh-server
          sudo systemctl enable sshd
          sudo systemctl start sshd

* take a snapshot and call it base
* use your script to make a link clone
* create a fog user

          adduser fog
          passwd fog
          sudo usermod -aG wheel fog
          
* set your static Ip address to 10.0.17.5 by using nmtui

* add the A and PTR records in the fog server
* configure the second disk
* adjust SELinux
* Install FOG
