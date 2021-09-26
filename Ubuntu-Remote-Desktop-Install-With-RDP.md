Create an instance:
* e2 medium 
* Boot Disk Ubuntu 20.04 LTS
* Put at least 40 GB of ram on it
* assign a static IP to it in networking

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

sed -i '32 i Unset DBUS_SESSION_ADDRESS' /etc/xrdp/startwm.sh 
sed -i '33 i Unset XDG_RUNTIME_DIR' /etc/xrdp/startwm.sh 



adduser testuser
```
