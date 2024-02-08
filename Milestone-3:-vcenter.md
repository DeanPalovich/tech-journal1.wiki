* First thing we want to do is go into the xubuntu settings and change the DVD drive to Datastore ISO VMware VCSA ESXI 8, make sure to hit the connect box to the right of it
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/770e37a3-dd70-4d47-9754-de4065020f70)
* Open xubuntu and you should be able to see the mounted VMware VCSA mounted
* Next run the command down below 

       cd /media/dean/VMware\ VCSA/vcsa-ui-installer/lin64/
       ./installer

* Now the installer will pop up like shown below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/03de33b9-d027-4fb0-a0e9-6a3b433135ee)

* You click on install and and make sure to set the ESXI host to your network assignment
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/f8a533f5-5493-46c0-a465-6a6d3922dc2f)
* Enter your root username and password for ESXI and install the certificate
* make sure to set hostname as vcenter and stick with the default options and make sure to enable thin disk mode
* copy the configurations down below for network settings 

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/47bd15e3-e820-4f6d-bb4a-616a7bcb0e5b)
* finish the installation and then you'll be on stage 2 

* If this works for you set up synchronization mode and type the following down below, If it doesn't work ask your professor to bypass this process by setting the time with your esxi machine.
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/1fab698a-020d-40f9-b14f-e65e41895b2e)

* for SSO configurations enter vsphere.local and set up the password as the one you set before. 
* for stage 2 now log into your vcenter `https://vcenter.dean.local:443` and use the login as administrator@vsphere.local
* now you want to do the following below and make a new datacenter called (480-Devops)and a new host with your network assignment IP address
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2bef1200-8af2-460e-b567-7548345102b3)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/377b9d19-6488-43d6-b29b-5058c7451894)

* finishing results should look like this 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/a8ecf1c3-8d79-4bed-9b12-f0a21d5240c2)

* and you should be able to see your vms below

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2c67c5a0-8f06-450f-958a-4ffa93629485)


