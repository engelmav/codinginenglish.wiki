# Prep your workstation to prepare the student Ubuntu image

On your local dev machine,

* make sure qemu is at 4.2 (might need to add repo deb http://cz.archive.ubuntu.com/ubuntu focal main universe)
* install qemu-kvm 4.2

# Get Ubuntu Cloud Image
http://cloud-images.ubuntu.com/bionic/current/bionic-server-cloudimg-amd64.img

# Login to Cloud Image
```
$ sudo apt-get install cloud-image-utils

$ cat >user-data <<EOF
#cloud-config
password: ubuntu
chpasswd: { expire: False }
ssh_pwauth: True
EOF

cloud-localds user-data.img user-data

# user-data.img MUST come after the rootfs. 
$ qemu-system-x86_64 -drive file=$IMG,format=qcow2 \
    -drive file=user-data.img,format=raw -m 8G \
    -device e1000,netdev=net0 \
    -netdev user,\
    id=net0,\
    hostfwd=tcp::5555-:22,\              # ssh
    hostfwd=tcp::59010-:5901,\           # vnc
    -enable-kvm                          # make it way faster.
...
```
where `$IMG` is the image file downloaded from the previous step.
Note, if you omit `-enable-kvm`, VSCode will throw an error in a `buffer` object. It's also a hell of a lot slower.

login with:
```
username: ubuntu
password: ubuntu
```

# Disable Unattended Upgrades
```
$ sudo vim /etc/apt/apt.conf.d/20auto-upgrades
```
Once you have the file opened, switch off the `Update-Package-Lists` directive from `1 to 0` as shown below on Line 1:

`APT::Periodic::Update-Package-Lists "0";`

# Disable floppy
(Note: this didn't work when last tried on 2020-03-24)
```
sudo rmmod floppy
echo "blacklist floppy" | tee /etc/modprobe.d/blacklist-floppy.conf
sudo dpkg-reconfigure initramfs-tools
```

# Fix SSH config
```
$ sudo vim /etc/ssh/sshd_config
```
Change `PermitRootLogin prohibit-password` to `PermitRootLogin yes`

```
$ sudo service ssh restart
```

## Reconfigure cloud-init

From [this DigitalOcean article](https://www.digitalocean.com/community/tutorials/how-to-create-an-image-of-your-linux-environment-and-launch-it-on-digitalocean#step-1-%E2%80%94-installing-cloud-init-and-enabling-ssh),

```
cd /etc/cloud/cloud.cfg.d && sudo rm 50-curtin-networking.cfg
sudo dpkg-reconfigure cloud-init # Config UI appears. Deselect "NoCloud", hit <ENTER>
cd /etc/netplan
sudo rm 50-cloud-init.yaml
sudo cloud-init clean
```

# XWindows (XFCE)

## Install
```
$ sudo apt install xfce4 xfce4-goodies xfce4-session xfce4-panel xfce4-terminal thunar
```
This should create `$HOME/.vnc/xstartup` shell file; ensure it is created and has something like the following:

```
#!/bin/sh

xrdb $HOME/.Xresources
xsetroot -solid grey
#x-terminal-emulator -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
#x-window-manager &
# Fix to make GNOME work
export PATH=$PATH:/home/ubuntu/bin
export XKL_XMODMAP_DISABLE=1
/etc/X11/Xsession
```

# Create VNCServer Service
## Install It
```
$ sudo apt install tightvncserver
```
## Configure It
Set password:
```
$ vncserver
```
(NOTE: keep this password for your records; you will need it for Guacamole authentication config.)
Set systemd service to launch VNC at system start:
```
$ sudo vim /etc/systemd/system/vncserver@.service
```

```

[Unit]
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=ubuntu
WorkingDirectory=/home/ubuntu

PIDFile=/home/ubuntu/.vnc/%H:%i.pid
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1280x800 :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```
(note: I removed `ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
` from the `[Service]` section because systemd won't see that file on the first run.

Register service
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable vncserver@1.service
```
Then, start service with:
```http://launchpadlibrarian.net/494460182/xfwm4_4.14.5-1_amd64.deb
$ sudo systemctl start vncserver@1.service
```


# Software
## Python
Default Python 3.x
```bash
$ update-alternatives --install /usr/bin/python python /usr/bin/python3 1
```
Prep for all subsequent python projects (virtual environments)
```bash
sudo apt-get install python3-venv && mkdir ~/.pyvenv
```

## VSCode
VSCode needs a hack to start because of a TightVNC issue.
```
$ cp /usr/lib/x86_64-linux-gnu/libxcb.so.1 /usr/share/code/bin/code
$ sed -i 's/BIG-REQUESTS/_IG-REQUESTS/' /usr/bin/code/libxcb.so.1
```
Create custom executable to include modified library.
```
mkdir -p $HOME/bin && echo LD_LIBRARY_PATH=$home/LIB code
```
Add custom VSCode executable to path
```
echo "export PATH=$PATH:$HOME/bin >> $HOME/.vnc/xstartup
```
Then, go to File --> Preferences --> Settings.. and search for "keyboard.dispatch", and change to "keyCode".

# Upload DigitalOcean Image

https://cloud.digitalocean.com/images/custom_images?i=00a5e9

# Create DO Droplet with Image

https://cloud.digitalocean.com/droplets?i=00a5e9

Create -> Droplet
*  Choose Custom images
* choose bionic-server-cloudimg-mad64.img
* Choose Plan: Standard
* SCROLL LEFT to the $5/mo (or cheapest)
* choose region closest to your student
* (you may need private networking, doublecheck)
* try one-time password, work on SSL later
* Specify number of droplets
* note the auto-generated hostname(s) in the document Student Assignments (e.g. bionic-server-cloudimg-amd64.img-s-1vcpu-1gb-sfo2-01)
* hit Create Droplet
* Click on created droplet name
* Go to Networking
* Click on Student FIrewall
* At the top, click on Droplets
* Add the droplets that you noted down on the step "note the auto-generated hostname(s)"

# No Networking?

If the droplet has no network access, verify that `/etc/netplan/50-cloud-init.yaml` contains the gateway and nameserver config, similar to this:

```
network:
    version: 2
    ethernets:
        ens3:
            addresses:
            - <droplet's IP address>/20
            gateway4: <droplet's gateway>
            match:
                macaddress: <droplet's mac address>
            nameservers:
                addresses:
                - 67.207.67.3
                - 67.207.67.2
            mtu: 1500
            set-name: ens3
```
Also make sure this `/etc/cloud/cloud.cfg.d/99-digitalocean.cfg` is present and contains a current config (verify with a DO-specific image).


# Fix Windows (Missing close box, maximize, etc.)

Install newer xfwm4: http://launchpadlibrarian.net/494460182/xfwm4_4.14.5-1_amd64.deb


