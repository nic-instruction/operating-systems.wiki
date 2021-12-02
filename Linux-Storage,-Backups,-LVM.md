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

## Create a physical volume

Use pvcreate to create physical volumes on each, note that your disks may not have shown up as sdb and sdc, so you will need to tweak this code accordingly.  Example:

```
root@linux2:/home/nicolebade# pvcreate /dev/sdb
  Physical volume "/dev/sdb" successfully created.
root@linux2:/home/nicolebade# pvcreate /dev/sdc
  Physical volume "/dev/sdc" successfully created.
```

Then create a volume group on each (note, this is often also done accrosss multiple disks, so that if one fails, the information in the volume is preserved)

```
root@linux2:/home/nicolebade# vgcreate data /dev/sdb
  Volume group "data" successfully created
root@linux2:/home/nicolebade# vgcreate backup /dev/sdc
  Volume group "backup" successfully created
```

to view the volume you have created use vgs.  Example:

```
vgs
  VG     #PV #LV #SN Attr   VSize    VFree   
  backup   1   0   0 wz--n- <200.00g <200.00g
  data     1   0   0 wz--n-  <50.00g  <50.00g
```


to create a logical volume with all the bells and whistles, use lvcreate and specify the name of the logical volume as well as the amount of space available on the volume, note that you'll want to leave space for snapshots ect on the data volume, whereas backup is a backup volume and can have all space available.

```
lvcreate -n data -L 40G data
lvcreate -n backup  -l 100%FREE backup
```

List your logical volumes using `lvs`.  Example:

```
root@linux2:/home/nicolebade# lvs
  LV     VG     Attr       LSize    Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  backup backup -wi-a----- <200.00g                                                    
  data   data   -wi-a-----   40.00g  
```

Use lvdisplay for detailed info:

```
root@linux2:/home/nicolebade# lvdisplay
  --- Logical volume ---
  LV Path                /dev/backup/backup
  LV Name                backup
  VG Name                backup
  LV UUID                YZmP6k-YVT7-dN8N-uRQc-Nwfz-1ke1-qL3v9y
  LV Write Access        read/write
  LV Creation host, time linux2, 2021-12-01 00:15:37 +0000
  LV Status              available
  # open                 0
  LV Size                <200.00 GiB
  Current LE             51199
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           253:1
   
  --- Logical volume ---
  LV Path                /dev/data/data
  LV Name                data
  VG Name                data
  LV UUID                NbIkDa-TSlO-T2XP-vfau-FzKn-X7kd-hb0FBq
  LV Write Access        read/write
  LV Creation host, time linux2, 2021-12-01 00:13:35 +0000
  LV Status              available
  # open                 0
  LV Size                40.00 GiB
  Current LE             10240
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           253:0
```

Next we have to put a file system on top of it using `mkfs.ext4` so, for example:

```
mkfs.ext4 /dev/backup/backup
mkfs.ext4 /dev/data/data
```

Get the uniqu address for each volume:
```
blkid /dev/data/data
blkid /dev/backup/backup
```


create mount points:

```
mkdir /data
mkdir /backup
```

edit this command to put your unique ids (will go after `UUID=` and replace `5e535f09-f786-4409-a2f0-578b3ec84b53` and `1b4e7a86-5645-4dad-a9cc-7fd61c0ca8b2`) in before executing:

```
echo "UUID=5e535f09-f786-4409-a2f0-578b3ec84b53  /data    ext4  defaults 0 0
UUID=1b4e7a86-5645-4dad-a9cc-7fd61c0ca8b2 /backup  ext4  defaults  0 0" >> /etc/fstab
```

`cat /etc/fstab` to make sure everything looks okay (sometimes things get munged together if there are tabs instead of spaces)

Assuming everything looks good, execute a `mount -a`, this command should complete without error, and when you run mount, you will see your filesystems mounted on the mountpoints.


# How to Create an LVM Snapshot
You can create snapshots in your volume group using your extra space, for example:

`lvcreate -s -L 100MB -n snap /dev/data/data`

You can then use the same technique as above to mount the snapshot if you need to copy data from it.  You can schedule regular snapshots, but note, you will want to age them off your system, as LVM will write to them each time the volume you copied is changed.

# How to restore the current volume to the state of an LVM snapshot

To roll back the volume to a previous version: `lvconvert --merge /dev/data/snap` note that if the volume is in use, this will happen on reboot, or after it is done being used.

# How to delete an LVM snapsot

To remove the snapshot: `lvremove /dev/data/snap`.


# How to use rdiff-backup
For this we will be working in the backup directory.  `cd /backup` then `mkdir rdiff-backup`.

To back up the entire filesystem but not run into issues because you have accidentally backed up dev and proc folders.  Also make sure to exclude the folder you are backing up to:

```
rdiff-backup --exclude /dev --exclude /proc --exclude /sys --exclude /tmp --exclude /run --exclude /mnt --exclude /media --exclude --exclude /lost+found --exclude /backup / /backup/rdiff-backup/localhost
```

## List backup file versions
You can cron this and run it regularly.  To see the different versions of a file (assuming you have this several times and the file has changed, use `rdiff-backup -l out-dir/file`, for example:

`rdiff-backup -l /backup/rdiff-backup/testfile`

## List files in a subdir modified in the past 5 days

`rdiff-backup --list-changed-since 5D /backup/rdiff-backup/etc`

## Restore a backup
To restore a machine to a previous state, use rdiff backup and specify the time.  Note: you can also just restore a subdirectory as with the example below.  In this case, it will restore the contents of /etc/ from 10 days ago to a file called etc in /tmp

`rdiff-backup -r 10D /backup/rdiff-backup/etc /tmp/etc`


# Rsynch
For copying over directories, files, or other forms of spot copying, rsynch is a great tool!  In the example below we use rsynch to copy the contents of the directory `public_html` to `public_html_backup`.  

`rsync -a /var/www/domain.com/public_html/ /var/www/domain.com/public_html_backup/`

Note that rsync is often a better option than cp for big jobs, and can be used to copy to and from remote filesystems with commands like the one below:

`rsync -a -P remote_user@remote_host_or_ip:/opt/media/ /opt/media/`

This command would copy the contents of /opt/media on a remote host to a local copy of /opt/media.

More commands can be found here: https://linuxize.com/post/how-to-use-rsync-for-local-and-remote-data-transfer-and-synchronization/


additional info: https://www.tecmint.com/manage-and-create-lvm-parition-using-vgcreate-lvcreate-and-lvextend/

To create snapshots: https://www.thomas-krenn.com/en/wiki/LVM_Snapshots_Information

rdiff-backup is used across industry where LVM snapshots are not possible: http://rdiff-backup.nongnu.org/examples.html

To install rdiff-backup: https://www.tecmint.com/rdiff-backup-remote-incremental-backup-for-linux/

Note: you'll want to exclude the following:

```
--exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found"}
```

The dump and rsync commands can also be used.  Dump is considered legacy, so rsync is preferred.

