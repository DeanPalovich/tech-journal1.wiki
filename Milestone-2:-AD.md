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

* next you have to unblock the file to use it by `Unblock-File .\windows-prep.ps1`

* set the execution policy with `Set-ExecutionPolicy RemoteSigned`
* You can run the command with `.\windows-prep.ps1` and will have to make a password with it and reboot the vm
* Open up the notepad again and copy this text `C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml` and run it 
* When the vm turns off go into vm settings and remove the device iso and make it client and switch the network to 480-WAN and make a snapshot and call it "Base"


 
## Installing and config AD,DC and DNS with ubuntu box

* Before you can do anything on DC1 make an admin password and configure network shown below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/462efe78-7368-4034-bba8-6285db6eb6b2)

* now you can ssh and do the following below and change computer name to dc1-(yourname)


       Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
       Install-ADDSForest -DomainName "dean.local"
* after this command you will get the following screenshot and say "Y"
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/5894e01a-dae2-4aab-9ffc-56fd343739d2)
* do the following below 
       

       New-ADUser -Name dean-adm -AccountPassword (Read-Host -Prompt 'Enter a Password for this user' -AsSecureString) -Passwordneverexpires $true -Enabled $true
       Add-ADGroupMember -Identity "Domain Admins" -Members dean-adm.
       Install-WindowsFeature DNS
       Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ZoneFile "10.0.17.4.in-addr.arpa.dns"
       Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "dean.local" -IPv4Address "10.0.17.3"
       Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "dean.local" -IPv4Address "10.0.17.2"
       Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "dean.local" -IPv4Address "10.0.17.100" 
       Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.dean.local"
       Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1-dean.dean.local"
       Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.dean.local"
       Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.dean.local"

* now we can run a remote desktop command to remote desktop into dc with the commands below

       Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
       Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

* now on ubuntu you can do any of the following remote desktop applications https://www.debugpoint.com/best-remote-desktop-clients-ubuntu/#google_vignette
* I went with remmina because that's what I was taught to use and the following commands below on how to install 

        sudo apt update -y
        sudo apt install -y remmina remmina-plugin-rdp remmina-plugin-secret remmina-plugin-spice
        remmina

* To remote desktop you put the Ip address of the machine you want to remote desktop and then put the credentials in

* To install the rest of DHCP run the following command

       Install-WindowsFeature DHCP -IncludeManagementTools
       netsh dhcp add securitygroups
       Restart-Service dhcpserver
       Add-DhcpServerv4Scope -name "dean.local" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
       Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -LeaseDuration 1.00:00:00
       Set-DhcpServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain dean.local -DnsServer 10.0.17.4 -Router 10.0.17.2

* On your administrator account run this command below

 
       Add-DhcpServerInDC -DnsName dean.local -IpAddress 10.0.17.4
       shutdown /r





