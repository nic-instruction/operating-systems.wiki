## Create an Ubuntu Instance

* e2 medium 
* Boot Disk Ubuntu 20.04 LTS
* Put at least 40 GB of disk on it
* assign a static IP to it in networking
* Try to get in a region that is close to you geographically

The instance will be open for ssh which is the typical way we interact with a Linux machine remotely, however, to help you learn the GUI a little bit, we'll enable a graphical connection too!  To keep things simple, we'll use RDP, which is the same as windows remote desktop, this is not the natural way Linux likes to handle remote access, but will be fine for what we're doing.

## Connect via ssh and enable remote access via RDP

Once the machine is spun up with a static IP we'll ssh into it, enable remote access, and create a user we can log in with.  Each line below needs to be executed one at a time and you must wait for it to complete before moving to the next line.  Some of these lines will prompt you for input.  The lines are based on this tutorial: https://tecadmin.net/how-to-install-xrdp-on-ubuntu-20-04/ with some tweaks by me.  I will demo this in class and the video will be posted for anyone who needs it, I do not recommend trying to do it on your own before seeing the demo.

## Commands (enter one at a time and wait for each to complete - I will demo in class)
```
sudo su 
apt update && apt upgrade 
apt install tasksel -y 
apt-get install apt-utils
apt-get install ubuntu-desktop
systemctl set-default graphical.target 
reboot
```

Your server will reboot, and your ssh session will disconnect.  Wait for the server to come back up and then press reconnect.

```
sudo su
apt install xrdp -y 
systemctl xrdp status
usermod -a -G ssl-cert xrdp 

sed -i '32 i Unset DBUS_SESSION_ADDRESS' /etc/xrdp/startwm.sh 
sed -i '33 i Unset XDG_RUNTIME_DIR' /etc/xrdp/startwm.sh 
systemctl restart xrdp 


adduser testuser
```
