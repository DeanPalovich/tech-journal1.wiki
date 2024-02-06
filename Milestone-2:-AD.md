## Sysprepping Windows
* Create a new VM with an ISOS on datastore2 which you can get from cybershare drive and name it dc1
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/4ea65484-9687-489e-a078-8393bff3ff05)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/27f8e3c2-a4f3-4a72-b27a-33e55155857a)

* Power it up and run through the boot normally and boot it from the USB/DVD. Might take some time. 
* Go through the installer and when you choose OS to install choose standard evaluation desktop experience. Make it a custom install and continue going until you see make a new administrator password
* DONT make a new password and hit CTRL+SHIFT+3 to enter audit mode
* Once you are in enter PowerShell through admin by left clicking and selecting administrator window. 
* Go into Sconfig and change settings to manual and to DownloadOnly and set date and time to UTC-05:00 Eastern
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/616ca0ec-1406-47b9-94cd-3be518d1449d)

* Next you want to download and install updates which will take a while to process them all so watch a youtube vid https://www.youtube.com/@dazzkel4593 or do something in the meantime.

* You may need to do this up to 2-3 times until you see the image below.

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/c0e46fad-c0c8-48c4-a996-f6230998ef88)

* After the updates are complete you can do the following below and install VMWare Tools
 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/6d8fb137-9d24-4f8f-928e-d5cdc0a11c9d)
* go back in the vm and in the vm file explorer click on DVD drive and run setup64 and restart when the message shows up.
* next use a `wget https://tinyurl.com/480sysprep -OutFile windows-prep.ps1`
* Open it with notepad `notepad ./windows-prep.ps1` and make the changes down below

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/03daeced-9a8b-4dd2-b613-8ea3b32b1eb2)

`nano /etc/dhcp/dhcpd.conf`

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
       set nat source rule 10 outbound-interface name eth0
       set nat source rule 10 translation address masquerade
       commit
       save

* you should have correctly configured the firewall to be able to ping the default gateway - 192.168.7.250. 

## xUbuntu and proof

* Create a new vm with xUbuntu

* copy the following inputs down below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/25c5b408-d28d-43e3-9ac9-8dea72a6cdf4)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/6c85f9f2-5114-4b16-8f03-ddb406cdca06)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/57bb3c03-a115-47ce-b322-df4b8a990170)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/7ab785c8-4286-438e-a164-770db03bdab5)

* power on the xbuntu and select minimal installation select defaults and make an account 
* enter the console and run the following command as a root user

       wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh

* after the script has finished run the following command

       rm '.deb ubuntu-desktop.sh
       shutdown -h now

* take a snapshot of the vm by right click and name it to base and save. 
* go into the vm settings and put it on the 480-WAN network and power it on.
* select CD/DVD drive on host device 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/e81bdb02-6dc2-47ab-80bc-4c33075fea72)

* Edit the wired connection to look like the one below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/1679e732-6ce8-4e00-a2ef-31a669515eb9)

* you should be able to access champlain.edu and use tracepath in the console as well as ip address 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/eca1fbd1-f304-43a7-bba7-31ef6135ce49)

## ESXI Update Installation
* If you want to update Your ESXI, put your host into maintenance mode. run the installer again on your server as you were in steps 1.
* When updating make sure to click your local device data and click upgrade and preserve data, let the installer run and now you should have an updated Esxi to work on. 




