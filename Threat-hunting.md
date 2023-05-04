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

## w1
go to C:\Program Files (x86)\ossec-agent\active-response\bin\analyze-scheduled-task.cmd

you will need to put quotes around "Program Files (x86)" to get into it

        @echo off

        setlocal enableDelayedExpansion

        reg Query "HKLM\Hardware\Description\System\CentralProcessor\0" | find /i "x86" > NUL && SET OS=32BIT || SET OS=64BIT


        if %OS%==32BIT (
            SET logFile="%programfiles%\ossec-agent\logs\scheduled-tasks.log"
        )

        if %OS%==64BIT (
            SET logFile="%programfiles(x86)%\ossec-agent\logs\scheduled-tasks.log"
        )

        set input=
        for /f "delims=" %%a in ('powershell -command "$logInput = Read-Host; Write-Output $logInput"') do (
            set input=%%a
        )

        powershell -command "$string = '%input%'; $match = select-string 'HKLM\\\\SOFTWARE\\\\Microsoft\\\\Windows NT\\\\CurrentVersion\\\\Schedule\\\\TaskCache\\\\Tree.*\\\\(\S*)\\r\\n' -inputobject $string; $taskName = $match.Matches.groups[1].value; $task = Get-ScheduledTask | where TaskName -EQ $taskName; $jsonTask = $task.Actions | ConvertTo-Json -Compress; try{$stream = [System.IO.StreamWriter]::new( '%logFile%', $true );'{\"ScheduledTaskAR\": ' + $jsonTask + ', \"TaskName\": \"' + $taskName + '\"}' | ForEach-Object{ $stream.WriteLine( $_ ) }}finally{$stream.close()}; exit"

## Wazuh manager 
now we go to /var/ossec/etc/ossec.conf and add the following

        <command>
           <name>analyze-scheduled-task</name>
           <executable>analyze-scheduled-task.cmd</executable>
           <timeout_allowed>no</timeout_allowed>
        </command>

        <active-response>
           <disabled>no</disabled>
           <command>analyze-scheduled-task</command>
           <location>local</location>
           <rules_id>115006</rules_id>
        </active-response>

now restart the service by 

        systemctl restart wazuh-manager

now we go to /var/ossec/etc/shared/default/agent.conf to put in the following

        <agent_config os="windows">
          <localfile>
            <location>logs\scheduled-tasks.log</location>
            <log_format>syslog</log_format>
          </localfile>
        </agent_config>

now we can go back to /var/ossec/etc/rules/local_rules.xml

        <command>
           <name>analyze-scheduled-task</name>
           <executable>analyze-scheduled-task.cmd</executable>
           <timeout_allowed>no</timeout_allowed>
        </command>

        <active-response>
           <disabled>no</disabled>
           <command>analyze-scheduled-task</command>
           <location>local</location>
           <rules_id>115006</rules_id>
        </active-response>

Restart Wazuh 

        systemctl restart wazuh-manager

head back to the /var/ossec/etc/shared/default/agent.conf

        <agent_config os="windows">
          <localfile>
            <location>logs\scheduled-tasks.log</location>
            <log_format>syslog</log_format>
          </localfile>
        </agent_config>

go to /var/ossec/etc/rules/local_rules.xml

        <rule id="115008" level="10">
          <decoded_as>json</decoded_as>
          <field name="ScheduledTaskAR.Arguments" type="pcre2" negate="yes">^null$</field>
          <field name="TaskName" type="pcre2">(.|\s)*\S(.|\s)*</field>
          <description>A new scheduled task "$(TaskName)" has been created on "$(ScheduledTaskAR.CimSystemProperties.ServerName)". The task will execute the command - "$(ScheduledTaskAR.Execute) $(ScheduledTaskAR.Arguments)".</description>
          <mitre>
              <id>T1053</id>
          </mitre>
        </rule>
  
        <rule id="115009" level="10">
          <decoded_as>json</decoded_as>
          <field name="ScheduledTaskAR.Arguments" type="pcre2">^null$</field>
          <field name="TaskName" type="pcre2">(.|\s)*\S(.|\s)*</field>
          <description>A new scheduled task "$(TaskName)" has been created on "$(ScheduledTaskAR.CimSystemProperties.ServerName)". The task will execute the command - "$(ScheduledTaskAR.Execute)".</description>
          <mitre>
              <id>T1053</id>
          </mitre>
        </rule>

Restart Wazuh 

        systemctl restart wazuh-manager


Now you have Sysmon on wazuh to monitor windows

## w1
Adding Apt Hunter 
 download this zip file https://github.com/ahmedkhlief/APT-Hunter/releases/download/v1.1-Stable/APT-Hunter-main-Windows-V1.1-Stable.zip
Open up Windows Powershell and put this command 

![image](https://user-images.githubusercontent.com/123338565/236299585-bd0abf49-25bd-4fd8-be45-841ceeaffc42.png)

![image](https://user-images.githubusercontent.com/123338565/236299630-129364b3-727d-47bc-9465-4845d87e4995.png)

Now that you ran that script a wineventlog will now be there

![image](https://user-images.githubusercontent.com/123338565/236300197-91c760cc-0a9a-40e7-877a-862ea5738b28.png)

Now you can run the Apt agent client 


Events Detected by APT-Hunter 

[ T1086 ] Detecting Powershell with Suspicious Argument using sysmon logs 

[ T1543 ] Detecting Sc.exe manipulating windows services 

[ T1059 ] Detecting wscript or cscript running script 

[ T1218.005 ] Detecting Mshta found running in the system 

[T1053] Detecting Scheduled Task manipulation 

[T1047] Command run remotely Using WMI 

[T1082] System Information Discovery 

[T1117] Bypassing Application Whitelisting with Regsvr32 

Prohibited Process connecting to the internet 

Detecting Psexec running in the system 

Detecting Prohibited Process connecting to the internet 

Detect Exchange Web service exploitation, such as ( CVE-2020-0688 ) 

Detecting password spray attack using security logs

Detecting Pass the hash attack using security logs 

Detecting Suspicious Attempt to enumerate users or groups using security logs 

Detecting Powershell Operation including TEMP Folder using Powershell operational logs 

Detecting Suspicious PowerShell commands using multiple event IDs using Powershell operational logs

Detecting Suspicious PowerShell commands using multiple event IDs using Powershell logs 

Detecting connecting RDP from socks proxy using terminal services logs 

Detecting connecting RDP from public IP using terminal services logs 

Detecting connection is initiated using WinRM from machine Powershell remoting 

Detecting connection is initiated using WinRM to machine Powershell remoting 

Detecting User Creation using Net command using security logs 

Detecting Process running in suspicious location using security logs 

Detecting Privilege Escalation using Token Elevation using security logs 

Detecting suspicious executable running using security logs 

Detecting suspicious PowerShell commands using security logs 

Detecting User Created through management interface using security logs 

Detecting Windows shutting down Events using security logs 

Detecting User added to local group using security logs 

Detecting User added the user to a global group using security logs 

Detecting User added the user to a universal group using security logs 

Detecting User removed from the global group using security logs 

Detecting User removed from the universal group using security logs 

Detecting User removed from the local group using security logs 

Detecting User removed from the global group using security logs 

Detecting User account removed using security logs 

Detecting Audit log cleared 

Detecting System audit policy changes using security logs 

Detecting scheduled tasks creation using security logs 

Detecting scheduled task deletion using security logs 

Detecting scheduled task updates using security logs 

Detecting schedule task enabled using security logs 

Detecting schedule task disabled using security logs 

Detecting Windows Defender took action against Malware using windows defender logs 

Detecting Windows Defender failed to take action against Malware using windows defender logs 

Detecting Windows Defender Found Malware using windows defender logs 

Detecting Windows Defender deleted history of malware using windows defender logs 

Detecting Windows Defender detected suspicious behavior Malware using windows defender logs 

Detecting Windows Defender real-time protection disabled using windows defender logs 

Detecting Windows Defender real-time protection configuration changed using windows defender logs 

Detecting Windows Defender scanning for malware is disabled using windows defender logs 

Detecting schedule task registered using scheduled tasks log Detecting schedule task updated using scheduled tasks log 

Detecting schedule task deleted using scheduled tasks log 

Detecting System Logs cleared using system logs 

Detecting Service Installed with executable in TEMP Folder using system logs 

Detecting Service installed in the system using system logs 

Detecting Service start type changed using system logs 

Detecting service state changed using system logs





        