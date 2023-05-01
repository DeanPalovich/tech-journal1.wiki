# Threat hunting
## mgmt01
If you have not done so add W1 to wazuh manager by clicking add new agent

pick windows 

ip to 172.16.200.10

select group of your choice

![image](https://user-images.githubusercontent.com/123338565/235506465-9e90746e-3b0d-4367-90d2-fca907bcb111.png)

then start the agent in powershell

       NET START WazuhSvc

## w1


## Final Milestone
Start by navigating to the file housing the netplan yaml file

nano /etc/netplan/"filename.yaml"

Add the corresponding network information below your network interface

      dhcp4: no

      addresses: [172.16.1.151/24]

      gateway4: 172.16.1.2

      nameservers:

        addresses: [172.16.1.12, 172.16.1.13]

After the network information is input into the file save and exit

Run netplan apply to update the network information on the system
to install docker you need to run a sudo update first 

      sudo apt update

then install the packages it belongs to 

      sudo apt install apt-transport-https ca-certificates curl software-properties-common

Then add the GPG key for the official Docker repository to your system:

      curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Add the Docker repository to APT sources:

      sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

This will also update our package database with the Docker packages from the newly added repo.
Make sure you are about to install from the Docker repo instead of the default Ubuntu repo:
      
      apt-cache policy docker-ce

Finally Installing Docker 

      sudo apt install docker-ce

Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running:

      sudo systemctl status docker

The output should be similar to the following, showing that the service is active and running:

      Output
      ● docker.service - Docker Application Container Engine
           Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
           Active: active (running) since Tue 2020-05-19 17:00:41 UTC; 17s ago
      TriggeredBy: ● docker.socket
             Docs: https://docs.docker.com
         Main PID: 24321 (dockerd)
            Tasks: 8
           Memory: 46.4M
           CGroup: /system.slice/docker.service
                   └─24321 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock


Make a docker-compose.yml by 

       nano docker-compose.yml

Then add these details to the container

       version: '3.2'
       services:
         web:
           image: mediawiki
           ports:
             - 80:80
           volumes:
             # - ./LocalSettings.php:/var/www/html/LocalSettings.php
             - database:/var/www/data
             - images:/var/www/html/images
        volumes:
            database:
            images:

Next run the docker compose command by:

       sudo docker-compose up -d

make sure firewall is open by 

       sudo ufw status

if status is inactive

       sudo ufw enable

next add port 80 to firewall

       sudo ufw allow 80

Navigate to your site now by 

        http://172.16.1.151:80

Setup your wiki settings on the GUI

Transfer your localsettings folder with 

       scp ./LocalSettings.php:/var/www/html/LocalSettings.php

Uncomment in the compose doc

Now you have media wiki set up
