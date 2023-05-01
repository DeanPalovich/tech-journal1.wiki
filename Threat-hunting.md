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
Install Sysmon with Powershell and install thesysmon XML config files at https://wazuh.com/resources/blog/emulation-of-attack-techniques-and-detection-with-wazuh/sysmonconfig.xml

       .\Sysmon.exe -accepteula -i .\sysmonconfig.xml

## Wazuh manager 
go to /var/ossec/etc/shared/default/agent.conf file

