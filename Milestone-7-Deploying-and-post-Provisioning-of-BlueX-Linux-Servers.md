# 7.1 Create a Rocky 9.3 Base VM
* Download Rocky iso
* use the following link [Rocky 9.3 version](https://rockylinux.org/download) and install on Esxi like we have been doing in the previous labs
* Copy the following information down below and make sure it is thin provision

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/1242f536-6d8f-4797-bdf3-1f32291ddde8)


![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/4c4957fd-1ba3-43ed-a83f-cc6046247a13)


![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/9a0fcaa0-2afe-479c-90ed-049dca48b25e)

* Go into the Rocky box, run the installer, and make sure to customize the installer in these areas

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/94a3b109-31bb-4ac9-9b74-12f736b3082b)

* in software make sure that minimal install is there and standard install for rocky
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/a3a241c4-a0ce-48f4-99a3-cfa9d4fdc5f5)

* then click Begin to install for your rocky box, It may take a while for the installation so I recommend this link to pass the time https://www.youtube.com/@Dazzkel

* to add the script type in the following command down below

          curl https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
          sudo bash rhel-sealer.sh
* if you run into an issue saying hostname not found follow the commands down below

* Open Terminal
* Type su and enter to log in as the super user
* Enter the root password
* Type cat /etc/resolv.conf to check what DNS server your Fedora using. Mostly this will be your Modem IP address.
* Now we have to Find a powerful DNS server. Luckily there is a open DNS server maintain by Google.
* Go to [this page](https://developers.google.com/speed/public-dns/docs/using) and find out what are the "Google Public DNS IP addresses"
* Today those are 8.8.8.8 and 8.8.4.4. But in future those may change.
* Type vi /etc/resolv.conf to edit the resolv.conf file
* Press Esc + i for insert data to file
* Comment all the things in the file by inserting # at the begin of the each line. Do not delete anything because can be useful in future.
* Type below two lines in the file

        nameserver 8.8.8.8
        nameserver 8.8.4.4

* -Type Esc + : and then wq for save and exit

* Now you are done and everything works fine (Not necessary to restart).

*take a snap shot of rocky and name it base

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/cc09ecb3-0341-4048-af4a-76f7bee220db)


# 7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw


* go to 480-fw and follow the lines of code down below 

           configure
           show protocols
           set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
           commit
           save   
     
* using ansible to make a playbook to create DHCP pool on fw-blue1
* Create the vyos-config.yml file and the fw-blue1-vars.yaml file
* Open fw-blue1 and put down the following codes 

         configure
         show service
 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/d189e421-6501-47cd-9a4b-baa36b3c5423)

* go back into Xubuntu-wan and run the ansible playbook command down below 

          ansible-playbook -i inventory/fw-blue1-vars.yaml --ask-pass vyos-blue.yml

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/5ce42540-0684-4488-9dda-ba1bd0d6eb56)

* create 3 rocky linux clones with 480 utils 

* Create a public key by going to the linux terminal and enter the following below
            mkdir -p $Home/.shh
            chmod 0700 $HOME/.ssh
            ssh-kegen
            cat id_rsa.pub
* use this for linux
# 7.3 - 7.4
Here is the updated codes 
* [all codes ](https://github.com/DeanPalovich/tech-journal1)
* [all ansible codes ](https://github.com/DeanPalovich/tech-journal1/tree/main/ansible)
* [all inventory codes ](https://github.com/DeanPalovich/tech-journal1/tree/main/ansible/inventory)

