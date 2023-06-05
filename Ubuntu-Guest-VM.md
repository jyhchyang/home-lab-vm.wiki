## To create a Ubuntu Hyper-V VM

1. Select Quick Create from Actions Menu

2. Select **Ubuntu 22.04 LTS**

3. Click on **More Options**

4. Select **LAN Virtual Switch** for Network

5. Choose **Create Virtual Machine** to start the installation process

6. Once the installation complete, click on **Edit settings** to edit the VM 

* Memory: 4096 MB
* Enable Dynamic Memory: 512 MB (min) to 8,192 MB (max)
* No. of virtual processor: 4
* Select all Integration Services

7. Choose **Connect** to launch the VM

8. Update the software using **Software Updater**

## Update and Upgrade software

1. Fetch update software list: $`sudo apt-get update`
 
2. Update Ubuntu software: $`sudo apt-get upgrade`

3. Reboot the Ubuntu box: $`sudo reboot`

## Install SSH for remote login

1. Install openssh: $`sudo apt-get install openssh-server -y`

2. Enable ssh service: $`sudo systemctl enable ssh --now`
 

## Install software

1. Openssh: $`sudo 
2. Python 38: $`sudo snap install python38`

3. Git: $`sudo apt install git`





## Mount CIFS share permanently on Ubuntu

1. Install CIFS Utilities
```
$ apt-get install cifs-utils
```

2. Create directory
```
$ sudo mkdir /mnt/app
```

3. Create SMB Credential file: `/.smbcredentials`
```
username=administrator
password=password
```

4. Run command to get your gid and uid. 
```
$ id <username>
```

5. Edit the fstab
```
$ sudo nano /etc/fstab
```

6. Add below line to the end
```
//<IP Address of VM host>/Shared_Folder /mnt/cifs cifs credentials=/root/.smbcredentials,iocharset=utf8,gid=0,uid=0,file_mode=0777,dir_mode=0777 0 0
```

7. Mount the shared folder
```
$ sudo mount -a 
```



