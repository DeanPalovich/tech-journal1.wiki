# SuperMicro Decommission

* Grab a USB with Rufus that has [Gparted](https://gparted.org/download.php) installed on it if not install it yourself 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/18a7495c-60b8-4c7b-bdb9-6424a0674fda)

* Plug the new drive into your super, access the IPMI interface of your Super, enter the remote access iKVM and hit f11 to enter the boot menu when prompted

* Select the GParted Live (Default Settings) option

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/b709401f-15ce-4317-a9d0-a58d2dfc6a2e)

* [Enter] for default: Don’t touch keymap

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/1f29ca2c-b5ca-418a-96e1-a789a7bda609)

* Accept defaults for the following below 

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/b3042d06-70f7-4f79-a356-f2a870bfb9a8)


* Upon booting, Gparted should open up to a partition viewer that should show you /dev/sda by default. In the following screenshot, this Supermicro server has 2 drives, multiple partitions setup for ESXI, additional datastores, etc. Note: Some Supermicro servers may have a singular drive or not have as many additional partitions. Regardless, you should delete all of the partitions on /dev/sda, select all partitions that do not show as unallocated and either click the red X at the top left OR left click>delete.


* Make sure to delete all partitions on your Supermicro’s system drives, your Supermicro may have multiple system drives, but please ensure that you DO NOT delete your USB drives partitions (Pay attention to the size of the drives and the partition labels)!!
Delete all partitions on your Supermicro drives until you have one singular unallocated space.
Make sure to click the green checkmark to apply your changes! you should see something like this

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/f4ef3bf3-ad61-40dd-ba30-dff05cdb5d8c)

* Once done reboot the machine and the server should be back how it started back in lab 1

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/57933fc3-3447-4bd8-babf-d55e962927ef)


