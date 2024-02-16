## Installing Windows Certificate Authority

* We want to ssh in from xubuntu to dc1 and add the Active Directory Certificate Services.


       Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
       Install-AdcsCertificationAuthority -Credential (Get-Credential) -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 5 -CACommonName "dean-DC1-CA"

* It should look like this below
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/7d515ec8-93c2-411b-91bc-0b535f5bf52a)

* next you can restart dc1 and see it in the manager like down below 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/0157bab8-5f25-4214-8a8a-410cb930b82e)

## Getting Vcenter to the Domain

* Once the CA is added go into the vsphere by using a tab in xubuntu and on the left click the `Administration> to Single Sign On > to configurations`
* Click on Join AD
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/eeeae9b3-ecf3-445c-bd35-b99892a77a87)
* Enter your AD Credentials like down below and click join 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/bcf1bf1c-5982-430f-abac-49fde9d7e8b2)
* This is where I ran into problems as I could not join the domain and then I decided to restart the node to see if that would help my case and then my entire vSphere collapsed 

