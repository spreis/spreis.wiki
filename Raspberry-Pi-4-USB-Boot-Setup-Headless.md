# Environment
* Laptop with Linux-Mint
* Raspberry Pi 4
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
# Customize Your SD-Card before Boot
Still on your laptop.
* Eject the SD-Card
* Insert the SD-Card again, so the filesytems of both partitions are mounted and appear in your file manager.

In the root directory of the `boot`-Partition of the SD-Card create two empty files:
```
stephan@spmint1 ~ $ cd /media/stephan/boot/
stephan@spmint1 /media/stephan/boot $ touch vnc ssh
```






