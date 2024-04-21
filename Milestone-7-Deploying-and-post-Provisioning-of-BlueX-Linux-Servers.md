# 7.1 Create a Rocky 9.1 Base VM
* Download Rocky iso
* use the following link [Rocky 9.1 minimal version](https://dl.rockylinux.org/vault/rocky/9.1/isos/x86_64/) and install on Esxi like we have been doing in the previous labs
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

          curl -O https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
          sudo bash rhel-sealer.sh






