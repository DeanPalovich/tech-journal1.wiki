## Blue Network and VyOS provisioning with ansible
* We are going to have to change the files up a little bit but will # the old ones so that they are still in the file

* will have to check back at the functions but the code can be found here [cool code here](https://github.com/DeanPalovich/tech-journal1/blob/main/modules/480-utils/480-utils.psm1)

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
         ansible vyos -m ping -i inventories/fw-blue1-vars.txt --user vyos --ask-pass


* make a new folder called inventories and within inventories make a file called fw-blue1-vars.txt
* Open the file you made and then enter the following down below

[vyos]
10.0.17.102 hostname=fw-blue1 mac=00:50:56:bd:31:ba wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

        [vyos:vars]
        ansible_python_interpreter=/usr/bin/python3

* Go to the config.boot.j2 and save the file
* in terminal run this command

        cd ansible
        ansible-playbook -i inventories/fw-blue-vars.txt --user vyos --ask-pass vyos-config.yml

* Demo video link down below \/

