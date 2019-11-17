
## Installation
- Shell as root
  - `sudo -i`
- OS version
  - `cat /etc/lsb-release` or
  - `lsb_release -a`
- List installed.
  - `dpkg --list`
- Update any dependencies before installation
  - `apt-get update`
  - `apt-get upgrade`
- Install a program
  - `apt-get install` *program*
- Remove a program
  - `apt-get remove` *program*
- Locate an executable
  - `which` *program*

## SSH
- Check if on keyring.
  - `ssh-add -l`
- Enable legacy options.
  - You don't want really want old key exchange methods, but if you try to connect to an old device (like a First Generation Apple TV)(not much chance of Bob running into that), SSH may complain that no matching key exchange method was found. [This article](https://www.openssh.com/legacy.html) explained why.
  - I got in and then needed to enable a legacy cipher. This login worked for my AppleTV.
  - `ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -oCiphers=+aes128-cbc frontrow@199.99.99.23`
  - (Not my real internal IP.)

## Disk utilization
- Partitions
  - `df -h`
  - `fdisk`
    - Just to look but don't touch...
    - `fdisk -l`
    - Do more...
    - [nixCraft](https://www.cyberciti.biz/faq/linux-disk-format/)

## Files and directories
- [OSTechNix](https://www.ostechnix.com/find-size-directory-linux/)
  - `du -h`
- Total space for a directory. You can specify multiple directories.
  - `du -s`
  - Or a grand total...
  - `du -c`

## System info
- `sysctl`
- `sysctl hw.memsize`
- `sysctl hw.ncpu`
- `sysctl -a | grep "cpu"`
- `lscpu`

## Archive a directory
- Compress:
  - In the directory you want to transfer...
  - `tar cvf name.tar *`
  - (where name is the name of the file you want to create.)
  - `gzip name.tar`
- Transfer with SFTP if you want to move it across devices.
- Unzip:
  - `tar -xzvf name.tar.gz`
