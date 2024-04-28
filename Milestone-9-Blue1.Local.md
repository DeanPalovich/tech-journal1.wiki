# Milestone 9: Blue.local

* you need to make 2 sysprepped vm one being Windows Server Core 2019 and Windows 10 LTSC
* make sure you go in and set up all the settings for Windows LTSC
* make a custom installation
* once in the computer click control + shift +f3 for the sysprep tool to pop up 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/f5c808d4-834f-4818-9a07-7cac501ebf3c)
* once in sysprep mode change the time to EST and update security

* set up Windows server 2019 with windows 10 at the same time
* accept the terms and click on custom install
* Windows will install and will take some time for the reboot

# Set up the domain controller

* install vmware tools by right clicking and click guest OS and Install VMware Tools
* note if your vm gui is bugged and cant scroll up click on it a few times for it to work

* on 2019 server run the following command down below 

            wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -o windows-prep.ps1
            Unblock-File windows-prep.ps1
             ./windows-prep.ps1
* the box will then reboot

* Take a snapshot of both boxes

* make a linked clone of server 2019 put it on Blue-LAN and name it dc-blue1 and power on the machine
* I made the following functions to add guest credentials 
https://github.com/DeanPalovich/tech-journal1/tree/main/ansible

* Windows-yml
* Windows-playbook-yml

* run the playbooks
