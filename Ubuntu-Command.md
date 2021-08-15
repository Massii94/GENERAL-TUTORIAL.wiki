1- install ssh
sudo apt update
sudo apt install openssh-server

sudo systemctl status ssh  ///  sudo service ssh status

sudo ufw allow ssh

ssh username@ip_address
ip a
hostnamectl


2- using ssh
```
If you want to copy a directory from machine a to b while logged into a:
scp -r /path/to/directory user@ipaddress:/path/to/destination

If you want to copy a directory from machine a to b while logged into b:
scp -r user@ipaddress:/path/to/directory /path/to/destination
```