sudo apt install xrdp -y

echo "xfce4-session" | tee .xsession

sudo systemctl restart xrdp

Add firewall port 3389