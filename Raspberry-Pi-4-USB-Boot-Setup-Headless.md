# Warning
Dont use this as long as you can read this line this howto does **not** succeed.
It is just a draft for myself at the moment not to get lost during error analyses.
As soon as it works, this Warning will be deleted.
# Base
* Very good Video by Andreas Spies https://youtu.be/8vC3D19e_Ac uses SD-Card Copier of Raspi-Desktop, which I have no access to.
* https://www.element14.com/community/community/raspberry-pi/blog/2019/08/30/quick-sd-to-ssd-on-the-pi-4 mentions the sensibility of Partition-UUIDs.

# Environment
* Laptop with Linux-Mint (I have a Mint, other distros may work the same way. - Not tested)
* Raspberry Pi 4 connected via network cable to your router
* SD-Card
* USB-Drive
# Download Image
## On Laptop
* Download Raspi OS from Official Page and unzip in the `Downloads`-Folder of your Laptop.

Now you have the image ready for "burning".
```
stephan@spmint1 ~/Downloads $ ls -l *.img
-rw-r--r-- 1 stephan stephan 7352614912 Aug 20 12:09 2020-08-20-raspios-buster-armhf-full.img
stephan@spmint1 ~/Downloads $ 
```
# Making A Bootable SD-Card
* Insert your SD-Card into the laptop. During this process all data on this SD-Card will be replaced by RaspiOS. **All data** on this SD-Card will be **lost**.
### Determine the Device Name

Use `lsblk`:

```
stephan@spmint1 ~ $ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sdb           8:16   0 223,6G  0 disk 
├─sdb2        8:18   0  28,7G  0 part 
└─sdb1        8:17   0   256M  0 part 
mmcblk0     179:0    0  28,9G  0 disk 
├─mmcblk0p1 179:1    0   256M  0 part 
└─mmcblk0p2 179:2    0  28,7G  0 part 
sr0          11:0    1  1024M  0 rom  
sda           8:0    0 298,1G  0 disk 
├─sda2        8:2    0     1K  0 part 
├─sda5        8:5    0   7,9G  0 part [SWAP]
└─sda1        8:1    0 290,2G  0 part /
```

Today the name we need is `mmcblk0`.

* Now unmount the SD-Card by pressing the **eject**-symbol of the all partitions of the SD-Card in your file manager.
* Burn with `dd`:



```
stephan@spmint1 ~/Downloads $ cd ~/Downloads/
stephan@spmint1 ~/Downloads $ sudo dd bs=500M if=2020-08-20-raspios-buster-armhf-full.img of=/dev/mmcblk0 status=progress
```
# Customize Your SD-Card before Boot on Raspberry Pi
Still on your laptop.
* Eject the SD-Card
* Insert the SD-Card again, so the filesytems of both partitions are mounted and appear in your file manager.

In the root directory of the `boot`-Partition of the SD-Card create two empty files:
```
stephan@spmint1 ~ $ cd /media/stephan/boot/
stephan@spmint1 /media/stephan/boot $ touch vnc ssh
```
# Customize Your RaspiOS after first Boot
* Power off Raspi
* Connect the network cable to your Raspi
* Insert the SD-Card
* Power on 
Detect the IP-Address of the Raspi in your router or use the DNS-Name for login.
After Raspi-Boot is finished, login as user `pi`, the factory default of the password is `raspberry`.
```
ssh pi@raspberrypi.fritz.box
```
Now, continue on your Raspi:
Set
* a nice DNS-Hostname,
* Locale
* your Timezone
This is done with
```
sudo raspi-config
```
Then update Raspian
```
sudo apt update
sudo apt upgrade -y
sudo apt dist-upgrade -y
```
Now, continue on your Raspi:
Set
* Bootorder, if SD-Boot fails to USB (not network)
This again is done with
```
sudo raspi-config
```

* Verify that your Raspi still boots successfully with this modifications.
```
sudo reboot
```
If successful, we are finished on the raspi for now. Remember, it may have a new DNS Hostname.
```
sudo poweroff
```
We now return to the laptop to copy the customized Raspian to your USB-Drive.
# Writing Cutomized Raspian to the USB-Drive
I do this on my laptop using the `dd` command, because I dont have a HDMI-Cable and cannot use the graphical copy-tool of the raspi for copying the SD-Card.
* Remove the SD-Card from your Raspi and insert it into your laptop again.
* Also plug in your USB-Drive to your Laptop.
* Unmount all partitions of your USB-Drive **and** your SD-Card by pressing the **eject**-symbol of the all partitions of the SD-Card and the USB-Drive in your file manager.
Again we use `lsblk`-Command for finding out the device names of the SD-Card and the USB-Drive.
```
stephan@spmint1 ~ $ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sdb           8:16   0 223,6G  0 disk 
├─sdb2        8:18   0  28,7G  0 part 
└─sdb1        8:17   0   256M  0 part 
mmcblk0     179:0    0  28,9G  0 disk 
├─mmcblk0p1 179:1    0   256M  0 part 
└─mmcblk0p2 179:2    0  28,7G  0 part 
sr0          11:0    1  1024M  0 rom  
sda           8:0    0 298,1G  0 disk 
├─sda2        8:2    0     1K  0 part 
├─sda5        8:5    0   7,9G  0 part [SWAP]
└─sda1        8:1    0 290,2G  0 part /
```

Today I have `mmcblk0` for the card and `sdb` for the USB-Drive.
* Check in the MOUNTPOINT-column, that there is no mountpoint displayed to make sure that no partitions of the devices are mounted.
* Check **very carefully** that you do not mix up with the harddisk of you laptop. I have sda for the builtin harddisk. You can see this because it has mountpoints in your local filesystem. If you are not careful here, you will destroy your laptop-data within a second.
* Also be aware that all data on your USB-Drive will be lost. It will be completely replaced by the content of the SD-Card.
```
stephan@spmint1 ~/Downloads $ sudo dd bs=1G if=/dev/mmcblk0 of=/dev/sdb status=progress
```

# No Success
* After plugging the fresh copied USB-Drive to the Raspi, the Raspi did not boot successfully.
* Additionally the network of the whole router became very slow.
* One single time I managed to ssh into the Raspi, but after a few second the connection goes to freeze.
### Reason?
Might be that dd does not change anything during copy. Neihter volume UUID nor the UUIDs of the partitions.
Perhaps these UUID collisions mess up the boot process and/or the network behavior.

```
stephan@spmint1 ~ $ blkid
/dev/mmcblk0p1: LABEL="boot" UUID="997C-A34A" TYPE="vfat" PARTUUID="8c111d58-01"
/dev/mmcblk0p2: LABEL="rootfs" UUID="05c2c54d-f13e-4442-bf69-70e99c3d748d" TYPE="ext4" PARTUUID="8c111d58-02"
      ...
/dev/sdb1: LABEL="boot" UUID="997C-A34A" TYPE="vfat" PARTUUID="8c111d58-01"
/dev/sdb2: LABEL="rootfs" UUID="05c2c54d-f13e-4442-bf69-70e99c3d748d" TYPE="ext4" PARTUUID="8c111d58-02"
```
After changing UUIDS with gparted the UUIDS were changed but not the PARTUUIDs:
```
stephan@spmint1 ~ $ blkid
/dev/mmcblk0p1: LABEL="boot" UUID="997C-A34A" TYPE="vfat" PARTUUID="8c111d58-01"
/dev/mmcblk0p2: LABEL="rootfs" UUID="05c2c54d-f13e-4442-bf69-70e99c3d748d" TYPE="ext4" PARTUUID="8c111d58-02"
      ...
/dev/sdb1: LABEL="boot" UUID="0141-30C6" TYPE="vfat" PARTUUID="8c111d58-01"
/dev/sdb2: LABEL="rootfs" UUID="db9b4869-57ca-421e-a62f-a09aaf474daa" TYPE="ext4" PARTUUID="8c111d58-02"
```

#### gparted says:
> Eine zufällig erzeugte neue UUID auf ext4-Dateisystem auf /dev/sdb2 setzen  00:00:00    ( ERFOLG )
>      	
> /dev/sdb2 kalibrieren  00:00:00    ( ERFOLG )
>      	
> Pfad: /dev/sdb2 (Partition)
> Anfang: 532480
> Ende: 60653567
> Größe: 60121088 (28.67 GiB)
> UUID auf /dev/sdb2 auf einen neuen, zufälligen Wert setzen  00:00:00    ( ERFOLG )
>      	
> tune2fs -U random /dev/sdb2  00:00:00    ( ERFOLG )
>      	
> tune2fs 1.42.13 (17-May-2015)

> ========================================
> Eine zufällig erzeugte neue UUID auf fat32-Dateisystem auf /dev/sdb1 setzen  00:00:00    ( ERFOLG )
>      	
> /dev/sdb1 kalibrieren  00:00:00    ( ERFOLG )
>      	
> Pfad: /dev/sdb1 (Partition)
> Anfang: 8192
> Ende: 532479
> Größe: 524288 (256.00 MiB)
> UUID auf /dev/sdb1 auf einen neuen, zufälligen Wert setzen  00:00:00    ( ERFOLG )
>      	
> mlabel -s -n :: -i /dev/sdb1  00:00:00    ( ERFOLG )
>      	
> Volume label is boot 

# Still not good
### Plugging USB-Drive to blue connectors
No connection possible via ssh:
```
stephan@spmint1 ~ $ ssh pi@w4home.fritz.box
ssh: connect to host w4home.fritz.box port 22: No route to host
```
### Plugging USB-Drive to black connectors
* ssh-Connect succeeds at first sight, but is slow and sticky. Keystrokes echo comes sometimes with huge delay. `htop` screen refreshing slow.
* The whole home-network becomes slow
* wifi-connection from router to laptop goes down sometimes and it sometimes requests wifi-password again.
* `htop` and `vmstat` show low system load both.

### Booting from SD-Card again
* ssh-Connect succeeds, keystrokes are echoed immediately.
### Plugged USB-Drive to blue USB-Connector:
After boot from SD-Card, plugged USB-Drive to blue USB-Connector:
* Network becomes slow
* Teminal echoes with delay again.

## Googling again
* Found nice copy-script, which seemed to work: https://notenoughtech.com/raspberry-pi/how-to-boot-raspberry-pi-4-from-usb/ from GitHub-Repo https://github.com/billw2/rpi-clone.git
### Used Eeprom from 2020-06-15
...just to follow the instructions (and those from Andreas Spiess) striktly - perhaps RasianOS has gone worse in this point.
* Then called `sudo rpi-clone -l sda` from the Repo above.
* Removed SD-Card plugged to black USB-Connector

Result: It booted and it seemed to not worse than before. Keystroke echo seems better, even not perfect.

### Speed
Found a test on https://www.junian.net/tech/raspberry-pi-slow-usb-drive-write-speed/

My values before changing anything:
```
pi@w4home:~ $ dd if=/dev/zero of=test.bin bs=10M count=100
100+0 Datensätze ein
100+0 Datensätze aus
1048576000 bytes (1,0 GB, 1000 MiB) copied, 32,0465 s, 32,7 MB/s
pi@w4home:~ $ dd of=/dev/zero if=test.bin bs=10M
100+0 Datensätze ein
100+0 Datensätze aus
1048576000 bytes (1,0 GB, 1000 MiB) copied, 1,78368 s, 588 MB/s
pi@w4home:~ $ 
```

### Keystroke-Echo-In-Terminal
:( Does occur again.

#### Keystroke-Echo-Network-Problem solved now
When the cable from the Raspi to the USB-SSD lies across the router with the WLAN-Antenna, the transmission does not get better.

Now Raspi, cable and disk away from router, problem does not occur again.

### USB 3 Test - Spinning Disk
Raspi boots well, when USB-SSD is connect to the black USB connectors of the Raspi. Theses are the USB 2 ports.
If the USB-SSD is connected to the blue USB connectors, Raspi does not boot correctly.
Login with ssh is not possible, nor does it respond to `ping` command.

After a successful boot from USB-SSD (black connectors) another USB-Disk (spinning disk) is connected to the blue connector. It does not mount automatically, as I would expect, but after manual mount
```
sudo mount /dev/sdb1 /media/pi/Intenso/
```
it seems to work good and it is fast, faster even than the SSD.
```
pi@w4home:/media/pi/Intenso/tmp $ dd if=/dev/zero of=test.bin bs=10M count=100
100+0 Datensätze ein
100+0 Datensätze aus
1048576000 bytes (1,0 GB, 1000 MiB) copied, 9,90093 s, 106 MB/s
pi@w4home:/media/pi/Intenso/tmp $ dd of=/dev/zero if=test.bin bs=10M
100+0 Datensätze ein
100+0 Datensätze aus
1048576000 bytes (1,0 GB, 1000 MiB) copied, 1,70696 s, 614 MB/s
```

### USB 3 Test - SSD Read/Write
As the Raspi is not able to boot from the USB-SSD when it is connected to the blue USB-Connectors, the next test will be whether it is at least able to write to and to read from the SSD when it is connected to the blue.

Therefore it is necessary to boot from SD-Card again and mount the SSD manually after it was connected to the blue.
```
pi@w4home:/media/pi/rootfs/tmp $ dd if=/dev/zero of=test.bin bs=10M count=100
100+0 Datensätze ein
100+0 Datensätze aus
1048576000 bytes (1,0 GB, 1000 MiB) copied, 5,02816 s, 209 MB/s
pi@w4home:/media/pi/rootfs/tmp $ dd of=/dev/zero if=test.bin bs=10M
100+0 Datensätze ein
100+0 Datensätze aus
1048576000 bytes (1,0 GB, 1000 MiB) copied, 1,7572 s, 597 MB/s
```

Writing is ten times faster than over USB2 while reading speed does not increase.

## James Chambers

Trying https://jamesachambers.com/raspberry-pi-4-usb-boot-config-guide-for-ssd-flash-drives/

My Device is  `125f:a88a A-DATA`
```
pi@w4home:~ $ sudo lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 003: ID 125f:a88a A-DATA Technology Co., Ltd. 
Bus 001 Device 002: ID 2109:3431 VIA Labs, Inc. Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
``` 
Tried the thing with the quirk and additionally with `boot_delay=20` in `cmdline.txt`.
```
usb-storage.quirks=125f:a88a:u boot_delay=20
```
### Still no success

## Kiril Peyanski on 17/06/2020
https://peyanski.com/official-raspberry-pi-4-usb-boot/

The is a list of USB-SSDs which worked.
Unfortunately my ADATA is not listed.

## James Chambers - 2nd try

Trying https://jamesachambers.com/raspberry-pi-4-usb-boot-config-guide-for-ssd-flash-drives/

The plan is to go with minimal image `2020-08-20-raspios-buster-armhf-lite.img` and use it on both:
* SD-Card for `/boot` and 
* SSD for `/`.
Made **no** updates, **no** raspi-config.

The EEprom-Updates were made several times during the lots of test in last days. So not doing it again.

1. Boot from SD, with SSD not connected. Connect SSD after Raspi is up.
1. Changed Part-UUID of SSD.
1. Changed `/boot/cmdline.txt` starts now with `usb-storage.quirks=125f:a88a:u boot_delay=20`.
1. Changed `/etc/fstab` with Part-UUID from SD-Card for `/boot` and Part-UUID of SSD for ´/´.

Then continuing with expanding partition and filesystem as on jamesachambers.
Then `apt dist-upgrade -y` and then we run the `raspi-config` for local time and a nice hostname.

### Success
Now it works with the SD-Card serving the `/boot`-Partition and the Linux runs on SSD ´/´.



