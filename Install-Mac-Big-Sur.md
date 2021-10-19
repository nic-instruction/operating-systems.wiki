_Note: Make sure you have downloaded a Microsoft Remote Desktop Client from the app store before you begin!_

## Connect to 3179

Go to https://remoteaccess.labstats.com/seattle-central-college-it-programs-department#computer-group_1007 in a web browser and select one of the machines.  You will need to make note of the machine's number, and we need to coordinate this as a class, as you will need to log back into this same machine in order to access your mac installation.  If you log into another machine, it will not be there.

Click on the machine and it will download an RDP file.  Double click on the RDP file to begin your connection. I will give you logins and passwords in class, and you must use the login and domain to log in. For example if my name were Dirk Gently, and my login was dgently: the domain is itpd, so in the login field I would put:

`itpd\dgently`

_**I will provide credentials in class.**_

Note that you will be asked to log in twice, once at the gateway server, and once when you arrive on the network.  On your first login the computer will need to create a users folder for you, before you are completely logged in, expect a delay between the time the screen pops up and the time you are fully logged in.  Subsequent logins should be much faster as long as they are on the same machine.

Once you are on the network and logged into the Windows machine in the computer lab, you will be able to follow the instructions below to complete your installation. 

## Make your "Hackintosh" (MacOS that is not run on Mac hardware)
Got to start > run and type in the following in the address bar:

`\\srv12\Share\Instructors\Nicole Bade`

Copy the Big Sur image to your desktop (this will take a few minutes, we will need to coordinate so that everyone is not doing it at once).


Based on: https://www.makeuseof.com/tag/macos-windows-10-virtual-machine/

## Configure Your VM in VMware Player 16

   * Go to Start > VMware Player 16
   * Select 'create new virtual machine'
   * Choose 'I will install the operating system later'
   * Then select Apple Mac OS X, and change the Version to macOS 10.15 (Note, we are installing Big Sur which is 10.16, but this setting will be fine and there isn't a drop-down option for that)
   * Name your virtual machine Big Sur [Your Name], for example, if my name was Dirk Gently, my machine name would be **Big Sur Dirk Gently**.
   * Make note of the file path where the machine will be stored, we will need to locate it in a moment.
   * On the next screen, you must do two things: **set the disk size to 60 GB** and select **Store Disk To Single File**.
   * Complete the virtual disk creation wizard, but do not start the virtual machine just yet.

## Edit Your Big Sur Configuration File
   * Open notepad, then go to File > Open.  At the bottom, it will default to only show you .txt files, change the toggle bar to show you all file types, and navigate to your Documents folder.  Inside will be a Virtual Machines folder, click into it and select the Big Sur [Your Name] configuration file (if you mouse over each of the files it will tell you what they are).  There are a couple of files all with the same name, but only one will show up as a configuration file.  Click open.
   * Make very sure you don't accidentally type anything in here except for scrolling to the very bottom, and copying and pasting the following lines after the last line.  DO NOT TYPE THESE OUT.  COPY AND PASTE ONLY.  (ALL AT ONCE)

```
smbios.reflectHost = "TRUE"
hw.model = "MacBookPro14,3"
board-id = "Mac-551B86E5744E2388"
smc.version = "0"
```

   * Then save and close the file.

## Configure The Virtual Hardware

   * From the main VMware screen, select your macOS Big Sur virtual machine, then select Settings.
   * Bump the virtual machine memory up to at least 8GB.
   * Under Processors, edit the number of available cores to 2.
   * Now, select New CD/DVD (SATA) > Use ISO image file. Browse to the macOS Big Sur ISO file you downloaded to your desktop and select it.
   * Save/apply your changes


