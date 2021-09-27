Create and Instance:

   * e2 medium
   * Boot Disk Windows 2019 Server Datacenter Server with Desktop Experience
   * Put at least 60 GB of ram on it
   * Assign a static IP to it in networking
   * Try to get in a region that is close to you geographically

After the instance is spun up, open the firewall on port 3389 for all machines in your project (we will use this port to connect to our Ubuntu instance as well).

Once it is open, get your credentials by clicking on RDP, then configure remote desktop on your machine to connect to your server.  Remember to shut your server down from your RDP connection when you are done for the day.