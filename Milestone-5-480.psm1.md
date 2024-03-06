## License vcenter and vsphere/esxi 
* here is the site to use to follow the instructions https://docs.google.com/document/d/1avQsHJE68A-znwjsP7YhQ_WI_Q9WXnDYJt_2qUdjw8g/edit#heading=h.jww8hl80azp3

* You should have gotten an email from "[info@itacademy.brightspace.com](mailto:info@itacademy.brightspace.com)" if that didn't work, email professor to give you valid licenses like my fellow classmates and I did. 
* Once you get your licenses log into vmware and on xubuntu-wan hit the menu bar and click administration and go to license and select the licenses. 
* add the licenses and then assign them to the following below  
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/1f567fcb-1d86-480b-99ac-6c4b23f60a02)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/475b9b94-2bea-409e-9872-c211dea6cab6)

## Install vscode on xubuntu-wan and the powershell extension 

* install vscode make sure the directory you are in PS /home/dean

       pwsh
       sudo snap install code --classic
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2ca87946-51a8-4463-acff-35897f043ba9)
* now we want to install git 
       git config --global user.name "your_name"
       git config --global user.email "email@address.com"
       git config --list
* now we want to use wget to get the application
       sudo wget https://github.com/shiftkey/desktop/releases/download/release-3.1.1-linux1/GitHubDesktop-linux-3.1.1-linux1.deb
       ls
       sudo dpkg -i GitHubDesktop-linux-3.1.1-linux1.deb
* now in your applications in the top left, you can use the search bar and open it
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/52bc51a6-03a5-4476-bd75-14a58ddaa10e)
* now you want to configure your git and go clone your repository 
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/80c6e28b-1ca3-4745-aace-5c770862cc76)
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/ecc8d328-96c2-4645-8f1c-02a2daa26a3a)

* now go into the terminal type the following commands
       ls
       cd Documents
       cd GitHub
       cd tech-journal1
       git status
       ls
## Making directory for github
       mkdir modules
       cd modules
       mkdir 480-utils
       cd 480-utils
       New-ModuleManifest -Path .\480-utils.psd1 -Author 'DeanPalovich' -CompanyName 'SYS-480' -RootModule '480-utils.psm1' -Description 'vsphere 
       automation module for NET-SEC-SYS-480-DevSecOps'
       ls
       touch 480-utils.psm1
       cd ..
       cd ..
       ~ go back to techjournal1
       code .

* if this pops up for you, click trust authors
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/0bd5c98f-fdac-43bb-95d4-b8f4465ada44)

![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/2feeaac4-cae0-453e-8316-9d02b57217ed)

* The code. command will open visual studio command
* make sure to install the PowerShell module on the bottom right when prompted
* In 480-utils,psm1, type the code down below, then save/run the code

       function 480Banner(){
            Write-host "Hello SYS480-Devops"
        }
* type the following command down below
        cd modules
        $profile
        code $profile
       

        $env:PSModulePath = $env:PSModulePath + ":/home/user3/Documents/GitHub/techjournal1/modules"
* type the following down below
        $env:PSModulePath
        Import-Module '480-utils' -Force
        480Banner

* adding 480.json and 480driver.ps1

         touch 480driver.ps1
         touch 480.json

* now you can copy the following down below
* [480-utils.psm1](https://github.com/DeanPalovich/tech-journal1/blob/main/modules/480-utils/480-utils.psm1)
* [480-utils.psd1](https://github.com/DeanPalovich/tech-journal1/blob/main/modules/480-utils/480-utils.psd1)
* [480.json](https://github.com/DeanPalovich/tech-journal1/blob/main/480.json)
* [480driver.ps1](https://github.com/DeanPalovich/tech-journal1/blob/main/480driver.ps1)

*once done go to github desktop and push the repository to your main so that it copies over and does all the work for you
![image](https://github.com/DeanPalovich/tech-journal1/assets/123338565/bccccc42-c91c-4136-9924-ac3819c8f84b)
