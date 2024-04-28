# Milestone 8 Putting the Sec in DevSecOps

* Use ansible for the SIEM installation for Wazuh
* on Ubuntu-wan use visual studio code and create a wazuh folder and make a file called wazuh.yml and add the following down below

           linux:
              hosts:
              children:    
                ubuntu:
                  hosts:
                    10.0.5.29:
                      hostname: ubuntu
                    10.0.5.30:
                      hostname: ubuntu-1
                  vars:
                     device: ens192

           vars:
           public_key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDbPcDEhznGHKcNd2QeGQmICz4Y+w0+VvjSYHbBhoQt6CxiVOnUrbKKK7+whhSUAb5JQa2W7+4CSdbI/4O8oMU8Y4Z4YrGV+gynJuPDtK1MtyKOuNwCGSlrE/WrSq3LWiJmw2YJvBVUCen+5Nll5S8/SG9U+WFi2d4tkWU+k5iIybqusnz44RkF19RxCHSV483Ka86d2Bh2kRhdVqQx8RolBIgb0jxxGaKzNhxh/ea4sAQ2s5thlHDTzMoe3XXMRQXeeTo92HwhXw35Fsj3Xwj3eK4y+BkIZbSKIh35VWnxwSgnneTzI68MllI1fBsRtkCn5HeWVje2ATqtSCsJ2U6CRRMzJdP12K8G3Tt7ycB0ABstlDfP55vijqdwoBm1bTOoSbkG8Ls+EJXIiJkGTn3huSQVnqxowGK08glCEELz6aJpwbm1JvFv7evbz2Kak7+BGayj6aFhkuuj4AYk6AF6N3c/wTpvDaW6l/Y0bYhHBNNtPptR0ZBKTNXPZFR6AEU= user3@xubuntu-wan"
           ansible_user: rangeuser
           prefix: 24
           gateway: 10.0.5.2
           name_server: 10.0.5.5
           domain: blue1.local
* Now we need to install the latest version of wazuh

           curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
* make task to make the wazuh server (will add code when push from vscode)

           - name: Create wazuh server via remote shell
             hosts: 10.0.5.29
             tasks:
             - name: Copy wazuh server to vm
               ansible.builtin.copy:
                 src: wazuh-install.sh
                 dest: /root
                 mode: u+rwx
                 become: true

* next run the following command down below
  
           ansible-playbook -i wazuh.yml --ask-pass wazuh-playbook.yml -K
* install the server and now you should be able to pull the wazuh agent 

           - name: Install the server 
              ansible.builtin.shell:
               cmd: bash ./wazuh-install.sh -a
               chdir: /root
              become: true
* to pull and untart the file follow the command below in vs script

            - name: Pull the tar file #grab tar file from wazuh and bring to ansible, do a pull instead of push
              ansible.builtin.fetch:
                 src: /root/wazuh-install-files.tar
                 dest: wazuh
              become: true


* now you will have a wazuh server 
* creat the wazuh agent 

       - name: Create wazuh agent via remote shell
         hosts: 10.0.5.30
         tasks:
          - name: Create wazuh agent 
            ansible.builtin.copy:
              src: wazuh-agent-4.7.0.deb
             dest: /root
            become: true
  
          - name: Installing wazuh agent
            ansible.builtin.shell: |
              sudo WAZUH_MANAGER='10.0.5.29' WAZUH_AGENT_GROUP='default' dpkg -i /root/wazuh-agent-4.7.0.deb
              sudo systemctl daemon-reload
              sudo systemctl enable wazuh-agent
              sudo systemctl start wazuh-agent
            become: true
* now you should have an agent within wazuh now 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/ee80c2cd-ab8d-4572-83fb-245944ff93ed)

