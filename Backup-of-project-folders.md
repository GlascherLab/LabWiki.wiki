The most convenient way to backup a project folder is done with the Linux tool `rsync`. The generic command to create and update a backup on an external hard disk is: 
```
rsync -aA FROM TO
```
where FROM specifies the projects folder (e.g. glaescher@dendrite:/projects/glaescher) and TO specifies the mount point of the backup disk (e.g. glaescher@currin:/media/usbX), where *currin* is the designated backup workstation located in the printer room in the east wing and `/media/usbX` is the mount point (e.g. `/media/usb0`)

## Specific procedure
1. Take you backup disk to the east printer room and plug it into the USB hub connected to the *currin* workstation
2. Log into the *currin* workstation using your Linux/Kerberos password and check the mount point of your backup disk. Note: plugging in the hard disk trigger a hotplug event that results in a notification on the screen. This might already list the mount point, so you may not have to log in at all
3. Return to your desk and start/resume a VNC session and `ssh` to the backup workstation or start a SCREEN session on the backup workstation. Both will insure that you can start your backup, close the window and the backup will run in the background
4. Start your backup with the following command `rsync -aA user@host:/projects/crunchie/<user>/folder /media/usbX`. Example: Backup the entire folder /projects/crunchie/glaescher to an external hard disk:
``` 
glaescher@dendrite: ssh currin
glaescher@currin: rsync -aA glaescher@dendrite:/projects/crunchie/glaescher/ /media/usb0/

``` 

5. Once the command is done, you can exit your ssh session and walk over to the east printer room. Log into the *currin* workstation, open an terminal and type `sync` to insure that all write operation on any hard disks are completed. Unplug your hard disk and log out again.

## Restoring a backup

Restoring a backup involves the reverse procedure as creating it.
1. Connect backup disk to backup workstation and identify mount point
2. `ssh` to the server where the backup should be restored (e.g. ssh glaescher@dendrite)
3. `glaescher@dendrite: rsync glaescher@currin:/media/usb0/ /projects/crunchie/`
4. After completion, unplug your backup disk form the backup workstation in the east printer room

## Notes
* For some reason (only know to Peter Kammer, so ask him if you want to know the details), it is advisable to `ssh` to the workstation first and then when using `rsync` pull the data from the FROM server toward you (on the TO workstation).
* Choice of the filesystem on the backup disk is important. Most of them come with and NTFS filesystem preconfigured. Linux can read and write onto that filesystem, but MacOS can only read NTFS (but not write). If you need to write to the backup disk from MacOS you can format the backup disk as extFS, but this will not preserve the ownership and file permissions from Linux (all files will be root:root and rwx which can cause some trouble when restoring the backup. Alternatively, you can format the backup disk as APFS (Apple File System), but since Linux cannot read/write to APFS you would have to connect the backup disk to your Mac and then run `rsync` from your Mac. This might necessitate that the Mac has to stay connected to the ISN LAN for the entire duration of the backup. Thus, it makes sense to run the initial backup over the weekend and leave your Mac on your desk connected to the LAN.
* On MacOS there is no 'A' option (access control list). Then you can just use the `-a`option (archive).