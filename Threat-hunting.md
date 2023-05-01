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

       <agent_config os="windows">
         <localfile>
         <location>Microsoft-Windows-Sysmon/Operational</location>
         <log_format>eventchannel</log_format>
         </localfile>
       </agent_config>

go to /var/ossec/etc/rules/local_rules.xml

        <group name="windows,sysmon,">
 
          <rule id="115006" level="6">
            <if_group>windows</if_group>
            <field name="win.eventdata.ruleName" type="pcre2">^technique_id=T1053,technique_name=Scheduled Task$</field>
            <field name="win.eventdata.eventType" type="pcre2">^CreateKey$</field>
            <description>A Newly Scheduled Task has been Detected on $(win.system.computer)</description>
            <mitre>
                 <id>T1053</id>
            </mitre>
          </rule>

          <rule id="115007" level="0">
            <if_sid>115006</if_sid>
            <field name="win.eventdata.targetObject" type="pcre2">^HKLM\\\\SOFTWARE\\\\Microsoft\\\\Windows NT\\\\CurrentVersion\\\\Schedule\\\\TaskCache\\\\Tree\\\\Microsoft\\\\Windows\\\\UpdateOrchestrator$</field>
            <description>Suppression rule for scheduled task created by update orchestrator</description>
          </rule>

        </group>