
```
sudo su 
apt update && apt upgrade 
apt install tasksel -y 
apt-get install apt-utils as well
apt-get install ubuntu-desktop
systemctl set-default graphical.target 
reboot
sudo apt install xrdp -y 
systemctl xrdp status
usermod -a -G ssl-cert xrdp 

echo 'Unset DBUS_SESSION_ADDRESS
Unset XDG_RUNTIME_DIR' >> /etc/xrdp/startwm.sh 



adduser testuser
```
