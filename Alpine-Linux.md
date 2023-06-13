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

5. Unmount the DVD Drive by go to settings of the VM:
SCSI Controller -> DVD Drive -> Media -> None -> Apply

## Install sudo on Alpine
Sudo is not installed by default. 

1. Install sudo: `apk add sudo`

2. Only people in the group wheel are allowed to perform any command, as any user, and any group.
```
echo '%wheel ALL=(ALL) ALL' > /etc/sudoers.d/wheel
```
3. Add user into wheel group: `adduser <userid> wheel`

## Install Python on Alpine

We will need python to support Ansible 

1. Run a system update and upgrade
```
# apk update && apk upgrade --available 
fetch http://download.nus.edu.sg/mirror/alpine/v3.17/main/x86_64/APKINDEX.tar.gz
v3.17.2-300-g742ab8b6a3a [http://download.nus.edu.sg/mirror/alpine/v3.17/main]
OK: 4999 distinct packages available
(1/5) Upgrading alpine-conf (3.15.1-r0 -> 3.15.1-r1)
(2/5) Upgrading libcrypto3 (3.0.8-r0 -> 3.0.8-r2)
(3/5) Upgrading libssl3 (3.0.8-r0 -> 3.0.8-r2)
(4/5) Upgrading linux-virt (5.15.103-r0 -> 5.15.104-r0)
(5/5) Upgrading openssl (3.0.8-r0 -> 3.0.8-r2)
Executing busybox-1.35.0-r29.trigger
Executing kmod-30-r1.trigger
Executing mkinitfs-3.7.0-r0.trigger
==> initramfs: creating /boot/initramfs-virt
Executing syslinux-6.04_pre1-r11.trigger
/boot is device /dev/sda1
OK: 64 MiB in 69 packages
```

2. Install the latest version of Python i.e 3.x from the following command:
```
# apk add --update python3
(1/9) Installing libbz2 (1.0.8-r4)
(2/9) Installing libexpat (2.5.0-r0)
(3/9) Installing gdbm (1.23-r0)
(4/9) Installing libgcc (12.2.1_git20220924-r4)
(5/9) Installing libstdc++ (12.2.1_git20220924-r4)
(6/9) Installing mpdecimal (2.5.1-r1)
(7/9) Installing readline (8.2.0-r0)
(8/9) Installing sqlite-libs (3.40.1-r0)
(9/9) Installing python3 (3.10.10-r0)
Executing busybox-1.35.0-r29.trigger
OK: 117 MiB in 78 packages
```

3. Verify the installed Python version
```
server1:~$ python3 -V
Python 3.11.4
```


## Install Docker on Alpine

1. Open the APK repository configuration file:
```
$ su
# vi /etc/apk/repositories
```

2. Uncomment the following line:
```
http://download.nus.edu.sg/mirror/alpine/v3.18/community
```

3. To install Docker on Alpine Linux, run `apk add --update docker`.

```
apk add --update docker
fetch http://download.nus.edu.sg/mirror/alpine/v3.18/main/x86_64/APKINDEX.tar.gz
fetch http://download.nus.edu.sg/mirror/alpine/v3.18/community/x86_64/APKINDEX.tar.gz
(1/17) Installing ca-certificates (20230506-r0)
(2/17) Installing libseccomp (2.5.4-r2)
(3/17) Installing runc (1.1.7-r1)
(4/17) Installing containerd (1.7.2-r0)
(5/17) Installing containerd-openrc (1.7.2-r0)
(6/17) Installing libmnl (1.0.5-r1)
(7/17) Installing libnftnl (1.2.5-r1)
(8/17) Installing iptables (1.8.9-r2)
(9/17) Installing iptables-openrc (1.8.9-r2)
(10/17) Installing ip6tables (1.8.9-r2)
(11/17) Installing ip6tables-openrc (1.8.9-r2)
(12/17) Installing tini-static (0.19.0-r1)
(13/17) Installing docker-engine (23.0.6-r2)
(14/17) Installing docker-openrc (23.0.6-r2)
(15/17) Installing docker-cli (23.0.6-r2)
(16/17) Installing docker-cli-buildx (0.10.4-r5)
(17/17) Installing docker (23.0.6-r2)
Executing docker-23.0.6-r2.pre-install
Executing busybox-1.36.1-r0.trigger
Executing ca-certificates-20230506-r0.trigger
OK: 373 MiB in 100 packages
```

4. To start the Docker daemon at boot, run `rc-update add docker`.
```
# rc-update add docker boot
 * service docker added to runlevel boot
````

5. To start the Docker daemon manually, run `rc-service docker start`.

6. Execute `service docker status` to ensure the status is running.

7. Add 'docker-compose' in the 'Community' repository:
```
apk add docker-compose
```

8. Check docker-compose version:
```
# docker-compose version
docker-compose version 1.29.2, build unknown
docker-py version: 5.0.3
CPython version: 3.10.9
OpenSSL version: OpenSSL 3.0.7 1 Nov 2022
```
## Verify your installation

1. Run linux-dash docker container to verify

```
# docker run -d --net=host --name busydash husseingalal/busydash
Unable to find image 'husseingalal/busydash:latest' locally
latest: Pulling from husseingalal/busydash
Image docker.io/husseingalal/busydash:latest uses outdated schema1 manifest format. Please upgrade to a schema2 image for better future compatibility. More information at https://docs.docker.com/registry/spec/deprecated-schema-v1/
a3ed95caeb02: Pull complete 
77c6c00e8b61: Pull complete 
61b90c8094ba: Pull complete 
96b542aa9fae: Pull complete 
91e17655d143: Pull complete 
bdd6cb71a978: Pull complete 
03f992b49be8: Pull complete 
64e8468540cc: Pull complete 
14be491579b8: Pull complete 
30f74aaace40: Pull complete 
540b8cc897d9: Pull complete 
9f8716834f9f: Pull complete 
Digest: sha256:84aa3d2cd142e9954abe3a76af1c552d32c7c68ca415a5aa4ea522af3a38118c
Status: Downloaded newer image for husseingalal/busydash:latest
70a785e250ad80563ecc652e94090758d0f008aa6a65f7f7cbf5ebf74ebe7d50
```
2. Verify linux-dash by: `http://<IP_of_machine>`

## Persistent Automount CIFS/SMB on Alpine Linux

1. Install CIFS utilities from the following command:
```
# apk add --update cifs-utils
```

2. Add a line into `/etc/fstab`
```
//1.2.3.4/mydrive /mydrive   cifs uid=1000,gid=1000,credentials=/root/.smb-credentials,iocharset=utf8,noperm 0 0
```

3. Create a credential file at `/root/.smb-credentials`
```
user=myuser
password=raatahteiC1veiza8ahno8lu5quook
```

4. Enable automount on boot
```
rc-update add netmount boot
```









