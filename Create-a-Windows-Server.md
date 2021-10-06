## Create and Instance

   * e2 medium
   * Boot Disk Windows 2019 Server Datacenter Server with Desktop Experience
   * Put at least 60 GB of disk on it
   * Assign a static IP to it in networking
   * Try to get in a region that is close to you geographically

## Open Port 3389 on the project firewall
After the instance is spun up, open the firewall on port 3389 for all machines in your project (we will use this port to connect to our Ubuntu instance as well).

## Log In
Once it is open, get your credentials by clicking on RDP, then configure remote desktop on your machine to connect to your server.

After you log in, disable security on Internet Explorer (there are plenty of reasons to keep it on, but for a desktop it can make things take a long time): https://docs.osisoft.com/bundle/ocs/page/add-organize-data/collect-data/connectors/pi-to-ocs/set-up-pi-to-ocs/disable-ie-security.html

Remember to shut your server down from your RDP connection when you are done for the day. You can do this by going to Start > Run and typing Shutdown.