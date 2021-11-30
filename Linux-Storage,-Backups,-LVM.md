## Setup

To begin, we'll be creating two new disks and attaching them to our linux box.  Name them storage (50G) and backup (200G).  You can attach them while your linux machine is running.  To see them from your linux machine after they have been provisioned use the `lsblk` command.  For example:

```
root@linux2:/home/nicolebade# lsblk
NAME    MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
loop0     7:0    0  55.5M  1 loop /snap/core18/2246
loop1     7:1    0  55.5M  1 loop /snap/core18/2253
loop2     7:2    0  61.9M  1 loop /snap/core20/1169
loop3     7:3    0  61.9M  1 loop /snap/core20/1242
loop4     7:4    0 251.7M  1 loop /snap/google-cloud-sdk/206
loop5     7:5    0 251.7M  1 loop /snap/google-cloud-sdk/207
loop6     7:6    0  67.3M  1 loop /snap/lxd/21545
loop7     7:7    0  67.2M  1 loop /snap/lxd/21835
loop9     7:9    0  32.5M  1 loop /snap/snapd/13640
loop10    7:10   0  42.2M  1 loop /snap/snapd/14066
sda       8:0    0    40G  0 disk 
├─sda1    8:1    0  39.9G  0 part /
├─sda14   8:14   0     4M  0 part 
└─sda15   8:15   0   106M  0 part /boot/efi
sdb       8:16   0    50G  0 disk 
sdc       8:32   0   200G  0 disk 
```

In this example, sda is my boot disk and has 3 partitions, sdb is my storage disk and sdc is my backup disk.