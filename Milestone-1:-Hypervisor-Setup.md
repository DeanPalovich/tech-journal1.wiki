## ESXI Installation
* First you want to check the Ip address you have in your network assignments which will be under the IPMI column. Once you go to that Ip address you must enter the credential you got from your professor to login and enter remote control then to IKVM/HTML5 to interact remotely to the server.

* Install Rufus with ESXI 7 or 8 on the USB. You'll see an image like down below if your Rufus drive is set to go. 

![Screenshot 2024-01-23 195005](https://github.com/DeanPalovich/tech-journal1/assets/123338565/272fb265-67e9-4223-a181-b684cdea32b3)

* Plug the USB in the server and reboot the server. 
* Enter Bios by clicking F11 when booting, Select UEFI drive and wait for the installer to load.
* Enter a new root password, and finish installing ESXI
* Once installed remove the USB and reboot.
* press F2 and enter credentials to configure ESXI should look like something like this
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/bc542eb7-cd84-4f68-9a82-36e32c9fd229)
* Go into configure management network.
* select Network Adapter and uncheck the top one and check the 2nd one so it says its connected.
* Go back and then go into IPv4 addresses and enable static IPv4 and enter your network information.
* In DNS configurations, disable automatic DNS servers and enter the DNS information. 
* restart and now you should be able to ping and have the ability to go into the vSphere that was made by using the IP in a new tab.
 
## ISOS and Networking
* Use your credentials to enter vSphere and go into storage and pick datastore1. Rename the datastore to datastore1-super #number you were given (for me datastore1-super16)
* Create a new datastore and name it datastore2-super #number you were given and select the drive and set to use full disk on VMFS6
* Go into datastore2 and make a new folder called isos
![Screenshot 2024-01-23 232916](https://github.com/DeanPalovich/tech-journal1/assets/123338565/8b78bfee-2274-4ec1-a4ba-ee96dfe5db02)

* Click Upload in the top left and select all available services you want, I selected xubuntu and vyos
* you can SSH into server by using putty with the hostname or IP address to see downloads 
* Go into the networking tab and then to virtual switches tab, create a new one and pick the name 480-WAN and delete the uplink. Should look like this below
![Screenshot 2024-01-23 233748](https://github.com/DeanPalovich/tech-journal1/assets/123338565/630a2b5e-e11b-4587-8e5b-49950d62b2a4)

* Go into port group, make the name 480-WAN and choose virtual switch to 480-WAN like the one below
![Screenshot 2024-01-23 233849](https://github.com/DeanPalovich/tech-journal1/assets/123338565/bfe60cd0-74b0-4752-bb82-3aa8d39c88db)


## 480-fw
* Create a new VM using vyos by clicking create new virtual machine tab
*  name it 480-FW with Compatibility ESXi , Guest OS LInux, Guest OS version Debian Linux 10 64bit
![Screenshot 2024-01-23 234501](https://github.com/DeanPalovich/tech-journal1/assets/123338565/3e410117-5a03-4546-b3c4-91988c343184)

* select datastore 2
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/84056dad-e233-4486-94af-8e51230b0838)

* set customize settings to the ones below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2a559c3f-7f56-45dc-91ff-606d819a5c94)

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/e01c0d0e-2606-4524-b85a-fddcc0aa1e37)


* boot the VM, use the console and login into vyos with default credentials username(vyos) password(vyos).
* Install by using the "Install image" command and enter the default options until installation is finished.
* Reboot the system and now you can run commands to set of the firewall.
* Run commands in the console

configure
show interfaces
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
commit
save
set interfaces ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0
commit
save
exit
poweroff

add the following machines

       configure
       show interfaces
       delete interfaces ethernet eth0 hw-id
       delete interfaces ethernet eth1 hw-id
       commit
       save
       set interfaces ethernet eth0 address dhcp
       set service ssh listen-address 0.0.0.0
       commit
       save
       exit
       poweroff


* edit the VM settings and change the CD/DVD drive into host device shown below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/c20483c6-319d-4d5e-a013-0991540c2508)

* take a snapshot of the vm by right click and name it to base and save. 
* power on the vm and change second network adapter to 480-WAN.
* Run commands in the console

show interfaces 
configure
set system host-name 480-fw
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address (your_"vyos-480x eth0"_address)/24
set protocols static route 0.0.0.0/0 next-hop 192.168.7.250
set interfaces ethernet eth0 description CYBERLAB
set interfaces ethernet eth1 description 480-WAN
set interfaces ethernet eth1 address 10.0.17.2/24
set system name-server 192.168.4.4
set system name-server 192.168.4.5
set service dns forwarding listen-address 10.0.17.2
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding system
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade
commit
save

---------------------
Start by adding two new admin users, one named deployer

Configuration in Ubuntu is a little different then other OS's

Start by navigating to the file housing the netplan yaml file

`nano /etc/netplan/"filename.yaml"`

Add the corresponding network information below your network interface

`      dhcp4: no`

`      addresses: [172.16.1.151/24]`

`      gateway4: 172.16.1.2`

`      nameservers:`

`        addresses: [172.16.1.12, 172.16.1.13]`

After the network information is input into the file save and exit

Run `netplan apply` to update the network information on the system

Now after we also had to navigate to the systemd-resolved file to configure DNS resolution

`nano /etc/systemd/resolved.conf`

Add the networks current DNS address and secondary DNS address to the respective "DNS" and "FallbackDNS" lines

Close and save the file, then restart the systemd-resolved service

To finish configuration, edit the hostname file to change the systems hostname

`nano /etc/hostname`

After the change reboot the system to have it take effect

That's it for basic config, now we move on to installing ansible

[*******BE SURE TO CONFIG UTIL FIRST*******](https://github.com/DeanPalovich/TEAM3-journal/wiki/Milestone-2#util)

### Ansible installation and SSH

Install Ansible and its requirements using the apt command

`sudo apt install ansible sshpass python3-paramiko`

Create a new file within /etc/sudoers to allow the deployer user to elevate without a password

`nano /etc/sudoers/team3`

Add the line "deployer   ALL=(ALL)   NOPASSWD: ALL"

Save and exit the file

Create a new RSA key pair to be used between systems for SSH Pub Key Authentication

`ssh-keygen -f deployer_rsa`

Enter an appropriate passphrase when prompted

Utilize `ssh-copy-id` to copy the public key onto the systems needed, in this case DHCP1/2 and util

`ssh-copy-id -i deployer_rsa.pub deployer@util-team3`

After the key is copied onto all the corresponding systems, enable the SSH authentication agent and add time for the agent to authenticate keys

`eval $(ssh-agent)`

`ssh-add -t 10000 deployer_rsa`

After completion all systems with the copied RSA key should allow free (passwordless) access to the systems through SSH


## Final Milestone

Create Ansible roles by:

       mkdir -p ansible/roles

next go into that directory

       cd ansible/

now you can add a inventory file such as inventory.txt

       nano inventory.txt 

add the following machines

       dhcp1-team3
       dhcp2-team3
       util-team3

now you can check the ping by:

       ansible all -m ping -i inventory.txt

You should see a green SUCCESS for each machine

You can also check their Ids by 

       ansible all -a id -i inventory.txt


To install a yum playbook command for Nginx

You need to install the role through Ansible Galaxy

       ansible-galaxy install geerlingguy.nginx -p roles/

Next make a playbook yml for Nginx 

       Nano Nginx.yml

add the following information in the file

       ---
       - name: Install Nginx package util-team3
         hosts: util-team3
         become: true
         roles: 
         - geerlingguy.nginx 

         tasks:
         - name: Install Nginx package
           yum:
             name: nginx
             state: present

Now run the following command to run the playbook

       ansible-playbook -i inventory.txt Nginx.yml

Now Nginx will be on Util-team3 

-----------------------------------------------

To add a local user with ansible playbook 

Next make a playbook yml for add user 

       Nano add-user.yml

add the following information in the file

       ---
       - name: Add user dan
         hosts: util-team3
         become: true
         
         tasks:
         - name: Install Nginx package
           user:
             name: dan
             home: /home/dan
             password: "{{ 'SYS265' | password_hash('sha512') }}"

Now run the following command to run the playbook

       ansible-playbook -i inventory.txt add-user.yml

Now dan will be on Util-team3 

-----------------------------------------------

To install a Apt playbook command for Apache

You need to install the role through Ansible Galaxy

       ansible-galaxy install geerlingguy.apache -p roles/

Next make a playbook yml for Apache 

       Nano Apache2.yml

add the following information in the file

       ---
       - name: Install Apache2 package mgmt2
         hosts: localhost
         become: true
         roles: 
         - geerlingguy.apache 

         tasks:
         - name: update package cache
          apt:
            update_cache: yes
         - name: Install Apache2 package
           apt: 
             name: apache2
             state: present

Now run the following command to run the playbook

       ansible-playbook Apache2.yml

Now Apache will be on mgmt2

-----------------------------------------------

To add a windows domain user with ansible playbook 

Next make a playbook yml for add user 

       Nano windows-add-user.yml

add the following information in the file

       ---
       - name: Add user dan windows domain user
         hosts: mgmt1-team3
         become: true
         
         tasks:
         - name: Create the user
           win_user:
              name: dan
              password: "{{ 'SYS265' | win_bcrypt }}"
              groups:
                - Users
                - Administrators
              state: present

Now run the following command to run the playbook

       ansible-playbook -i inventory.txt windows-add-user.yml

Now dan will be a windows admin user