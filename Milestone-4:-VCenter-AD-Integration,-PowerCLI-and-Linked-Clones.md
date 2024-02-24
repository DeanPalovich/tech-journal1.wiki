## 4.1 Active Directory LDAPs SSO Provider
* We want to install the windows certificate authority
* We want to ssh in from xubuntu to dc1 and add the Active Directory Certificate Services.


       Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
       Install-AdcsCertificationAuthority -Credential (Get-Credential) -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 5 -CACommonName "dean-DC1-CA"

* It should look like this below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/7d515ec8-93c2-411b-91bc-0b535f5bf52a)

* next you can restart dc1 and see it in the manager like down below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/0157bab8-5f25-4214-8a8a-410cb930b82e)

## Getting vCenter to the Domain

* Once the CA is added go into the vSphere by using a tab in xubuntu and on the left click the `Administration> to Single Sign On > to configurations`
* Click on Join AD
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/eeeae9b3-ecf3-445c-bd35-b99892a77a87)
* Enter your AD Credentials like down below and click join 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/bcf1bf1c-5982-430f-abac-49fde9d7e8b2)
* This is where I ran into problems as I could not join the domain and then I decided to restart the node to see if that would help my case and then my entire vSphere collapsed 
## Fixing the problem
* make sure that your vSphere is healthy and may take some time to get back up
* the issue I had where I couldn't set the domain was because my times were off for my esxi, dc, and vsphere
* we have to make sure all the time clocks are connected 

* for vCenter go into vCenter Management interface -> time -> set to host 
* for ESXI you went to ESXI host ->  Configuration > Time Configuration > Properties > pool.ntp.org DC: 
* for dc1 windows cmd you put `w32tm /config /manualpeerlist:pool.ntp.org /syncfromflags:manual /update` 
* for dc1 going into powershell and run these commands `Stop-Service w32time` and `Start-Service w32time`
* vSphere will take a whole to update so now you can do the next steps on dc 
* go into active directory computers and users in the tools tab shown below and make a new operational unit call it 480
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/0fd368b2-8e6f-4d18-8194-05fe7796282c)

* do the same but make it in 480 called Accounts
* make another one inside Accounts and call is ServiceAccounts 
* It should look something like this down below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/9323d543-b319-4505-ba9b-d16736590dba)
* now we want to make a new user to control the vCenter and call it vcenteridap with a strong password 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/80f3d9d7-a736-4a58-99d2-bbb184c47a83)

* Do a reboot of DC1 and run the following command below and to get the SSL certificate

      openssl s_client -connect dc1-dean.dean.local:636 -showcerts

* will get something to look like this down below

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/add0e0d6-8dff-42f8-8fb6-d5a9f70b496f)

* next we will go into DC1 and in the accounts tab add your adm user simply by going into users and dragging it into 480>Accounts tab and then make a new group call it vcenter-admins

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/431ce71f-7d94-4b32-a781-49bfc2cafcc9)

* add your adm user account into that group 

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/64fa2d2a-13e6-4877-9e5e-f5eb32a68d2b)

## vcenter Identity Source
* go back into vcenter and enter the following below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/a805df7c-76bd-4501-bbf9-75f09c89fa76)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/bf86014a-c736-483e-8b25-44ea1d6d6ccf)

* note for me was my primary server url was ldaps:..dc1-dean.dean.local 

* now you should be able to see it down below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/e1110c8e-636c-45ad-a3ae-9d2a75fad970)
* go into users and groups and click on groups and go into administrators tab 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/7601b547-497c-4007-9bd9-80383ed1a3c9)
* edit it have your user down there like below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/861df01c-fedf-4ba4-afa3-d0519ae0906f)

* I ran into an issue where my group didnt work and vsphere was not having it so I had to manually put dean-adm, shown below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/6fb1724b-9f6c-47c7-b701-52187370c8ef)

* now my user is signed in vsphere and set the single sign on identity sources to your user for default
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/1561cccf-ccce-4452-a6cd-e736d9cc1e7b)

## 4.2 Powershell, PowerCLI and Our First Clone

* head onto xubuntu wan and put down these commands for ansible and powerCLI Dependencies link here https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/
### Ansible commands 
     sudo apt install sshpass python3-paramiko git
     sudo apt-add-repository ppa:ansible/ansible
     sudo apt update
     sudo apt install ansible
     ansible --version


     cat >> ~/.ansible.cfg << EOF                                                              
     [defaults]
     host_key_checking = false
     EOF

### PowerCLI commands
     sudo snap install powershell --classic
     pwsh
     Write-Host $PSVersionTable
     Install-Module VMware.PowerCLI -Scope CurrentUser
     Get-Module VMware.PowerCLI -ListAvailable
     Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
     Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false

* we can use `pwsh` command to use access from powershell within linux
* you want to run the command below since that will connect our vcenter 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/c620f8f2-6e9f-48e5-a010-48789ca1215e)

* now we want to run the command `Get-VM` to see our vms we have listed 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/6ba6a995-1006-4fab-80a3-f01266db38ff)

* now we can use that command again to find our vm name with the commands down below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/f81c48f0-df4f-4c10-8666-efe9580e95fa)
* we can also take a snapshot of the vms with the `Get-Snapshot`
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/a18391c8-d7ff-409e-9a93-7e6f75378fb7)
* we also have `Get-VMHost` to see the host VM
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/ae98f071-dcd0-4c70-8d9e-3eee6eb7dcc7)
* We have `Get-DataStore` to see the datastores on the vcenter
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2f2b130f-e99e-4e8b-a23c-9d9f3aa38d0e)

* the `$ds` command is what sets what datastore to use
       $ds = Get-Datastore -Name “datastore1-super16”

* `$linkedClone` commands are for the links of the clone vms you make and you can make one with the command below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/770c37b6-30d1-4780-94a8-5830ef5e0a73)
* another example 
       $linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

* we can make a new vm with the `$newvm` command and we will make "server.2019.gui.base"

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/028bc41c-d1cc-4f91-bb8b-93c95ff512c0)

        $newvm = New-VM -Name “server.2019.gui.base” -VM $linkedvm -VMHost $vmhost -Datastore $ds
* will take some time but once thats finished you can check with `$newvm`
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/796267a0-3ba4-4f89-a273-72d7f18fbb10)
* we can make a new snap shot with the command below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/5d8c29ba-a8bf-44b8-a6ee-998bf21a0c01)

* we can check that it installed with the command below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/9c2c654f-2ad0-4b92-8160-c74a3348cfd0)
* we can remove the linked clone by running this command
        $linkedvm | Remove-VM
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/edf51d2e-584f-4ab9-8c33-05f694ecc7fd)
* Had to make a PowerCLI script and call it cloner.ps1 had a reference from https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots/
[Cloner.ps1](https://github.com/DeanPalovich/tech-journal1/blob/main/Cloner.ps1)

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/13b13ad3-d7c3-485c-acbc-61666cd9197d)

## Milestone 4.3 Ubuntu Server Base VM and Linked Clone

* make 2 new folders one being called `PROD` and the other being `BASEVM` and put the clones in `BASEVM` and non clones in `Prod`
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/642adb91-4e80-4646-b2b5-e39aa25a6636)
* next download ubuntu server 22.04.4 link here https://ubuntu.com/download/server and put it on datastore2 with isos file to be able to make a vm in esxi
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/33d23f9d-150f-4081-aee1-a86b56772b91)

* Create a new vm follow below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/7cbb500b-ee32-44ca-b033-8cabcb23c936)

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/1fd31155-88a6-4c42-8ae5-edcc9c8e594c)

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/473aa750-c164-486f-9eef-98acec539646)
* put that in your Basevm folder 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/6d48397e-eab9-4735-b9e2-780e6286dc66)
* now go into ubuntu server power it on and do the basic configs and you can follow this guide https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/
* set the user like down below and make any password you want
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2f17aa60-03cc-43aa-a11a-8973db68079b)

* make sure to install OpenSSH Server when done installing you will be prompted a reboot and do so to keep moving on
* once you are in we want to get rid of IPv6 so run the following commands below
           sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
           sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
           sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
* there will be a script we have to on the link provided above and here is the command to do so below
           wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh
* once it installs run the command with 
           sudo bash ubuntu-server.sh
* now you can shut down and get ready to clone it into awx
* now you can run the following codes below

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/f072f537-7a68-4a01-943b-f5c96feaabae)

* then you can use the cloner to finish the steps easily 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/03fc26fe-4f27-4f5f-8345-8a009db9485a)

* and you should have awx and connected to the network and dhcp ip but going and check the ip
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/818a0e6e-df36-4966-8e41-8ba98d7a2f26)

