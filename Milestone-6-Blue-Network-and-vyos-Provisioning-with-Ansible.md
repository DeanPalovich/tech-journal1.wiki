## Blue Network and VyOS provisioning with ansible
* We are going to have to change the files up a little bit but will # the old ones so that they are still in the file

* on xubuntu wan enter the following code in editor to make a vswitch

         function Create_vSwitch([string] $vSwitchName, [string] $portGroupName){
              try{
                  Write-Host $vSwitchName
                  Write-Host $portGroupName

                  New-VirtualSwitch -VMHost '192.168.7.26' -Name $vSwitchName
                  Get-VMHost '192.168.7.26' | Get-VirtualSwitch -name $vSwitchName | New-VirtualPortGroup -Name $portGroupName
               }
               catch{
                   Write-Host "Error with virtual switch and port group creation."
                   exit
               }
           }

* to use the clone feature you need to make a new linked clone of the vyos base image and call it blue1-fw
* put this code in 480 driver 


            #Milestone6-Blue1
            Write-Host "Create a new virtual switch and port group"
            $vSwitchName = Read-Host -Prompt "Enter the name of the virtual switch you wish to create"
            $portGroupName = Read-Host -Prompt "Enter the name of the port group you wish to create"
            Create_vSwitch -vSwitchName $vSwitchName -portGroupName $portGroupName
            Get-VirtualSwitch
            #Get-IP -vmName '480-fw' -vcenter_server 'vcenter.dean.local'
            #New-Network -networkName 'BLUE1-LAN' -esxi_host_name '192.168.7.26' -vcenter_server 'venter.dean.local'


* making a utility function with 480-utils psm1 which can start any number of vms with the name
 

            function VMStatus([string] $vmToCheck){
                Get-VM -Name $vmToCheck
            }
            function VMStart([string] $vmToStart){
                try{
                    Get-VM -Name $vmToStart
                    Start-VM -VM $vmToStart -Confirm
                 }
                 catch {
                     Write-Host "Your VM is already on"
                  }
             }

             function VMStop([string] $vmToStop){
                 try{
                     Get-VM -Name $vmToStop
                     Stop-VM -VM $vmToStop -Confirm
                 }
                 catch {
                     Write-Host "Your VM is already off"
                 }
              }

* in the 480 driver

              #Milestone6.2
              # Create Start and Stop Function
              $vmToCheck = Read-Host -Prompt "Enter the name of the virtual machine you would like to check the status of"
              VMStatus -vmToCheck $vmToCheck
              $vmToStart = Read-Host -Prompt "Enter the name of the virtual machine you would like to start"
              VMStart -vmToStart $vmToStart
              Get-VM
              $vmToStop = Read-Host -Prompt "Enter the name of the virtual machine you would like to stop"
              VMStop -vmToStop $vmToStop
              Get-VM



### ansible

* to install ansible on your machine you need to type the following commands down below which are the ones from [here](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/)

          sudo apt install sshpass python3-paramiko git
          sudo apt-add-repository ppa:ansible/ansible
          sudo apt update
          sudo apt install ansible
          ansible --version
          cat >> ~/.ansible.cfg << EOF                                                               
          [defaults]
          host_key_checking = false
          EOF

* run this command afterwards to 

         cd ansible
         ansible vyos -m ping -i inventory/fw-blue1-vars.txt --user vyos --ask-pass


* make a new folder called inventory and within inventory make a file called fw-blue1-vars.txt
* Open the file you made and then enter the following down below

        [vyos]
        10.0.17.102 hostname=fw-blue1 mac=00:50:56:bd:31:ba wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

        [vyos:vars]
        ansible_python_interpreter=/usr/bin/python3

* Go to the config.boot.j2 and save the file
* in terminal run this command

        cd ansible
        ansible-playbook -i inventory/fw-blue-vars.txt --user vyos --ask-pass vyos-config.yml

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2fb24958-41f1-472a-97ec-6f31991d5e16)


* Demo video link down below

https://drive.google.com/file/d/1K7Hrkn_tgbYkRcRduWraxUs9inLwS8LL/view?usp=sharing

