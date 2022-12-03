on ec2 t2.medium

ssh ubuntu@<host>

```
sudo apt update
sudo apt-get install xfce4 --no-install-recommends+
sudo apt-get install xubuntu-icon-theme
sudo apt install xrdp -y
sudo systemctl status xrdp (assert up)
```

```
sudo adduser student
usermod -a -G tsusers student
sudo adduser student sudo
```

$ wget https://github.com/rustdesk/rustdesk/releases/download/1.1.9/rustdesk-1.1.9.deb
$ sudo apt install ./rustdesk-1.1.8.deb -y 
