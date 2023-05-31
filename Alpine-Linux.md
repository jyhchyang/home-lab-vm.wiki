# Setting Alpine Linux as the container OS in the VM guest

## Prepare ISO

1. Download Alpine Linux ISO from [Alpine Linux Downloads](https://www.alpinelinux.org/downloads/)

2. Select the Virtual version for x86_64

3. Save the ISO file into a folder

## To create a Hyper-V VM

1. Start with New Virtual Machine Wizard

2. Specify Name and Location:
* Name: apline vm
* Location: any folder or use the default folder

3. Specify Generation: **Generation 2**

4. Assign Memory: **1024 MB**

5. Configure Networking: **LAN Virtual Switch**

6. Connect Virtual Hard Disk:
* Create a virtual hard disk
* Size: 20 GB

7. Install options: Install an operating systems from a bootable file (ISO)
* Select the Alpine linux ISO image you have downloaded

8. Click **Finish**

9. Select the VM and go to Setting
* Management Intgeration Services: select all

10. Start the VM

## Configure Alpine Linux

1. Login as root
```
localhost login: root
```

2. Start setup-alpine
```
localhost:~# setup-alpine
```

3. Configure the Alpine Linux:
```
Select keyboard layout: [none]: 
Enter system hostname (short form, e.g. 'foo') [localhost] myalpine
Which one do you want to initiatize? (or '?' or 'done') [eht0]
Ip address for eth0? (or 'dhcp', 'none', '?') [dhcp]
Do you want to do any manual network configuration? [no]
Enter and re-enter your password
Which timezone are you in? ('?' for list) [UTC] Singapore
HTTP/FTP proxy URL? (e.g.'http://proxy:8080', or 'none') [none]
Which NTP client to run? ('busybox', 'openntpd', 'chrony', or 'none') [chrony]
Enter mirror number (1-46) or URL to add (or r/f/e/done) [1] f
Which SSH server? ('openssh', 'dropbear', or 'none') [openssh]
Which disk(s) would you like to use? (or '?' for help or 'none') [none] sda
How would you like to use it? ('sys', 'data', 'lvm' or '?' for help) [?] sys
WARNING: Erase the above disk(s) and continue? [y/N] y
```

4. After the setup has completed, power off the VM
```
localhost:~# poweroff
```










